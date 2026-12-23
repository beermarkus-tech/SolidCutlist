# SolidCutlist — Architecture Overview

_Describes v1.1 (build 40) on `main`. This is a description of what exists today, not a proposal._

## 1. What the app is

SolidCutlist is a woodworking / cutlist-management tool: you define materials, profiles (cross-sections), stock on hand, and store catalog prices, then build "parts" lists per project and run a 1D/2D cut-optimization (bin-packing) engine to figure out how to cut your stock/sheets with minimal waste, print/export a shopping list and cut diagrams, and archive finished projects.

It is a **single-user, single-page web app whose entire backend is a Google Sheet, served by Google Apps Script**. There is no separate database, no Node/Express server, no REST API you'd recognize from a normal web stack.

## 2. How it's served (this is the load-bearing fact)

- `src/appsscript.json` declares a **Web App** deployment: `"executeAs": "USER_DEPLOYING"`, `"access": "MYSELF"` — i.e. only the deploying Google account can open it. OAuth scopes are limited to `spreadsheets.currentonly` and `script.locale`.
- `src/Backend/Main.js` → `doGet(e)` is the entire HTTP entry point. It does:
  ```js
  HtmlService.createTemplateFromFile('Frontend/index')
    .evaluate()
    .setTitle('SolidCutlist')
    .addMetaTag('viewport', ...)
    .setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL);
  ```
  There is no routing beyond this — one template, always.
- `include(filename)` (also in `Main.js`) is a template helper used inside `index.html` as `<?!= include('path'); ?>`. Apps Script's `HtmlService` scriptlets stitch every CSS/JS/view "partial" file into **one HTML document at request time**. This is effectively a server-side templating/include system standing in for a bundler — there is no client-side module system, no `import`/`export`, everything becomes global functions/vars in one `<script>` soup.
- **Hosting model**: Apps Script Web Apps render inside a sandboxed iframe on a Google-controlled domain (`script.googleusercontent.com`), wrapped by a `script.google.com` page you don't control. You have no access to response headers, no static file serving at arbitrary paths, and no ability to register a service worker against the top-level origin. (This is the fact that matters for the PWA conversation — noted here for completeness, not elaborated on.)
- The frontend talks to the backend exclusively through **`google.script.run`**, Apps Script's built-in RPC bridge (23 call sites in the frontend). This bridge only exists because the page is served *by* Apps Script — it cannot be called from a page hosted anywhere else.

## 3. Repo layout

```
src/
  Backend/
    Main.js          → doGet() entry point + include() template helper
    Code.gs           → all server-side "API" functions (Sheet read/write)
  Frontend/
    index.html         → the one HTML shell; includes everything else
    CSS/                → two global stylesheet partials
    Views/              → 4 top-level screen partials
    JS/Core/            → state engine, i18n, tables, modals, generic UI
    JS/Domain/          → one file per data entity (parts, projects, stock, ...)
    JS/Modules/         → optimizer, bulk/margin, canvas rendering, printing, CSV import/export, tour
  appsscript.json       → Web App deployment manifest (access, scopes, runtime)
build.js                → local-only: copies src/ → dist/, minifies the HTML
dist/                    → build output (mirrors src/, HTML minified; git-ignored)
dist-pwa/                → prebuilt copy of the separate PWA version (see below)
test/                    → Node test suite that runs the real src/ files in a VM
.clasp.json              → clasp deployment config; rootDir is ./src
```

`build.js` is a plain Node script (no bundler/webpack/vite) that recursively copies `src/` to `dist/`, minifying `.html` files with `html-minifier-terser` and copying `.js`/`.gs`/`.json` as-is. The build exits with an error if any file can't be minified.

Deployment uses `clasp`. `.clasp.json` currently points at `./src`, so the readable code is what gets pushed; switch `rootDir` to `./dist` to push the minified build.

`npm test` runs the test suite in `test/` with Node's built-in runner (no extra packages). `test/helpers/extractGasFunction.js` loads the real `src/` partials into a sandbox, and `fakeSpreadsheet.js` stands in for Google Sheets, so tests exercise production code and not copies. There is no linter configured.

`dist-pwa/` is build output of the Progressive Web App version. Its source and its build script (`build-pwa.js`) are on the `PWA` branch, not on `main`. It replaces `google.script.run` with a local look-alike backed by the browser's IndexedDB. The rest of this document describes the Google Sheet version only.

