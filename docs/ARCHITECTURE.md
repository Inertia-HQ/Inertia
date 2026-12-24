# KovaaK's Benchmark Tracker â€” Architecture

> Living design document. Update after every phase.
> Last updated: Phase 0 (Shell) â€” revision 2 (tier colors per benchmark,
> leaderboard RANK/Overall/ACC sources, curation schema gaps, naming).

---

## 1. Goal

A 100% native desktop application for tracking and analyzing KovaaK's benchmark
progress against a Steam profile. Native window, native widgets, native file
dialogs, charts drawn with `QPainter` / Qt Charts.

The EVXL screenshots are a **feature checklist only** â€” they are not a visual
template. We borrow only the dark-friendly contrast hierarchy
(background / card / border / muted text / accent), not exact styling.

**Identity.** Working app name: **KovaaK's Benchmark Tracker**. The GitHub
repository `https://github.com/Inertia-HQ/Inertia` hosts the curation data,
issue tracker, and release artifacts. The app is not the Inertia project; it
consumes its curation file and carries the required attribution (see Â§2).

---

## 2. Stack (locked)

| Concern            | Choice                                                |
|--------------------|-------------------------------------------------------|
| Language           | C++20                                                 |
| UI framework       | Qt 6 Widgets (6.7+)                                   |
| Build              | CMake + Ninja                                         |
| Dependencies       | vcpkg or Qt Online Installer                          |
| Platform           | Windows first (MSVC); portable where free             |
| Networking         | `QNetworkAccessManager`                               |
| JSON               | `QJsonDocument` / `QJsonObject` / `QJsonArray`        |
| Local settings     | `QSettings` + small local JSON (`curation.json`)      |
| Charts             | Custom `QWidget` + `QPainter` (or Qt Charts if exact look preserved) |
| Local database     | **None.** The API is the source of truth.             |

Explicitly forbidden: Electron, Tauri, QWebEngine, any embedded browser, any
HTML UI, any WebView.

**License:** GPLv3 (`LICENSE`) + Section 7(b) attribution term (`NOTICE`).
The attribution credit must be visible inside the application UI
(`AboutDialog` â†’ About / Credits / Legal Notices) in every distributed build.

Required credit text (exact):

> Honorable mention to â€” https://github.com/Inertia-HQ/Inertia

---

## 3. Hard constraints

1. **Instant launch** â€” `MainWindow::show()` visible in < 300 ms. No network,
   no large parsing, no blocking I/O before first paint.
2. **No blocking HTTP on the UI thread** â€” all requests run on worker
   `QObject`s on a `QThreadPool`; results are delivered to the UI via queued
   signals.
3. **Catalog fetched once** â€” after `show()`, per window open, per active
   profile. No timer, no polling loop.
4. **Scores fetched lazily** â€” only when the user opens a benchmark page
   (including switching to a difficulty sibling), only for the active Steam
   profile.
5. **Refresh is scoped** â€” the per-benchmark Refresh button refetches only that
   benchmark for the active profile. Disabled while in flight. Old data is kept
   on error.
6. **Multi-profile tabs** â€” user adds a profile via Steam ID, vanity ID, or
   profile URL. Normalized to `steamId`. Each tab owns its own
   `loading / loaded / error` state and its own score cache. Switching tabs
   never refetches the catalog.
7. **Leaderboards use KovaaK's website usernames** â€” `webappUsername` when
   present, otherwise `steamAccountName`.
8. **Modular shell** â€” `MainWindow` touches pages only through `PageRegistry`.
   Adding a page is one registration line.
9. **Theme via QSS** â€” no hard-coded colors in page code. Tier colors are API
   data, per benchmark (Â§6.2), not QSS.
10. **Attribution credit in UI** â€” every distributed build shows the exact
    credit string from Â§2 in About / Credits / Legal Notices. It must not be
    removed, obscured, or replaced.
11. **Bounded leaderboard sampling** â€” never loop all pages of a global
    leaderboard. Fetch a bounded slice only (default `page=0&max=100`, or a
    configured top-N). Charts derived from this sample are labelled as sampled.

---

## 4. Module boundaries

```
src/
  main.cpp                Entry point â†’ Application::run()
  app/                    Application, MainWindow, PageRegistry
  api/                    ApiClient, ApiWorker, ApiTypes
  stores/                 ProfileStore, BenchmarkStore, CurationStore
  core/                   ProfileId, RankCalculationEngine, types
  models/                 QAbstractTableModel / QAbstractListModel subclasses
  pages/                  DirectoryPage, BenchmarkPage, ChartsPage,
                          LeaderboardsPage, HeatmapPage
  dialogs/                BrowseAllDialog, ScenarioPoolDialog, AddProfileDialog,
                          AboutDialog
  widgets/                Page-agnostic reusable widgets
  theme/                  dark.qss
resources/                curation.json (bundled seed)
LICENSE                   GPLv3 text
NOTICE                    Section 7(b) attribution + third-party notices
```

