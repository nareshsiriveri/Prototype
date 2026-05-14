# Scenario Hub — Component-Level Spec

> Reverse-engineered from the source screenshots in this folder (`IMG_6074..7.jpg`) and realised in `ScenarioHub-standalone.html`. This document is the contract: every screen, component, and interaction listed here is implemented in the prototype, and every change to the prototype should be reflected here.

---

## Table of Contents

1. [App shell](#1-app-shell)
2. [Home](#2-home)
3. [About Us](#3-about-us)
4. [Releases](#4-releases)
5. [RFI File Upload](#5-rfi-file-upload)
6. [MD File Download](#6-md-file-download)
7. [Scenario Management](#7-scenario-management)
8. [Manage Metadata drawer](#8-manage-metadata-drawer)
9. [Cross-cutting primitives](#9-cross-cutting-primitives)
10. [Suggested data model](#10-suggested-data-model)
11. [Suggested API contracts](#11-suggested-api-contracts)

---

## 1. App shell

**Layout:** 240px dark sidebar + main column (`grid-template-columns: 240px 1fr`). Same chrome as CWLnext. Minimum width 1200px; the page scrolls horizontally below that — by design, this is a workbench.

```
┌──────────┬───────────────────────────────────────┐
│  nav     │  topbar (crumbs · search · bell)      │
│ (sticky, │ ─────────────────────────────────────  │
│  dark    │                                       │
│  rail)   │  page                                 │
│          │                                       │
└──────────┴───────────────────────────────────────┘
```

### 1.1 Sidebar (`<aside class="nav">`)

Sticky to viewport, full-height, near-black (`--nav-bg: #161826`). Three vertical regions:

**Brand (`.nav-brand`)** — 28 × 28 violet-gradient mark with "SH" + two-line text: name "Scenario Hub" + sub "Risk platform · DEV". Bordered below by `--nav-line`.

**Nav sections** — exactly three, in order:

| Section header | Items | Badge |
|---|---|---|
| Workspace | Home, About Us | — |
| Data Operations | Releases, RFI File Upload, MD File Download | RFI Upload → `3` (hot/severe) |
| Library | Scenario Management | `37` (default/violet) |

Each item is a `<button class="nav-item">` with: 16 × 16 inline SVG icon (`stroke-width: 1.7`, `opacity: 0.85`), label, optional badge. The active item gets `.is-on` → background `--nav-bg-2`, white text, 2px violet `border-left`.

Item slugs (the `data-tab` attribute and the JS `CRUMBS` map key):

| Slug | Label |
|---|---|
| `home` | Home |
| `about` | About Us |
| `releases` | Releases |
| `rfi` | RFI File Upload |
| `md` | MD File Download |
| `scenarios` | Scenario Management |

**Foot (`.nav-foot`)** — 30 × 30 violet circle avatar with initials "YJ" + name "Yunjin Park" / role "Platform Lead". Bordered above by `--nav-line`, pinned to bottom via `margin-top: auto`.

### 1.2 Topbar (`<header class="topbar">`)

Sticky to top of the main column. Slim (10px vertical padding), light surface, bottom border `--line`. Five slots in order:

1. **Breadcrumbs (`.crumbs`)** — `{section} / {page}`, updated by `goTab()` from the `CRUMBS` map. The section is muted (`--ink-2`), separator is `--ink-3`, the current page (`.here`) is `--ink` weight 500.
2. **Spacer** (`.grow`).
3. **Search (`.topbar-search`)** — 320px wide, inset on `--surface-2`, placeholder "Search scenarios, releases…", trailing `⌘K` kbd hint.
4. **Theme toggle** — `.icon-btn#theme-toggle`, contains two inline SVGs (`.theme-moon` and `.theme-sun`). CSS shows only one based on `data-theme` on `<html>`. Click calls `toggleTheme()`, which flips the attribute and persists to `localStorage` under key `sh-theme`. On first load, `prefers-color-scheme` decides the starting mode.
5. **Notification bell** — `.icon-btn`, 32 × 32.

### 1.3 Navigation behaviour

Tab switching is client-side. The `goTab(name)` helper:
1. Toggles `.is-on` across all `.nav-item` elements.
2. Toggles `display` on each `<section class="page" data-page="…">` block.
3. Re-renders the breadcrumb from the `CRUMBS` map.
4. Scrolls to top.

In a real build, swap that out for router navigation (Next.js `<Link>`, React Router `<NavLink>`, etc.) — keep the `CRUMBS` mapping and the active-state CSS unchanged.

---

## 2. Home

**Route:** `/` (default tab)
**Components:** welcome banner, three feature cards, KPI strip.

### 2.1 Welcome banner
```
Hi {firstName}, welcome to Scenario Hub — DEV
{one-line description}
```
- H1: 26px, centred, weight 600, `-0.02em` letter-spacing.
- Sub: 13px `--ink-2`, centred.

### 2.2 Feature grid (3 × 1)
Cards (`.feature`) with violet-tinted 44 × 44 icon tile, title, paragraph. **Clicking a feature card navigates to a tab:**

| Card | Title | Target tab |
|---|---|---|
| 1 | Historical Data | `md` |
| 2 | Scenario Data | `scenarios` |
| 3 | Infrastructure Services | `releases` |

Hover state: 1px lift, `--shadow-sm`, border darkens to `--line-2`.

### 2.3 KPI strip
4 KPIs in a `repeat(4, 1fr)` grid below the feature cards.

| KPI | Source value (prototype) | Meta |
|---|---|---|
| Active Releases | 142 | Trailing 12 months |
| Scenarios Managed | 37 | 8 official · 29 working |
| Pending RFI Uploads | 3 | awaiting validation |
| Data Quality | 99.2% | last 30 days |

All values use `var(--mono)`.

---

## 3. About Us

**Route:** `/about`
**Layout:** two cards side by side (`grid-template-columns: 1fr 1fr`).

### 3.1 Purpose card
Prose explaining the platform's role plus a "Versioning policy" sub-section (separated by an in-card `<hr>`).

### 3.2 Contacts card
Stack of three contact rows (Platform Lead / Scenario SME / Data Operations), each with a tone chip (`tone-accent` / default / `tone-ok`).
Below the divider: an SLA table with three rows (RFI ingestion → T+1 BD, Release publication → Monthly, Scenario metadata change → T+0).

---

## 4. Releases

**Route:** `/releases`
**Source screenshot:** IMG_6075.jpg

### 4.1 Page header
- Title: "Releases"
- Sub: "Market-data releases · click any row to inspect the run."
- Actions: `[Export CSV]` (ghost) `[New release]` (accent).

### 4.2 Filter bar (single card)
4-column grid (2fr · 1fr · 1fr · 1fr):
- Search input ("Run id, file name…")
- Run status select (Any / Complete / Running / Failed)
- Month end select (Any / 202112 / 202201 / 202203 / 202205)
- Expired? select (Any / Yes / No)

### 4.3 Table
7 columns, matching the screenshot column-for-column:

| # | Header | Cell |
|---|---|---|
| 1 | Run Id | `.mono` |
| 2 | Month End | `.mono` (yyyymm) |
| 3 | Market Data File Name | `.mono`, truncatable, full path in `title` |
| 4 | Run Status | `.chip.tone-ok` + `.dot.ok` |
| 5 | Release Timestamp | `.mono` |
| 6 | Market Data Expired? | disabled `<input type="checkbox">` |
| 7 | File Path | `.mono.muted`, full path in `title` |

Seed data: 18 rows (run-ids 19, 20, 26, 280, 30, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 46, 47, 50) — these exactly match the source screenshot.

---

## 5. RFI File Upload

**Route:** `/rfi`
**Layout:** two cards side by side.

### 5.1 Upload card
- Dropzone (`.dropzone`) — clickable, opens hidden `<input type="file">`. Heading "Drop RFI files here" + sub "or click to browse · accepted: .csv, .parquet, .xlsx · max 100MB".
- `<hr>` divider inside card.
- "Submission window" select (defaults to current open period).
- "Notes for reviewer" textarea.
- Action row: `[Save draft]` (ghost) `[Submit for validation]` (accent).
  - On submit → toast: `"Submission queued for validation."`

### 5.2 Recent submissions card
Table inside card body (header chrome only, body has `padding: 0`):

| File | Submitted | Status |
|---|---|---|
| `RFI_202605_v3.csv` | `2026-05-12 09:14` | Validating (warn) |
| `RFI_202605_v2.csv` | `2026-05-08 11:02` | Ingested (ok) |
| `RFI_202604_final.csv` | `2026-04-22 14:48` | Ingested (ok) |
| `RFI_202604_v1.csv` | `2026-04-19 10:31` | Rejected (severe) |

---

## 6. MD File Download

**Route:** `/md`

### 6.1 Page header
Title + sub + `[Batch download]` ghost button.

### 6.2 Filter bar
4-column grid: Search · Month end · Format (parquet / csv) · Run id.

### 6.3 Table
Columns: File Name (mono), Run Id (mono), Month End (mono), Size (mono, computed/random), Format (`.chip`), Published (mono date), Action (right-aligned `[Download]` ghost button → toast).

---

## 7. Scenario Management

**Route:** `/scenarios`
**Source screenshots:** IMG_6076.jpg, IMG_6077.jpg
**Layout:** 320px + 1fr grid (`.sm-layout`).

### 7.1 Left rail — tree (`.sm-left`)
- Top: search input + refresh icon button.
- Body: scrollable tree of folders and files.

**Seed tree:**
```
All Scenarios/
├── A_OfficialScenarios/
│   └── ScenarioProbability/
│       ├── P_ScenarioProbability
│       ├── UnderStress_ScenarioProbability
│       └── IFRS9_ScenarioProbability   ← preselected (matches IMG_6076)
├── LOM_FRB_Baseline_ORIG/              ← highlighted folder (matches IMG_6077)
│   ├── LOM_FRB_Baseline_ORIG
│   ├── LOM_FRB_Baseline_v2
│   └── LOM_FRB_Baseline_v3
└── LOM_FRB_SA_ORIG/
    ├── LOM_FRB_SA_ORIG
    └── LOM_FRB_SA_v2
```

**Interaction:**
- Clicking a folder toggles `expanded` and re-renders.
- Clicking a file selects it (clears `selected` on all others, sets `selected = true` on this one, re-renders detail).

**Visuals:**
- Folder icon: warn-toned 📁; file icon: accent-toned 📄.
- Expanded folder shows `▾`, collapsed `▸`.
- Selected file: violet tint `--accent-2`, 3px red left-rail (`var(--severe)`).

### 7.2 Right pane — detail (`.sm-right`)

**Empty state** (`selectedFile === null`):
- Centred grey message: `"Select a file from the tree to view details."`

**Selected state** (per IMG_6076):
- Header strip: "Scenario Details — `{name}`" + `id {scenarioId}` + spacer + `[Open]` ghost + `[Manage Metadata]` accent.
- Body:
  - **Identification** section title + 1-row table (Scenario Id · Scenario Name · Scenario Code · Last updated).
  - **Narrative** section — a card containing the narrative text, or a muted empty-state line.
  - **Metadata** section — a key/value table (Calibration window, Source, Owner — seeded rows).

Clicking `[Manage Metadata]` opens the drawer (§8).

---

## 8. Manage Metadata drawer

Anchored to the right edge of the viewport, 540px wide (max 96vw). Backdrop is a translucent ink wash with `backdrop-filter: blur(2px)`.

### 8.1 Header
- Title: `"Manage Scenario Details and Metadata"`
- `✕` close button (right-aligned).

### 8.2 Body
- Two-column row: `Scenario Name` (input) + `Scenario Code` (mono input).
- Full-width `Scenario Narratives` textarea.
- "Metadata" section title with `[+ Add Metadata]` ghost button.
- `kv-list` — repeatable rows of `Key` (mono input) + `Value` (mono input) + `✕` remove button. Seeded with two rows (Calibration window / Source).

### 8.3 Footer (`--surface-2` background)
- `[Close]` ghost + `[Save]` success-green.
- Save: writes form values back onto `selectedFile.meta`, closes the drawer, re-renders the detail pane, fires toast `"Scenario metadata saved."`

### 8.4 Validation (recommended, not enforced in prototype)

| Field | Rule |
|---|---|
| Scenario Name | required, ≤ 80 chars |
| Scenario Code | required, ≤ 32 chars, `[A-Z0-9_]+` |
| Scenario Narratives | optional, ≤ 2000 chars |
| Metadata keys | unique within scenario, ≤ 64 chars |
| Metadata values | ≤ 256 chars |

---

### 1.4 Theme

Both light and dark themes ship by default. The component CSS is theme-agnostic — every rule reads through `var(--token)` and a `[data-theme="dark"]` block in the prototype swaps the values. The only two component-level overrides under dark are `.btn-primary` (promoted to accent) and `.toast` (rendered as an elevated card rather than inverted) — both documented in [SKILL_DESIGN_SYSTEM.md §2.1](./SKILL_DESIGN_SYSTEM.md#21-dark-theme--token-only-swap).

Persistence: `localStorage['sh-theme']`. Initial fallback: `window.matchMedia('(prefers-color-scheme: dark)')`.

When implementing in a framework, mount the `applyTheme` call before first paint (e.g. an inline `<script>` in `<head>` for Next.js) to avoid a flash of incorrect theme.

---

## 9. Cross-cutting primitives

| Primitive | Where it's used | Spec ref |
|---|---|---|
| `.btn` (5 variants) | Everywhere | SKILL §6 |
| `.card / .card-h / .card-b` | All page bodies | SKILL §5 |
| `.input / .select / .textarea` | All forms | SKILL §7 |
| `.table` | Releases, MD Download, About SLAs, Scenario detail metadata, RFI history | SKILL §8 |
| `.tree-row` | Scenario tree | SKILL §9 |
| `.chip` + `.dot` | Run-status, ingestion-status, format tags | SKILL §10 |
| `.drawer` | Manage Metadata | SKILL §11 |
| `.dropzone` | RFI Upload | SKILL §12 |
| `.toast` | All save / submit / refresh confirmations | SKILL §13 |
| `.kpi-card` (in `.kpis`) | Home KPI strip | — |
| `.feature` | Home feature cards | — |

---

## 10. Suggested data model

```ts
type RunStatus = 'Complete' | 'Running' | 'Failed';

interface Release {
  id: number;                 // run id, sparse
  monthEnd: string;           // yyyymm
  file: string;               // file name (mono)
  status: RunStatus;
  ts: string;                 // ISO local timestamp
  expired: boolean;
  path: string;               // absolute storage path
}

type RFIStatus = 'Draft' | 'Validating' | 'Ingested' | 'Rejected';

interface RFISubmission {
  id: string;
  file: string;
  submittedAt: string;        // ISO
  submittedBy: string;        // user id
  window: string;             // yyyy-mm
  notes?: string;
  status: RFIStatus;
}

type TreeNodeKind = 'folder' | 'file';

interface TreeNode {
  id: string;
  label: string;
  kind: TreeNodeKind;
  expanded?: boolean;
  selected?: boolean;
  highlight?: boolean;        // visual emphasis for current-folder breadcrumb
  children?: TreeNode[];
  meta?: ScenarioMeta;        // only on file nodes
}

interface ScenarioMeta {
  scenarioId: string;
  name: string;
  code: string;               // SCREAMING_SNAKE
  narrative?: string;
  metadata: Array<{ key: string; value: string }>;
  updatedAt: string;
  updatedBy: string;
}
```

---

## 11. Suggested API contracts

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/releases` | List releases (with `status`, `monthEnd`, `expired`, `search`, `page`, `pageSize` query params). |
| `GET` | `/releases/{id}` | One release. |
| `POST` | `/releases` | Create a new release (admin). |
| `GET` | `/md/files` | Browse market-data files (filters: `monthEnd`, `runId`, `format`, `search`). |
| `GET` | `/md/files/{id}/download` | Issue a signed download URL. |
| `GET` | `/rfi/submissions` | List recent submissions. |
| `POST` | `/rfi/submissions` | Submit a new RFI file (multipart). Body: `window`, `notes`, file part. |
| `GET` | `/scenarios/tree` | Return the folder/file tree (lazy children supported by `?path=…`). |
| `GET` | `/scenarios/{id}` | Scenario detail + metadata. |
| `PATCH` | `/scenarios/{id}` | Update scenario name / code / narrative / metadata array. |
| `POST` | `/scenarios/{id}/metadata` | Append a single metadata entry (alternative to PATCH). |

All endpoints expect `Authorization: Bearer …` and respond with JSON.

---

## Appendix A — Mapping to source screenshots

| Spec section | Screenshot |
|---|---|
| §2 Home | IMG_6074.jpg |
| §4 Releases | IMG_6075.jpg |
| §7 Scenario Management (selected) + §8 drawer | IMG_6076.jpg |
| §7 Scenario Management (empty) + highlighted folder | IMG_6077.jpg |
| §3 About Us, §5 RFI Upload, §6 MD Download | extrapolated from nav-tab labels (no screenshot available) |