## 4. Backend (`src/Backend/`)

### `Main.js`
- `doGet(e)` — serves the HTML shell (see §2).
- `include(filename)` — server-side include used by scriptlets.

### `Code.gs` — the entire "API"
All functions are plain top-level Apps Script functions invoked via `google.script.run.<fnName>(...)` from the client. The **Google Sheet bound to the script is the database**; each logical table is a Sheet tab. Sheet tab names, from the `TABS` constant: `projects, groups, parts, stock, catalog, materials, profiles, stores, jobs`, plus ad-hoc tabs `Metadata`, `Archive`, `Thumbnails`, `settings`, and a `pck_*` family of "starter pack" template tabs.

Key functions and responsibilities:
- **`saveAppStateToSheet(payloadString)`** — the write path. Takes the *entire* app state as one JSON string, marks the `Metadata` tab as "save in progress", calls `writeArrayToSheet` per table and `writeSettingsToSheet` for settings, and writes the new timestamp **last**, so a failed save never looks newer than the data it holds. This is a **full-state overwrite**, not incremental diffing.
- **`writeArrayToSheet(ss, sheetName, dataArray)`** — unions all object keys across rows to build headers, converts objects/arrays to JSON strings per cell, and — notably — **auto-chunks any single field whose JSON exceeds `CELL_LIMIT` (45,000 chars)** across multiple columns (`field__1`, `field__2`, …) to stay under Sheets' ~50k-char cell limit. This exists because some fields, such as the frozen data inside a saved job, can get large. Two helpers do the actual writing: `overwriteGrid` writes the new grid first and only then clears leftover rows/columns (a failure half-way never leaves an empty tab), and `toCell` prefixes strings with an apostrophe so Sheets keeps `1/2` or `007` as text.
- **`withScriptLock(fn)`** — wraps every writing function in a script lock (30 s wait), so two saves can never interleave.
- **`getAppStateFromSheet()`** — the read path. Loops the same `TABS` list, calls `readArrayFromSheet` per tab, rebuilds `settings` from a key/value tab, and returns one JSON string containing the whole app state plus a `cloud_timestamp`.
- **`readArrayFromSheet(sheet)`** — inverse of the write: detects and re-stitches chunked `field__N` columns back into single fields, coerces `'TRUE'/'FALSE'` strings to booleans, force-stringifies a few known ID-like columns, parses `date` columns, and JSON-parses any cell that looks like a `{...}`/`[...]` string.
- **Archive ("Deep Freeze") system**: `archiveProjectToSheet`, `getArchiveList`, `loadProjectFromArchive`, `deleteProjectFromArchive` — projects can be snapshotted (project + groups + parts + thumbnail + used materials/profiles as JSON blobs) into an `Archive` tab, separate from the live working tables, and later restored or deleted. If any field is over `CELL_LIMIT`, the full payload is split across columns from I onwards (`_readArchiveRow` puts it back together).
- **Thumbnails**: `getThumbnails`, `saveThumbnail`, `deleteThumbnail`, `bulkImportThumbnails`, `clearAllThumbnails` — project cover images (base64) are stored in their own `Thumbnails` tab, deliberately **outside** the main `AppState` sync payload, to avoid bloating that payload/hitting cell limits. Fetched/pushed as a separate `google.script.run` round trip. A single image may not exceed `CELL_LIMIT`; the client resizes photos to fit.
- **`getStarterPack(profileRegion)`** — reads a bundled set of `pck_*` template tabs (region-specific: `US`/`EU`) to seed a brand-new user's materials/profiles/catalog/sample project, so the app isn't empty on first run.