| Module     | Owns                                                              | Must not own                       |
|------------|-------------------------------------------------------------------|------------------------------------|
| `api/`     | HTTP pagination, JSON validation, signals                         | UI, stores, caching policy         |
| `stores/`  | Cached data, pins, per-profile state, emit signals                | Widgets, direct HTTP               |
| `core/`    | Pure logic (rank calc, profile normalization)                     | Qt UI, network                     |
| `models/`  | `QAbstractTableModel` / `QAbstractListModel` plumbing             | Network, page logic                |
| `pages/`   | Page behavior and layout                                          | `MainWindow`, direct HTTP          |
| `widgets/` | Reusable custom-painted widgets                                   | Store ownership                    |
| `theme/`   | Colors, spacing, contrast hierarchy                               | Page code                          |

**Constructor-injected stores.** Pages receive stores via their constructor.
No page reaches into `MainWindow`, no page creates its own `ApiClient`.

---

## 5. Data flow

### 5.1 Startup

1. Construct `ProfileStore`, `BenchmarkStore`, `CurationStore`, `ApiClient`,
   `PageRegistry`.
2. Load bundled `curation.json` and `QSettings` synchronously (small, fast).
3. Call `MainWindow::show()`.
4. **After first paint**, a queued invocation triggers the catalog fetch for the
   active profile and the background `curation.json` check. Nothing before this
   point touches the network.

### 5.2 Catalog

`ApiClient::fetchCatalog(username)` loops
`GET /benchmarks/player-progress-rank?username={username}&page={n}&max=300`
**sequentially** (never burst) until `page >= ceil(total / max)`. On completion
it emits `catalogReady(QVector<CatalogEntry>)`.

`BenchmarkStore` stores the catalog vector, featured groups, and pins. Both
`DirectoryPage` and `BrowseAllDialog` read the same in-memory catalog â€” zero
additional network for Browse All.

### 5.3 Profile tabs

`ProfileStore` normalizes input â†’ `steamId` and owns:

- the list of open tabs,
- the active tab,
- per-tab `loading / loaded / error` state,
- the last active tab.

Numeric Steam IDs (17-digit `7656â€¦` strings) are accepted directly without
resolution. Vanity ID / profile URL resolution is pending a confirmed endpoint
(see 6.6) and is blocked for Phase 5.

Catalog and score caches are keyed by `steamId`. Switching tabs selects cached
state and **does not** refetch the catalog. Adding a new profile is an explicit
action that may trigger one catalog fetch for that profile.

### 5.4 Benchmark page

Opening a benchmark requests scores only for `(activeSteamId, benchmarkId)`.
Switching a difficulty tab (sibling benchmark ID from
`difficultyVariants`, Â§7) loads that sibling **lazily under the same rule** â€”
one fetch for the newly selected benchmark, cached per `(steamId, benchmarkId)`.
Switching back uses the cache. The Refresh button refetches only the currently
displayed benchmark; old data is kept on error.

`ChevronBar` thresholds and colors always come from the API response of the
**currently loaded benchmark** (`rank_maxes[]`, `ranks[].color`). The client
never invents thresholds or tier colors.

### 5.5 Rank calculation

Precedence, highest to lowest:

1. **User override** â€” "Use Custom Rank Calculation" checkbox + dropdown.
2. **Curation default** â€” `curation.json â†’ benchmarkDefaults[benchmarkId].rankCalculationId`.
3. **Backend rank** â€” see 8.1 for which field is used where.

Custom calculation replaces **only** the overall rank badge / points / Volts.
Per-scenario tier thresholds and chevron bars always come from the API.

Toggling the calculation recomputes from already-loaded scores â€” **no refetch**.

### 5.6 Curation update

1. Bundled seed in `resources/curation.json` is loaded first.
2. After `show()`, a background fetch pulls the latest `curation.json` from
   `https://raw.githubusercontent.com/Inertia-HQ/Inertia/main/resources/curation.json`.
3. Validate JSON â†’ write temp file â†’ atomic replace.
4. Emit a `CurationStore` reload signal. No restart required.

---

## 6. API contracts

All endpoints are `https://kovaaks.com/webapp-backend/...`.
**Never invent endpoints or JSON keys.**

### 6.1 Benchmark catalog + player progress

```
GET /benchmarks/player-progress-rank?username={username}&page={n}&max=300
```

```json
{
  "page": 0,
  "max": 300,
  "total": 831,
  "data": [
    {
      "benchmarkName": "string",
      "benchmarkId": 427,
      "benchmarkIcon": "https://...",
      "benchmarkAuthor": "string|null",
      "type": "benchmark|workout|competition",
      "tintRanks": true,
      "rankName": "No Rank",
      "rankIcon": "https://...",
      "rankColor": "#ffc300"
    }
  ]
}
```

Pagination: `page = 0 .. ceil(total / max) - 1`, sequential requests.

`tintRanks` controls whether directory card rank accents are tinted with
`rankColor`; when false, use the neutral badge style.

### 6.2 Per-benchmark scores + rank thresholds

```
GET /benchmarks/player-progress-rank-benchmark?benchmarkId={id}&steamId={steamId}&page={n}&max=100
```

Confirmed shape (from `benchmarkId=427.json`):

```json
{
  "benchmark_progress": 117478.82,
  "overall_rank": 2,
  "categories": {
    "Dynamic Clicking": {
      "benchmark_progress": 10795,
      "category_rank": 2,
      "rank_maxes": [5000, 10000, 15000, 20000],
      "scenarios": {
        "VT Pasu Advanced S5": {
          "score": 95498,
          "leaderboard_rank": 600,
          "scenario_rank": 1,
          "rank_maxes": [910, 1020, 1110, 1240],
          "leaderboard_id": 98023
        }
      }
    }
  },
  "ranks": [
    { "icon": "â€¦", "name": "No Rank",    "color": "#ffffff", â€¦ },
    { "name": "GRANDMASTER", "color": "#ffffff", â€¦ },
    { "name": "NOVA",        "color": "#ffffff", â€¦ },
    { "name": "ASTRA",       "color": "#ffffff", â€¦ },
    { "name": "CELESTIAL",   "color": "#ffffff", â€¦ }
  ]
}
```

Parsing notes:

- `categories` is **subcategory-flattened**, not nested.
- `overall_rank`, `category_rank`, `scenario_rank` are **0-based indices** into
  `ranks[]`.
- `ranks[].color` is authoritative **per benchmark** â€” tier colors can differ
  between benchmarks and are never hard-coded. Use the hex from the response
  for the benchmark currently loaded. In the 427 sample above every tier is
  `#ffffff`; that is the API's answer for 427, not a placeholder â€” other
  benchmarks may return non-white tier colors.
- If a `ranks[].color` entry is missing or empty, fall back to a neutral
  color. Do not invent a per-tier palette.
- Scenario and category `score` values are stored Ã—100 (`95498 â†’ 954.98`).
  **Always convert before threshold math.**
- **No accuracy field exists** in this payload. Do not invent one.
- **Per-scenario %** is progress within the achieved tier:

  ```text
  scoreVal = raw_score / 100.0
  pct = (scoreVal - rank_maxes[tier-1]) / (rank_maxes[tier] - rank_maxes[tier-1])
  ```

  with `rank_maxes[-1] = 0`, clamped to `[0, 1]`, top tier capped at 100%.
  Verified against reference screenshots (Pasu 954.98 â†’ ~40.9%;
  Popcorn 900 â†’ ~27%).
- Category grouping (`Clicking` / `Tracking` / `Switching`) is not explicit.
  For the Voltaic benchmark the subcategory name suffix (`â€¦ Clicking`,
  `â€¦ Tracking`, `â€¦ Switching`) is a reliable separator. The heuristic lives in
  one place so it can be replaced by curation metadata later.
- This payload does **not** contain difficulty metadata. Difficulty variants are
  separate benchmark IDs (see Â§7, `difficultyVariants`).
- **Not present in this payload:** `runs`, any points/rating value beyond
  `benchmark_progress`, and accuracy. The reference profile header's "Runs"
  and the number beside the rank badge are **hidden until a source is
  confirmed**; do not derive them.

`ChevronBar` is built client-side from `rank_maxes[i]` + `ranks[i].color` of
the loaded benchmark.

### 6.3 Popular scenarios

```
GET /scenario/popular?page={n}&max=100
```

```json
{
  "page": 0, "max": 100, "total": 66592,
  "data": [
    {
      "rank": 1,
      "leaderboardId": 8680,
      "scenarioName": "KovaaKs Sandbox Intro Scenario",
      "scenario": { "aimType": "Other", "authors": [""], "description": "â€¦" },
      "counts": { "plays": 6973854, "entries": 2152881 },
      "topScore": { "score": 5520 }
    }
  ]
}
```

`leaderboardId` is the foreign key for global leaderboards. `total` is the
scenario count.

### 6.4 Global scenario leaderboard

```
GET /leaderboard/scores/global?leaderboardId={id}&page={n}&max=100
```

```json
{
  "total": 939689, "page": 0, "max": 100,
  "data": [
    {
      "steamId": "76561198388691078",
      "score": 1960.44,
      "rank": 1,
      "steamAccountName": "zzz",
      "webappUsername": null,
      "kovaaksPlusActive": false,
      "country": null,
      "attributes": {
        "fov": 103,
        "cm360": 80.00150299072266,
        "epoch": 1786904121949,
        "kills": 199,
        "accuracyDamage": 98514,
        "challengeStart": "02:14:19.922",
        "clientBuildVersion": "3.9.6.2026-07-31-12-50-24-â€¦"
      }
    }
  ]
}
```