There is no auth/user-scoping logic in `Code.gs` — `SpreadsheetApp.getActiveSpreadsheet()` always resolves to the one Sheet bound to the script, and access is gated entirely by the `"access": "MYSELF"` deployment setting (i.e., Google's own auth in front of the whole app, not app-level logic).

## 5. Frontend composition (`src/Frontend/`)

`index.html` is the shell: `<head>` includes the two CSS partials, `<body>` has a boot-loader splash screen, a top navbar (Setup / Projects / Cutlist / Import buttons calling `navigateTo(viewId)`), a `<main>` containing 4 view `<div>`s (all present in the DOM simultaneously, toggled via `.d-none` — this is a client-side "SPA" with **no real router**, just class toggling), several global Bootstrap modals (group manager, conflict-resolution, welcome tour, toasts), and then, at the very bottom, a long sequence of `<?!= include(...) ?>` tags that inject every JS partial **in a fixed order** (this order matters because everything shares one global scope and later files call functions defined in earlier ones):

```
Core:    js_languages → js_modals → js_state → js_tables → js_ui_core → js_utils
Domain:  js_jobs → js_materials → js_parts → js_projects → js_settings → js_prices → js_stock
Modules: js_canvas → js_import → js_bulk_margin → js_optimizer → js_printing → js_export → js_welcome_tour
```

Styling is Bootstrap 5 (5.3.2, via CDN `<link>`/`<script>` with integrity hashes) plus two custom partials (`css_global.html`, `css_custom.html`) for app-specific theme/dark-mode/layout rules. There's no CSS preprocessor.

### Views (`Frontend/Views/`) — the 4 screens
- **`view_setup.html`** — "My Stock" and "Store Prices/Catalog" tabs: manage physical inventory (`stock`) and vendor pricing (`catalog`), plus materials/profiles dictionaries.
- **`view_import.html`** — multi-step CSV import wizard (select file → map columns → confirm) for bulk-loading parts.
- **`view_projects.html`** — "Active Projects" and "Current Partlist" tabs: project/group CRUD, project cards or table view, archive access.
- **`view_cutlist.html`** — the two-panel optimizer workspace: configure the cut job (which parts, stock rules, kerf/trim/transport settings) on one side, view results (diagrams/shopping list/analytics) on the other.

### Core (`Frontend/JS/Core/`) — cross-cutting engine code
- **`js_state.html`** — **the heart of the app.** Defines `initialAppState` (the full data schema, see §6), and the boot/sync engine:
  - `loadState()` — on `DOMContentLoaded`, reads `localStorage['lumberLogicState']` as an offline fallback, then calls `google.script.run.getAppStateFromSheet()`.
  - `handleCloudDataResponse()` — asks the pure function `decideBootSource()` which copy to boot from. It uses two markers in `localStorage`: `lumberLogicUnsynced` (are there local edits that never reached the Sheet?) and `lumberLogicLastSynced` (the Sheet timestamp of our last successful sync). The outcomes are:
    - **cloud** — no local copy, or nothing unsynced locally.
    - **local** — unsynced local edits, and the Sheet is empty or unchanged since our last sync. The local copy is kept and uploaded straight away.
    - **conflict** — unsynced local edits *and* the Sheet was written by someone else since. A modal (`showConflictModal`/`resolveConflict`) lets the user pick "use cloud" or "use local".

    Installs that have neither marker yet fall back to the older rule: local more than 10 s newer than the Sheet means conflict, otherwise cloud.
  - `finalizeBoot(dataToLoad)` — assigns the global `appState`, sanitizes missing tables/settings, runs `autoHealMissingIDs()` (assigns IDs to any row missing one, then force-saves), triggers all the initial renders, does mobile-vs-desktop routing (`window.innerWidth < 768` picks `view-cutlist` vs `view-projects`), hides the boot loader, and shows the welcome tour or checklist on desktop.
  - `saveState()` — the **write entry point every mutation calls**: recalculates project totals, writes to `localStorage` **synchronously/immediately**, updates a small sync-status indicator in the navbar, and (re)arms a **3-second debounce timer** (`syncTimeout`) after which `triggerCloudSync()` actually fires `google.script.run.saveAppStateToSheet(...)`. So the save model is: instant local durability, delayed/coalesced cloud durability. Only one cloud save runs at a time; a request made meanwhile waits and then sends the latest state. A save still waiting in the debounce is sent when the page is hidden or closed.
  - `resetApp()` — factory reset: rebuilds `appState` from hardcoded defaults (preserving saved jobs/label templates), pushes the empty state + clears thumbnails on the cloud in parallel, then re-runs `loadState()` in place (no page navigation, since GAS callbacks don't survive a hard reload well).
  - **Full backup** — `exportFullBackup()` downloads all tables, settings and thumbnails as one JSON file; `executeFullBackupRestore()` validates such a file, merges it over the defaults and replaces the live state. The Archive is not included.
- **`js_languages.html`** — i18n: a `translations` object keyed by language code (`en`, `de`, `fr`, `es`, `pt`, `it`), a `t(key, replacements)` lookup helper that falls back to English, and `applyTranslations()` which walks `[data-i18n]`/`[data-i18n-title]` DOM attributes and fills them in. Almost entirely string tables, which makes it the largest file in the repo.
- **`js_tables.html`** — generic sortable/filterable table infrastructure reused across every domain table (`handleSort`, per-column filter modal + apply/clear, inline-edit row registry: `registerEditableTable`, `activateEditRow`, `deactivateEditRow`).
- **`js_ui_core.html`** — `navigateTo(viewId)` (the "router" — hides all `.app-view`s, shows one, runs view-specific init hooks like `renderImportView()`/`renderOptimizerConfig()`), collapsible input sections, toasts (`showToast`), theme toggle/persistence (`applyTheme`/`toggleTheme`), and a `freezeUI()/unfreezeUI()` pair used to lock the screen during async operations (archiving, restoring).
- **`js_utils.html`** — unit conversion (`parseToBaseUnit`/`formatForDisplay` — the app stores everything in mm internally and masks display as mm/decimal-inch/fractional-inch per user setting), cost/weight calculators, `recalculateAllProjectTotals()`, generic row duplication/deletion helpers used by multiple domain files.
- **`js_modals.html`** — generic confirm-dialog (`requestConfirm`/`executeConfirm`) and info-tooltip popovers, reused everywhere instead of native `confirm()`.

### Domain (`Frontend/JS/Domain/`) — one file per entity, CRUD + rendering against `appState`
- **`js_projects.html`** — projects & groups CRUD, project card/table views with search/filter/sort, status changes, thumbnail upload (`processImageUpload` → resizes client-side → `google.script.run.saveThumbnail`), the **Archive workflow** (`executeDeepFreeze` snapshots a project via `archiveProjectToSheet`, `restoreArchivedProject` pulls it back and re-links IDs via `_resolveCatalogRef`), single-project JSON export/import (`exportProject`, `handleImportProjectFile`), icon picker.
- **`js_parts.html`** — the master parts/cutlist table: add/edit/delete parts, category-dependent fields (lumber vs sheet vs fastener), per-row cost/weight computation, footer totals.
- **`js_materials.html`** — materials + profiles dictionaries, and the **starter-pack loader** (`loadStarterPack` → `google.script.run.getStarterPack(region)` → `_applyStarterPack` merges the returned template data, including thumbnails, into the live state).
- **`js_stock.html`** — shop stock inventory CRUD, with both a "flat" and a "compressed/grouped by fingerprint" table view (`groupByFingerprint` from `js_utils.html`), plus JSON export/import of the stock list.
- **`js_prices.html`** — vendor catalog CRUD (price per item, normalized price-per-unit math), store management, price-link tracking, JSON export/import of store prices. Every price stores the unit system it was entered in (`priceSystem`), so switching display units never changes prices.
- **`js_jobs.html`** — "Jobs" = saved/mobile-oriented optimizer sandboxes: save (`executeSaveJob`), load (`executeLoadJob`) and delete a named cut job. A job freezes its own copy of the parts, the boards used, the matching stock and the settings; loading it temporarily swaps those into `appState`, re-runs the engine, then restores the live data. The file also holds a whole mobile-specific bottom-bar UI (`setMobileBarState`, undo/save/recalculate flows) distinct from the desktop optimizer panel.
- **`js_settings.html`** — renders and persists the settings panel (units, kerf, currency, theme, language, etc.) into `appState.settings`.

### Modules (`Frontend/JS/Modules/`) — the "product logic" beyond plain CRUD
- **`js_optimizer.html`** — the cut-optimization engine and its UI:
  - Packing algorithms: `pack1D`/`pack2D`/`pack2DV2` (with a `_bestPack2D` variant chooser), plus **transport-constrained** variants `pack1DTransport`/`pack2DTransport` (splits long cuts across multiple physically-transportable boards/sheets under a max-length + margin constraint), grain-direction-aware fitting (`checkFit`, `_resolveRot`), and offcut/waste computation (`_sheetTrueWaste`, `_largestOffcut`).
  - Orchestration: `prepOptimizerData()` groups selected parts by material/profile, `runPackingEngine()` handles each group in two stages: matching shop stock first (scraps, then smallest pieces), then the store catalog, where every option is packed and the cheapest full fit wins (ties: fewest boards, then least waste). It may swap the last boards for a cheaper size. Only parts with `status === 'ready'` are packed; that flag is set by `renderPartsTable()`.
  - Config UI: `renderOptimizerConfig()`, kerf/scrap/transport/bulk/margin toggle handlers, `runOptimization()` (the "go" button). Toggles go through `_applyOptimizerSetting()`, which writes to the open job's settings if a job is loaded, otherwise to the global settings.
  - Results UI: tabs for partlist (`renderSandboxPartlistTab`), shopping list (`renderShoppingListTab`, with purchase-checkbox tracking `toggleShoppingItemPurchased`), and analytics (`renderAnalyticsTab`). `executeCommitToStock()` converts leftover offcuts from a completed job into new `stock` rows.
- **`js_bulk_margin.html`** — bulk material rows (`computeBulkResults`) and the global safety margin (`computeMarginTopups`). Their results are kept out of the packer's results and only merged into the shopping list (`mergeShoppingResults`), so they never appear in diagrams or analytics.
- **`js_canvas.html`** — draws the actual cut diagrams (`renderDiagramsTab`): lays out each purchased board/sheet as a diagram (boards as HTML bars, sheets on a `<canvas>`) showing where each part and each offcut sits, reading kerf/trim/transport settings from `appState.settings`.
- **`js_printing.html`** — builds printable HTML in a new browser window/tab (`printPartsTable`, plus label/shopping-list print variants) — a pure client-side `window.open()` + generated markup, no PDF library.
- **`js_import.html`** — the CSV import pipeline backing `view_import.html`: file parse → header/column mapping → unit-mismatch detection (`checkUnitMismatch`) → confirm → bulk-insert into `appState.parts`.
- **`js_export.html`** — CSV export of the parts list (`buildPartsCsv`, `exportPartsToCsv`), with protection against spreadsheet formula injection.
- **`js_welcome_tour.html`** — first-run onboarding: a step-by-step overlay tour (`showWelcomeTour`/`tourNext`/`tourPrev`) plus a persistent "getting started" checklist widget for desktop users, gated on `appState.settings.tourComplete`/`checklistDismissed`.

## 6. Data model (`appState`)

Everything lives in one big in-memory JS object, `appState`, mirrored to `localStorage` and to the Google Sheet. Shape (from `initialAppState` in `js_state.html`; `stores` and `ui` are added by `finalizeBoot()`):

```
appState = {
  materials: [...]     // Tier 1: wood species/treatments dictionary
  profiles:  [...]     // Tier 1: cross-sections & sheet thicknesses (no lengths)
  catalog:   [...]     // Tier 2: what stores sell — material+profile+length+price
  stock:     [...]     // Tier 2: physical inventory on hand
  stores:    [...]     // Tier 2: vendor names, referenced by catalog.storeId
  projects:  [...]     // Tier 3: top-level projects
  groups:    [...]     // Tier 3: sub-assemblies within a project
  parts:     [...]     // Tier 3: the master cutlist, one row per piece needed
  jobs:      [...]     // saved optimizer sandbox runs
  settings:  { baseUnit, displayUnit, bladeKerf, cutoffThreshold, factoryEdgeTrim, ... }
  ui:        {}         // ephemeral UI-only state (not part of the original schema, added defensively)
  local_timestamp: <ms epoch>   // stamped on every save
}
```

All physical measurements are stored internally in **millimeters** regardless of the user's preferred display unit; `parseToBaseUnit`/`formatForDisplay` (in `js_utils.html`) convert at the input/output boundary. IDs are app-generated strings like `PROJ-<timestamp>-<index>` (see `autoHealMissingIDs`), not Sheet row numbers. Tables refer to each other by these IDs (e.g. `part.profileId`), while each save simply rewrites whole tabs.

The list of tables is repeated in several places: `TABS` in `Code.gs`, and in `js_state.html` in `finalizeBoot()`, `autoHealMissingIDs()`, `FULL_BACKUP_TABS` and the default states used by reset and restore. A new table must be added to all of them.

`latestResults` and `stagingParts` also live on `appState` at runtime but are stripped before every save (`TRANSIENT_STATE_KEYS`).

Thumbnails (base64 project cover images) and the Archive are **not** part of `appState` — they're synced via separate `google.script.run` calls to their own Sheet tabs, specifically to keep the main state payload small (relevant given the ~45KB/cell chunking logic in `Code.gs`).

## 7. End-to-end data flows

**Boot:**
`DOMContentLoaded` → `loadState()` → read `localStorage` (fallback) → `google.script.run.getAppStateFromSheet()` → `Code.gs:getAppStateFromSheet()` reads all Sheet tabs → JSON string back to client → `handleCloudDataResponse()` picks a copy with `decideBootSource()` (conflict modal only if both sides changed) → `finalizeBoot()` sanitizes + renders everything + routes to the right initial view → `fetchProjectThumbnails()` runs separately (2 s after page load) to backfill images without blocking boot.

**Any edit (e.g. add/update/delete a part, project, stock row, setting):**
Domain handler mutates `appState` directly in memory → calls `saveState()` → `localStorage` written **immediately** (synchronous, so a crash/close right after an edit doesn't lose data locally) → sync indicator shows "saved locally" → a 3s debounce timer is (re)armed → after 3s of no further edits, `triggerCloudSync()` fires → `google.script.run.saveAppStateToSheet()` → `Code.gs` takes the script lock and overwrites every table tab wholesale from the JSON payload → success/failure updates the sync indicator.

**Optimizer run:** user selects parts/settings in the Cutlist view → `runOptimization()` → `prepOptimizerData()` groups parts → `runPackingEngine()` runs `pack1D`/`pack2D`(/Transport variants) per group against available `stock`+`catalog` → `computeBulkResults()`/`computeMarginTopups()` add shopping-list-only lines → results feed the partlist, shopping list and analytics tabs and `js_canvas.html`'s diagram renderer → optionally `executeCommitToStock()` writes new `stock` rows (offcuts) back into `appState`, going through the normal `saveState()` path.

**Archive:** `executeDeepFreeze(projectId)` bundles project+groups+parts+thumbnail+used materials/profiles → `google.script.run.archiveProjectToSheet()` (separate Sheet tab, separate from live tables) → project can later be restored (`restoreArchivedProject`, which re-resolves material/profile IDs against whatever currently exists) or permanently deleted.

**CSV import:** `view_import.html` wizard → `js_import.html` parses the file client-side, maps columns, flags unit mismatches → on confirm, rows are pushed into `appState.parts` and go through the normal `saveState()` cloud-sync path — there's no server-side import endpoint.

## 8. Cross-cutting mechanisms worth knowing about

- **No client-side router** — 4 views exist simultaneously in the DOM; `navigateTo()` just toggles `.d-none` and calls a few view-specific init functions.
- **No component framework** — everything is direct DOM manipulation / template-string `innerHTML` building (e.g. `renderProjectsTable`, `renderStockTable`, `buildPartsReadRowInner`), no Vue/React/etc.
- **Global mutable state** — `appState` is a single global object every file reads/writes directly; there's no store abstraction, no pub/sub, no immutability — renders are triggered by explicit function calls after each mutation, not reactively.
- **Mobile vs desktop divergence** — `window.innerWidth < 768` gates both initial routing (in `finalizeBoot()`) and a parallel "mobile bar" UI in `js_jobs.html`, on top of the same underlying views (Bootstrap responsive classes handle most layout, but some behavior is JS-branched).
- **i18n** is a giant static dictionary + `t()`/`data-i18n` attribute scan, applied after every state load/change.
- **Offline behavior today**: `localStorage` already acts as an instant local cache/fallback and the app can boot from it if the cloud call fails — but this is a data-resilience feature, not a PWA (in this version: no service worker, no asset caching, no install/offline-shell capability, and see §2 for why that's structurally hard while served by Apps Script). The `PWA` branch solves this by hosting the page elsewhere.

## 9. Summary for someone new to this codebase

This is a monolithic, vanilla-JS (no framework, no bundler) single-page app that happens to be delivered through Google Apps Script's HTML templating instead of a normal web server, with a Google Sheet as its only datastore and `google.script.run` as its only client↔server transport. All ~21k lines of frontend code share one global scope, one global `appState` object, and one save pipeline (instant local write + debounced full-state cloud overwrite with a conflict prompt when both sides changed). The interesting domain logic — the bin-packing optimizer (`js_optimizer.html`) and its diagram renderer (`js_canvas.html`) — is self-contained and doesn't depend on the Apps Script specifics; almost everything else (state sync, thumbnails, archive, starter pack) is written directly against the `google.script.run`/Sheet-as-DB model, which is why the PWA version works by replacing `google.script.run` with a local stand-in.