Parsing notes:

- Display username: `webappUsername` if non-null, otherwise `steamAccountName`.
- `country` is a nullable ISO code, sometimes mixed-case â€” normalize to
  lowercase for flag lookup.
- `attributes.cm360` may be `0` or missing â€” treat as outlier and drop.
- `total` is the total entry count; pagination uses `page` / `max`.
- `DATE` is derived from `attributes.epoch` (unix ms â†’ local date).
- **`attributes.accuracyDamage` is raw damage, not an accuracy percentage.** The
  leaderboard ACC % column cannot be derived from this payload alone. ACC is
  **pending** â€” the column is hidden until a confirmed accuracy source exists.
  Do not compute a fake percentage.
- **RANK badge + % on leaderboard rows** requires joining each row's `score`
  against `rank_maxes[]` + `ranks[]`. A scenario (`leaderboardId`) can belong
  to several benchmarks with different thresholds, and this payload carries no
  thresholds. Resolution rule:
  - **Opened from a benchmark page** â†’ use that benchmark's thresholds (already
    loaded; zero extra fetch).
  - **Standalone Leaderboards page** â†’ look up
    `curation.json â†’ canonicalBenchmarkByLeaderboard[leaderboardId]`; if
    present, fetch that benchmark payload once (cached per `leaderboardId`) and
    use its thresholds.
  - If neither applies (no curated mapping), **hide the RANK badge** for that
    scenario. Do not guess a benchmark.
  - Cache the threshold join per `leaderboardId` for the session; never refetch
    per row.

### 6.5 In-app computed (not endpoints)

The following are **derived in-app**, with bounded sampling:

- **Sensitivity distribution** (min / Q1 / median / mean / Q3 / max +
  histogram) â€” computed from **page 0 only** (`max=100`) of
  `leaderboard/scores/global` via `attributes.cm360`, dropping `cm360 == 0`.
  UI labels it as a sample (e.g. "sampled from top 100 entries"). Never loop all
  pages to compute this.
- **Global scenario rank heatmap** (scenario Ã— tier count or %) â€” computed by
  bucketing the same bounded sample (top-N per scenario) against each scenario's
  `rank_maxes[]`. UI labels it as sampled. A dedicated aggregate endpoint, if
  one ever exists, would replace the sampling in one place.
- **Global Rank Distributions** â€” counts / cumulative / percentile per tier,
  computed from the bounded top-N sample of every scenario in the benchmark
  pool, bucketed by each scenario's `rank_maxes[]`. Filter controls act on the
  sampled dataset. Always captioned as sampled; no aggregate endpoint exists.
- **Rank Performance** (Category / Subcategory / Scenarios Ã— Chart / List) â€”
  computed from the already-loaded benchmark payload (no leaderboard needed):
  per-scenario progress % (formula in 6.2) aggregated per category/subcategory
  for the active profile.
- **Leaderboards "Overall"** â€” the per-scenario global endpoints have no
  overall equivalent. "Overall" is defined as an aggregate over the benchmark
  pool's per-scenario top-N samples (pool chosen the same way as the RANK badge
  in 6.4: entered-from-benchmark or `canonicalBenchmarkByLeaderboard`). It is
  labelled sampled. If no pool is resolvable, the "Overall" toggle is disabled
  and only per-scenario view is offered.
- **Scenario pool config** â€” lives in `curation.json â†’ scenarioPools[benchmarkId]`,
  not in any endpoint. Read-only display + Configure modal.

### 6.6 Still pending (do not invent)

- **Profile resolution endpoint** â€” Steam ID / vanity / profile URL â†’ `steamId`.
  Numeric Steam IDs work without it; vanity/URL resolution is blocked for
  Phase 5 until a real endpoint is confirmed.
- **Leaderboard ACC % source** â€” pending; see 6.4.
- **Benchmark payload fields for "Runs" and the number beside the rank badge**
  â€” pending; hidden until confirmed (see 6.2).
- **Any aggregate endpoint for sensitivity / distributions / heatmap** â€”
  optional; bounded sampling is the current plan.

Known and finalized:

- GitHub repo: `https://github.com/Inertia-HQ/Inertia`
- Curation raw URL:
  `https://raw.githubusercontent.com/Inertia-HQ/Inertia/main/resources/curation.json`
- Issue new URL:
  `https://github.com/Inertia-HQ/Inertia/issues/new?template=benchmark_feature_request.yml&benchmark_id=â€¦&benchmark_name=â€¦`

---

## 7. Curation data

`resources/curation.json` â€” bundled seed, updated in background from the raw
GitHub URL in 5.6.

```json
{
  "version": 1,
  "featuredGroups": [
    { "label": "Voltaic", "benchmarkIds": [427, 431, 432] }
  ],
  "notableCreators": [
    { "label": "m0narcs", "benchmarkIds": [] }
  ],
  "tags": [
    { "label": "Mixed",    "benchmarkIds": [427] },
    { "label": "Tracking", "benchmarkIds": [] }
  ],
  "difficultyVariants": {
    "427": {
      "Introduction": 426,
      "Intermediate": 431,
      "Advanced": 460
    }
  },
  "canonicalBenchmarkByLeaderboard": {
    "98023": 427
  },
  "benchmarkDefaults": {
    "427": { "rankCalculationId": "vt-energy" }
  },
  "rankCalculations": [
    {
      "id": "basic",
      "name": "Basic",
      "generic": true,
      "description": "Simple aggregation of scenario ranks.",
      "engine": "mean-rank",
      "params": {}
    },
    {
      "id": "generic-energy",
      "name": "Generic Energy",
      "generic": true,
      "description": "Each subcategory contributes its best scenario energy; combined with an arithmetic mean. Energy scores are capped at (max rank + 1). 1 fake rank below the first rank. The mean determines the final rank.",
      "engine": "energy-mean",
      "params": {
        "combine": "arithmetic",
        "capOffset": 1,
        "fakeRankBelow": 1,
        "ignoreStrafe": false
      }
    },
    {
      "id": "vt-energy",
      "name": "Voltaic Energy",
      "generic": false,
      "description": "Each subcategory contributes an \"energy\" score based on its best non-strafe scenario. These energy scores are combined using a harmonic mean. Energy scores are capped at (max rank + 1). 1 fake rank below the first rank. The harmonic mean determines the final rank.",
      "engine": "energy-mean",
      "params": {
        "combine": "harmonic",
        "capOffset": 1,
        "fakeRankBelow": 1,
        "ignoreStrafe": true
      }
    }
  ],
  "scenarioPools": {
    "427": {
      "categoryMin": 8,
      "subcategoryMin": 4,
      "rankUsesBest": 9,
      "selectedScenarios": ["â€¦"],
      "excludedScenarios": ["â€¦"]
    }
  }
}
```

Rules:

- `featuredGroups` â€” front-page Featured / Aim Groups section.
- `notableCreators` â€” optional front-page Notable Creators section, capped
  (e.g. max 12â€“24 cards). Omit or empty â†’ section hidden.
- `tags` â€” drives the DirectoryPage tags row. Counts are computed from the
  loaded catalog by intersecting `benchmarkIds` with catalog entries. Omit or
  empty â†’ tags row hidden. No tag data comes from the API.
- `difficultyVariants` maps a base `benchmarkId` to sibling benchmark IDs per
  difficulty tab. If a benchmark has no entry here, difficulty tabs are not
  shown (single view). The 6.2 payload itself has no difficulty metadata.
- `canonicalBenchmarkByLeaderboard` maps a `leaderboardId` to a benchmark whose
  `rank_maxes[]` / `ranks[]` are used for standalone leaderboard RANK badges
  and the "Overall" aggregate (Â§6.4, Â§6.5). Missing entry â†’ badge hidden /
  Overall disabled for that scenario.
- `scenarioPools[benchmarkId]` is **fixed by curation**. `selectedScenarios` is
  the authoritative eligible pool; `excludedScenarios` lists catalog scenarios
  explicitly unchecked (shown disabled/unchecked in the read-only Configure
  modal). Category/subcategory minimums and `rankUsesBest` drive eligibility
  status text only; users cannot edit the pool.
- `rankCalculations` includes both `generic-energy` and `vt-energy` so the UI
  note in 8.3 matches the registry.

Update procedure:

1. Fetch raw URL after `show()`.
2. Validate JSON against the expected shape.
3. Write to a temp file next to the target.
4. Atomic `os.replace` equivalent.
5. Emit `CurationStore::changed` â€” pages re-bind without restart.

---

## 8. Rank calculation

### 8.1 Precedence and backend rank source

1. **User override** ("Use Custom Rank Calculation" + dropdown).
2. **Curation default** (`curation.json â†’ benchmarkDefaults[benchmarkId].rankCalculationId`).
3. **Backend rank**:
   - On **directory cards**: catalog `rankName` / `rankColor` (6.1).
   - On the **benchmark page** (payload loaded): `overall_rank` â†’
     `ranks[overall_rank].name` / `.color` (6.2) is authoritative for the page
     header, because it matches the per-scenario thresholds in that payload.

A calculation ID that maps to an unknown engine type is **ignored** and falls
back to the next precedence level. This protects older apps from newer
curation files.

### 8.2 Engines

| Engine        | Params                                                      |
|---------------|-------------------------------------------------------------|
| `mean-rank`   | `{}`                                                        |
| `energy-mean` | `combine` = `arithmetic` \| `harmonic`, `capOffset`, `fakeRankBelow`, `ignoreStrafe` |

Inputs: scenario scores (converted from Ã—100), `rank_maxes[]`, `ranks[]`,
fixed scenario pool (`selectedScenarios`, `rankUsesBest`, `ignoreStrafe`).
Output: overall rank index/name + Volts/points.

### 8.3 UI panel

Note text displayed above the controls:

> Most rank calculations are NOT generic (depend on amount of ranks and
> difficulties). `basic` and `generic-energy` are some starting points that
> are generic.

Controls:

- Checkbox: **Use Custom Rank Calculation**
- Dropdown: registry calculations (label marks generic vs. specific)
- Description box: the selected calculation's `description`

Toggling or recomputing never refetches scores.

---

## 9. Screens and feature inventory

### 9.1 Home / Directory (`DirectoryPage`)

- Top bar: app title, search box (modes: Bench / Cat/Sub / Scen), nav tabs,
  active profile indicator.
- Tags row with counts, driven by `curation.json â†’ tags` intersected with the
  loaded catalog. Hidden when `tags` is empty. "Showing X/Y" for pinned and
  featured, **Random** button (picks a random benchmark from the featured /
  pinned sections, not the whole catalog).
- Sections:
  - **My Pinned / Favorites** â€” user-pinned IDs from `QSettings`, resolved
    against the catalog. Empty state hint when none.
  - **Featured / Aim Groups** â€” from `curation.json â†’ featuredGroups`.
  - Optional limited **Notable Creators** â€” from
    `curation.json â†’ notableCreators`, capped (e.g. max 12â€“24 cards). Hidden
    when absent.
- The full remaining catalog (~800 entries) is **not** shown on the front page.
  It lives exclusively in `BrowseAllDialog`.
- 3-column benchmark card grid:
  - Left accent stripe
  - Name + author/group label
  - Rank badge colored by `rankColor` (respecting `tintRanks`; overridden rank
    when a custom calculation applies)
  - Pin / favorite star
  - Optional UPDATED / NEW badge
- `+ ADD BENCHMARK` / **Browse all benchmarks** button opens `BrowseAllDialog`.
- Pinned IDs missing from the catalog show an "unavailable" state + Unpin.

### 9.2 Browse All (`BrowseAllDialog`)

- Uses the already-fetched in-memory catalog â€” **zero** additional network.
- Search by name, author, type filter (benchmark / workout / competition).
- Shows all catalog entries via `QTableView` / `QListView` (virtualized).
- Per-row actions:
  1. Pin / unpin locally (QSettings; only this user sees it).
  2. Request featured â€” opens the GitHub issue URL with `benchmark_id` and
     `benchmark_name` prefilled; disabled if already featured in curation.
- Pinned IDs missing from the catalog show an "unavailable" state + Unpin.

### 9.3 Benchmark detail (`BenchmarkPage`)

- Back button, data-driven difficulty tabs from
  `curation.json â†’ difficultyVariants[benchmarkId]` (e.g. Newcomer / Main /
  Veteran or Introduction / Novice / Intermediate / Advanced). If no entry
  exists, no difficulty tabs are shown. Switching a tab loads that sibling
  benchmark ID's scores on demand (same lazy rule as Â§3 constraint 4 and Â§5.4).
- Action buttons: **Playlist / Sharecode / Copy / Settings** are local/export
  stubs (clipboard text, local file export) unless backed by a confirmed
  contract; **Screenshot** captures the page widget; **Refresh** refetches this
  benchmark for the active profile.
- Scenario Pool bar (read-only) + Configure modal:
  `X of Y selected`, category/subcategory minimums, rank uses best N,
  eligibility status. Fixed by curation (Â§7).
- Profile header: avatar, name, overall rank badge, % (tier progress of the
  aggregate), points/Volts (when a calculation provides them). **Runs** and the
  number beside the rank badge are **not present in the payload** â€” hidden
  until a source is confirmed (Â§6.2, Â§6.6). Calc dropdown.
- Scenario table grouped category â†’ subcategory:
  - Scenario, Score + % (formula in 6.2)
  - Tier columns with icon + `ChevronBar`
  - **Energy column** â€” shown only when the effective overall calculation is
    an `energy-mean` engine. Rendered on the **subcategory** row (the energy
    value is per subcategory, not per scenario). Hidden for `mean-rank` and for
    backend-rank fallback.

`ChevronBar` is a custom `QWidget` with `QPainter`: slanted/chevron polygon
filled by percentage, threshold number centered, colored by the tier color
from API `ranks[]` **of the currently loaded benchmark** (tier colors are
per-benchmark; fall back to neutral if the color entry is missing).

### 9.4 Charts (`ChartsPage`)

- Radar chart with toggles (Category / Subcategory / Scenario,
  Subcategory Color / Rank Color, sort, Labels), left breakdown grouped by
  category â†’ subcategory with rank + %.
- Global Rank Distributions with filters (Difficulty, Complete Show/Merge,
  Unranked Hide/Show, Metric Counts/Cumulative/Percentile). **Computed from
  bounded top-N leaderboard samples** of the benchmark pool (Â§6.5); caption
  states it is sampled. No aggregate endpoint exists.
- Rank Distribution card and Rank Performance card (Category/Subcategory/
  Scenarios Ã— Chart/List). Rank Performance is computed from the loaded
  benchmark payload; Rank Distribution follows the sampled rule above.

All charts are custom `QWidget` + `QPainter` (or Qt Charts only if the exact
look is preserved). Distribution charts derived from sampled leaderboard data
(6.5) carry a "sampled" caption.

### 9.5 Leaderboards (`LeaderboardsPage`)

- Sensitivity distribution (cm/360): min / Q1 / median / mean / Q3 / max stats
  and box plot + histogram. **Computed from bounded sample** (page 0, max 100,
  drop cm360==0) per 6.5; caption notes the sample size.
- **Overall / Scenario toggle** â€” "Scenario" uses one `leaderboardId`.
  "Overall" aggregates the benchmark pool's per-scenario top-N samples (pool
  resolved via entered-from-benchmark or
  `canonicalBenchmarkByLeaderboard`, Â§6.4/Â§6.5); labelled sampled. If no pool
  is resolvable, the Overall toggle is disabled.
- Scenario search.
- Global / Friends / My Pos, username search.
- Pagination (explicit user-driven paging; never auto-loop all pages).
- Table columns: POS, PLAYER (with country flag), SCORE, RANK badge + %
  (resolution rule in Â§6.4 â€” hidden when no benchmark thresholds are
  resolvable), **ACC (pending â€” hidden until a real accuracy source exists)**,
  CM/360, DATE (from `attributes.epoch`), external/profile icons. Uses
  KovaaK's website usernames.
- Friends / My Pos tabs are stubs until profile/list endpoints are confirmed.

### 9.6 Heatmap (`HeatmapPage`)

- Global Scenario Rank Heatmap.
- VIEW: Heatmap / Ridgeline.
- COLOR: Rank / Heatmap.
- VALUES: % / #.
- CUMULATIVE: Off / On.
- UNRANKED: Hide / Show.
- Rows = scenarios, columns = tiers, colored cells with counts or percentages.
- Computed from the bounded leaderboard sample (6.5) bucketed by
  `rank_maxes[]`; caption notes the sampled basis.

---

## 10. GitHub feature-request flow

Repo: `https://github.com/Inertia-HQ/Inertia`
Template: `.github/ISSUE_TEMPLATE/benchmark_feature_request.yml`

Fields:

- `benchmark_id` (prefilled via URL query)
- `benchmark_name` (prefilled)
- `why_featured`
- `rank_calc` dropdown:
  - Backend rank (no custom calculation)
  - Existing custom calculation
  - Request a new custom calculation
- `existing_calc_id`
- `new_calc_details` â€” name, description, formula/pseudocode, generic or
  benchmark-specific, subcategory rules (best non-strafe, harmonic mean, caps,
  fake rank)
- `scenario_pool` notes â€” user may propose; final pool is fixed by curation

The in-app "Request featured" button opens:

```
https://github.com/Inertia-HQ/Inertia/issues/new?template=benchmark_feature_request.yml&benchmark_id=â€¦&benchmark_name=â€¦
```

via `QDesktopServices::openUrl`. Disabled if the benchmark is already featured.

---

## 11. Styling

All colors live in `src/theme/dark.qss`. No hard-coded colors in page code.

Reference hierarchy (not a visual copy):

| Role            | Approximate value   |
|-----------------|---------------------|
| Window          | `#101216`           |
| Panel / toolbar | `#1a1d23`           |
| Card            | `#1f2229`           |
| Border          | `#2a2e36`           |
| Muted text      | `#8a9099`           |
| Body text       | `#d6d9de`           |
| Emphasized text | `#f0f3f8`           |
| Accent          | `#3a5b8a` (selection) |

Rank colors, tier colors, and chevron colors come from API data **per
benchmark** (e.g. `ranks[].color`), not the QSS and not a global palette.

---

## 12. Phase plan

Each phase must compile and run before the next begins.

| Phase | Scope                                                                 | Status   |
|-------|-----------------------------------------------------------------------|----------|
| 0     | Shell: CMake, MainWindow, dark QSS, PageRegistry, empty page stack, profile tab placeholder, **AboutDialog with GPLv3 + Section 7(b) Inertia credit**, `LICENSE` + `NOTICE` files. Window show < 300 ms. No network. | shipped â€” AboutDialog + LICENSE/NOTICE to add if not present |
| 1     | Catalog pagination, BenchmarkStore, CurationStore, DirectoryPage (Pinned + Featured + optional Notable + optional tags), BrowseAllDialog over in-memory catalog. | TODO |
| 2     | BenchmarkPage: difficulty tabs via `difficultyVariants`, read-only Scenario Pool bar + modal, grouped scenario table, ChevronBar custom paint (per-benchmark tier colors), Energy column (energy-mean only, subcategory row), per-benchmark Refresh, lazy sibling fetch. | TODO |
| 3     | Rank calculation engine (mean-rank, energy-mean), precedence rules (8.1), calculation panel, unit tests. | TODO |
| 4     | Charts: RadarChartWidget, RankDistributionWidget (sampled), Rank Performance (from loaded payload), filters. | TODO |
| 5     | Profiles: ProfileTabBar, per-tab state and score cache. Numeric Steam IDs work; vanity/URL resolution blocked pending endpoint 6.6. | TODO |
| 6     | Leaderboards: bounded-sample sensitivity box plot + histogram, leaderboard table (ACC pending, RANK badge per Â§6.4), Overall/Scenario toggle (Â§9.5), search/pagination. | TODO |
| 7     | Heatmap / Rank performance with view / color / values / cumulative / unranked toggles (bounded sample). | TODO |
| 8     | Curation auto-update from Inertia-HQ/Inertia, GitHub issue flow, packaging (`windeployqt` / CPack folder distribution), verify About/Credits credit + `NOTICE` in packaged build. | TODO |

---

## 13. Known limitations and open contracts

- **Tier colors are per benchmark.** `ranks[].color` in the 427 sample is
  `#ffffff` for every tier; other benchmarks may return colored tiers. Never
  hard-code or globalize a tier palette; use the loaded benchmark's values
  with a neutral fallback for missing entries.
- **No accuracy field** in the benchmark-progress payload. UI "score + %"
  uses the tier-progress formula (6.2). If a separate accuracy endpoint becomes
  available it will replace this formula in one place.
- **Leaderboard ACC %** cannot be derived from `accuracyDamage` alone; column
  is pending and hidden until an accuracy source is confirmed (6.4).
- **Leaderboard RANK badge + %** requires joining against the scenario's
  `rank_maxes[]` + `ranks[]`; resolution rule and caching are in Â§6.4.
- **Sensitivity distribution, Global Rank Distributions, and heatmap** are
  computed client-side from a **bounded sample** (page 0 / top 100), labelled
  as sampled. Never loop all leaderboard pages.
- **Leaderboards "Overall"** is a sampled aggregate over the benchmark pool,
  not an API endpoint; disabled when no pool is resolvable (Â§6.5, Â§9.5).
- **"Runs" and the number beside the rank badge** in the reference profile
  header are not in the payload; hidden until a source is confirmed.
- **Category grouping** for the benchmark page uses the subcategory name
  suffix heuristic. When curation metadata provides explicit grouping, the
  heuristic will be removed.
- **Difficulty tabs** come from `curation.json â†’ difficultyVariants`, not from
  the score payload.
- **Profile resolution endpoint** not yet known â€” vanity/URL input for
  Phase 5 is blocked; numeric Steam IDs are accepted directly.
- **Scenario pool** is in-app curation data, not a KovaaK's endpoint.
- **Benchmark page action buttons** (Playlist / Sharecode / Copy / Settings)
  are local stubs until backed by contracts.
- **Friends / My Pos** leaderboard tabs are stubs until profile/list endpoints
  are confirmed.
- Front-page sections are a deliberate reduction from the original reference
  inventory: Pinned + Featured + optional Notable only; everything else lives
  in BrowseAllDialog.
- GitHub repo is finalized as `Inertia-HQ/Inertia`; curation raw URL and issue
  URL are in 6.6 and 10.

---

## 14. Coding conventions

- C++20, Qt 6 Widgets.
- Headers use `#pragma once`.
- Class names `PascalCase`, methods `camelCase`, members `m_` prefix.
- Stores emit signals; they never touch widgets.
- Pages inject stores via constructor; they never call `MainWindow` methods.
- No page builds its own `QNetworkAccessManager`.
- No hard-coded colors outside `src/theme/dark.qss`; tier colors come from the
  loaded benchmark's `ranks[].color`.
- Tabular data always flows through a `QAbstractTableModel` /
  `QAbstractListModel`; filtering/sorting via `QSortFilterProxyModel`.
- Unit tests live in `tests/` and are pure logic (no Qt event loop required).
- Never invent API endpoints or JSON keys.
- Never auto-loop unbounded pagination for leaderboards; use bounded samples
  and explicit user paging.
- Every distributed build must display the Inertia attribution credit in the
  About / Credits / Legal Notices view.
