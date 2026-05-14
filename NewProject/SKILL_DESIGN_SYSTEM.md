# SKILL — "Quiet enterprise" design system (Scenario Hub edition)

This is the design language used by Scenario Hub and inherited from CWLnext. It's not a generic enterprise palette — it's a deliberate combination of **paper-warm canvas + ink-navy chrome + functional traffic-light tones**, with monospaced numerics for a finance-control feel. Drop the tokens into any project's global stylesheet and follow the composition rules; what you build will look like it belongs in the same family.

The Scenario Hub prototype lives at `ScenarioHub-standalone.html`. It is a **single-file, vanilla HTML/CSS/JS** clickable demo — no build step, no framework — so it can be dropped into any repo as a reference shell.

---

## 0. Aesthetic in one paragraph

A bank-grade workbench, not a marketing site. The canvas is a warm parchment (`#f5f1ea`), surfaces are pure white, ink is deep navy (`#1f2230`). Accent is a calm violet (`oklch(0.52 0.13 270)`), used sparingly — primarily for focus rings, active tab underlines, and primary calls-to-action inside modals. Status uses four traffic-light tones (green / amber / orange / red) tuned in OKLCH so they read as a coherent family. **Numbers are monospaced**; text is Inter. Border-radii are small (6 / 8 / 12); shadows are barely-there. No gradients except the brand mark.

---

## 1. Type system

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet"
  href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap">
```

```css
:root {
  --font: "Inter", system-ui, -apple-system, sans-serif;
  --mono: "JetBrains Mono", ui-monospace, Menlo, monospace;
}
body {
  font-family: var(--font);
  font-size: 13px;
  line-height: 1.5;
  letter-spacing: -0.005em;
  -webkit-font-smoothing: antialiased;
}
.mono { font-family: var(--mono); font-feature-settings: "tnum"; }
```

**Rule of thumb:** anything that's a number / code / id / date / file path → `.mono`. Anything that's a category eyebrow or form-label → uppercase 11px with 0.06em tracking. Everything else is plain Inter at 12.5–13px.

### Type scale

| Role | Size | Weight | Notes |
|---|---|---|---|
| Page H1 | 22px | 600 | letter-spacing -0.02em |
| Welcome H1 (Home) | 26px | 600 | centred |
| Card / panel header | 13–14px | 600 | — |
| Body / form input | 13px | 400 | — |
| Table cell | 12.5px | 400 | — |
| Table header | 11px | 600 | uppercase, 0.06em tracking |
| KPI number | 22–24px | 600 | mono, -0.02em |
| Eyebrow / section title | 11px | 600 | uppercase, 0.08em tracking, `--ink-3` |
| Form label | 11px | 600 | uppercase, 0.06em tracking, `--ink-2` |
| Chip / pill | 11px | 500 | — |
| Mono micro | 10.5–11px | 400/500 | ids, codes, paths |

---

## 2. Color tokens (paste verbatim)

```css
:root {
  /* Surfaces */
  --bg:        #f5f1ea;   /* page canvas — warm paper */
  --bg-2:      #ebe5d9;   /* hover / inset */
  --surface:   #ffffff;   /* cards, modals, drawer */
  --surface-2: #faf7f1;   /* table headers, drawer footer, inset wells */
  --line:      #e2dccf;   /* primary divider */
  --line-2:    #cec6b3;   /* button border, stronger divider */

  /* Ink */
  --ink:       #1f2230;
  --ink-2:     #4d5266;
  --ink-3:     #7e8294;

  /* Navigation rail — signature dark blue chrome */
  --nav-bg:    #161826;
  --nav-bg-2:  #1f2233;   /* hover / active row */
  --nav-line:  #2a2e44;
  --nav-ink:   #c9cce0;
  --nav-ink-2: #7c8099;

  /* Accent — calm violet */
  --accent:    oklch(0.52 0.13 270);
  --accent-2:  oklch(0.95 0.03 270);
  --accent-ink:oklch(0.42 0.13 270);

  /* Functional (traffic light) */
  --ok:        oklch(0.62 0.14 145);
  --ok-bg:     oklch(0.95 0.05 145);
  --warn:      oklch(0.74 0.15 85);
  --warn-bg:   oklch(0.95 0.07 85);
  --warn-ink:  oklch(0.46 0.13 70);
  --high:      oklch(0.66 0.16 50);
  --high-bg:   oklch(0.95 0.06 50);
  --high-ink:  oklch(0.48 0.14 50);
  --severe:    oklch(0.58 0.17 25);
  --severe-bg: oklch(0.95 0.05 25);
}
```

### 2.1 Dark theme — token-only swap

The system is dual-mode out of the box. Switch by setting `data-theme="dark"` on `<html>`; every component CSS rule reads through `var(--token)` so nothing needs rewriting — only the values change.

```css
[data-theme="dark"] {
  --bg:        #0f1119;
  --bg-2:      #161826;
  --surface:   #1a1d2c;
  --surface-2: #21243a;
  --line:      #2a2e44;
  --line-2:    #353a55;

  --ink:       #e7e9f3;
  --ink-2:     #a7abc4;
  --ink-3:     #6f7493;

  --nav-bg:    #0a0c14;
  --nav-bg-2:  #11131e;
  --nav-line:  #1f2233;

  --accent:    oklch(0.68 0.14 270);    /* lift L for dark */
  --accent-2:  oklch(0.32 0.08 270);
  --accent-ink:oklch(0.78 0.13 270);

  --ok-bg:     oklch(0.32 0.08 145);
  --warn-bg:   oklch(0.32 0.10 85);
  --warn-ink:  oklch(0.78 0.14 85);
  --high-bg:   oklch(0.32 0.10 50);
  --high-ink:  oklch(0.78 0.14 50);
  --severe-bg: oklch(0.32 0.10 25);

  color-scheme: dark;
}
```

**Two surgical overrides** beyond the token swap — places where the light-mode rule inverts in a way that looks wrong:

```css
/* btn-primary uses ink-on-surface in light mode (dark button on white
   page). The same rule under dark would paint a near-white button on
   a near-black page — too loud. Promote accent instead. */
[data-theme="dark"] .btn-primary { background: var(--accent); color: white; }

/* The toast is meant to read as a system notice (inverse contrast).
   In dark mode the literal inversion gives a bright white pill,
   which is jarring — instead, render it as a slightly-elevated card. */
[data-theme="dark"] .toast {
  background: var(--surface); color: var(--ink);
  border: 1px solid var(--line);
}
```

That's the whole dark-mode kit. **Don't write new dark-specific overrides** unless a component visibly breaks — every rule using tokens (which is all of them, by convention) re-themes for free.

### 2.2 Theme toggle pattern

Render two SVG icons inside a single `.icon-btn`, hide one by theme, swap on click:

```css
.theme-sun  { display: none; }
.theme-moon { display: block; }
[data-theme="dark"] .theme-sun  { display: block; }
[data-theme="dark"] .theme-moon { display: none; }
```

```js
function applyTheme(name) { document.documentElement.dataset.theme = name; }
function toggleTheme() {
  const next = document.documentElement.dataset.theme === 'dark' ? 'light' : 'dark';
  applyTheme(next);
  try { localStorage.setItem('sh-theme', next); } catch (e) {}
}
(function init() {
  const saved = (() => { try { return localStorage.getItem('sh-theme'); } catch { return null; } })();
  applyTheme(saved || (matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light'));
})();
```

The toggle lives in the **topbar**, between search and the notification bell. Storage key is `sh-theme` (rename per app). On first load, fall back to `prefers-color-scheme` so users land in their OS default.

### 2.3 Why OKLCH for tones

Lightness is perceptually uniform, so green/amber/orange/red at `L = 0.6 – 0.74` look like a coherent family, and their `*-bg` siblings at `L = 0.95` (light) or `L = 0.32` (dark) form consistent tint sets across both modes without manual per-color tweaking.

### Where each token goes

- Page background → `--bg`.
- Cards / modals / drawer → `--surface`.
- Table headers, drawer footer, inset wells → `--surface-2`.
- Hover backgrounds on rows / buttons → `--bg-2`.
- Dividers → `--line`. Stronger borders (button outlines, separator strips) → `--line-2`.
- Primary text → `--ink`. Labels → `--ink-2`. Eyebrows / placeholders → `--ink-3`.

---

## 3. Radii, spacing, shadows

```css
:root {
  --r-sm: 6px;   /* buttons, inputs, chips */
  --r-md: 8px;   /* cards, drawer */
  --r-lg: 12px;  /* large containers (rare) */

  --shadow-sm: 0 1px 0 rgba(0,0,0,0.04), 0 1px 2px rgba(0,0,0,0.04);
  --shadow-md: 0 1px 2px rgba(0,0,0,0.06), 0 8px 24px rgba(20,24,40,0.08);
}
```

**Spacing rhythm:** 4 / 6 / 8 / 10 / 12 / 14 / 16 / 18 / 22 / 24. Use `gap:` on flex/grid; never margin-stack siblings.

**Shadows:** cards have **no** shadow by default — only a 1px border. Feature-card hover gets `--shadow-sm`. Drawer gets `-8px 0 32px rgba(20,24,40,0.10)`. Modals get `--shadow-md`.

---

## 4. Layout shell — left sidebar + main column

Scenario Hub uses the **signature 240px dark sidebar** from CWLnext. The rail is sticky, near-black with a faint blue cast (`--nav-bg: #161826`), and frames the warm-paper canvas like a window frame — keep it on the dark scale even when the rest of the app is in light mode.

```
┌──────────┬────────────────────────────────────────┐
│ brand    │ topbar (crumbs + search + bell)        │ ← sticky
│ ─────────┤                                        │
│ section  │                                        │
│ ▸ items  │   page (24px padding)                  │
│          │     page-h: title + sub + actions      │
│ section  │     …card grid, tables, KPI strips…    │
│ ▸ items  │                                        │
│ ─────────┤                                        │
│ user     │                                        │
└──────────┴────────────────────────────────────────┘
```

```css
.app {
  display: grid;
  grid-template-columns: 240px 1fr;
  min-height: 100vh;
  min-width: 1200px;
}
html, body { overflow-x: auto; }     /* below 1200px scroll horizontally */

.nav {
  position: sticky; top: 0;
  height: 100vh;
  background: var(--nav-bg);
  color: var(--nav-ink);
  border-right: 1px solid var(--nav-line);
  padding: 16px 0;
  display: flex; flex-direction: column;
}

.main { min-width: 0; display: flex; flex-direction: column; }
.topbar {
  position: sticky; top: 0; z-index: 10;
  display: flex; align-items: center; gap: 16px;
  padding: 10px 24px;
  background: var(--surface); border-bottom: 1px solid var(--line);
}
.page { padding: 24px; flex: 1; }
```

### 4.1 Sidebar — brand, sections, items, foot

```css
.nav-brand {
  display: flex; align-items: center; gap: 10px;
  padding: 4px 18px 18px;
  border-bottom: 1px solid var(--nav-line);
}
.nav-brand .mark {
  width: 28px; height: 28px; border-radius: 7px;
  background: linear-gradient(135deg, oklch(0.62 0.18 270) 0%, oklch(0.52 0.18 295) 100%);
  display: grid; place-items: center; color: white;
  font-weight: 700; font-size: 13px; letter-spacing: -0.02em;
}
.nav-brand .name { font-weight: 600; font-size: 14px; color: white; letter-spacing: -0.01em; }
.nav-brand .sub  { font-size: 11px; color: var(--nav-ink-2); margin-top: 1px; }

.nav-section-h {
  font-size: 10.5px; text-transform: uppercase; letter-spacing: 0.08em;
  color: var(--nav-ink-2); padding: 4px 18px 6px; font-weight: 600;
}

.nav-item {
  display: flex; align-items: center; gap: 10px;
  padding: 8px 18px;
  color: var(--nav-ink); background: transparent; border: none;
  width: 100%; text-align: left; cursor: pointer;
  border-left: 2px solid transparent;
  transition: background 100ms, color 100ms, border-color 100ms;
  font-size: 13px;
}
.nav-item:hover  { background: var(--nav-bg-2); color: white; }
.nav-item.is-on  { background: var(--nav-bg-2); color: white;
                   border-left-color: oklch(0.7 0.18 270); }     /* the violet active rail */
.nav-item .ico   { width: 16px; height: 16px; flex-shrink: 0; opacity: 0.85; }
.nav-item .badge {
  margin-left: auto;
  font-family: var(--mono); font-size: 10px;
  background: oklch(0.4 0.13 270); color: white;
  padding: 1px 6px; border-radius: 999px; font-weight: 500;
}
.nav-item .badge.hot { background: oklch(0.5 0.17 25); }

.nav-foot {
  margin-top: auto;
  padding: 12px 18px;
  border-top: 1px solid var(--nav-line);
  display: flex; align-items: center; gap: 10px;
}
.nav-foot .ava { width: 30px; height: 30px; border-radius: 50%;
                 background: var(--accent); color: white;
                 display: grid; place-items: center;
                 font-weight: 600; font-size: 12px; }
.nav-foot .name { color: white; font-size: 12.5px; font-weight: 500; }
.nav-foot .role { color: var(--nav-ink-2); font-size: 11px; }
```

**Don't tint the sidebar in light mode.** Always keep it on the dark blue scale; it's the visual anchor of the whole app and the only thing tying the layout to "this is a workbench, not a marketing site."

**Section grouping.** Use 2–4 nav sections, each with a short uppercase header. In Scenario Hub:

| Section | Items |
|---|---|
| Workspace | Home, About Us |
| Data Operations | Releases, RFI File Upload (badge), MD File Download |
| Library | Scenario Management (count badge) |

Badges are violet by default (`oklch(0.4 0.13 270)`); use `.badge.hot` (severe red) when the number represents an action that's overdue or pending review.

### 4.2 Topbar — slim chrome

The topbar is intentionally light — breadcrumbs on the left, spacer, 320px inset search field on `--surface-2`, then small icon buttons. Sticks to the top of the main column. Use it to show *where you are* (crumbs) and *what's pending* (notification bell), never to repeat navigation.

---

## 5. Cards

Every meaningful container is a card.

```css
.card {
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: var(--r-md);
  overflow: hidden;
}
.card-h { padding: 12px 16px; border-bottom: 1px solid var(--line);
          display: flex; align-items: center; gap: 10px;
          font-size: 13px; font-weight: 600; }
.card-h .h-sub { font-weight: 400; color: var(--ink-2); font-size: 12px; margin-left: auto; }
.card-b { padding: 16px; }
```

**Variants:**
- *Feature card* (Home page) — taller (26px padding), centred content, icon tile in `--accent-2`. Hover lifts it 1px with `--shadow-sm`.
- *Inset well* — `background: var(--surface-2)`; metadata strips inside cards.
- *Dashed-border zone* — `border: 1.5px dashed var(--line-2)`; the RFI upload dropzone is the canonical example.

---

## 6. Buttons

```css
.btn { padding: 7px 14px; border-radius: var(--r-sm);
       border: 1px solid transparent; font-size: 12.5px; font-weight: 500;
       transition: filter 120ms, background 120ms; white-space: nowrap; cursor: pointer; }
.btn-primary { background: var(--ink);    color: var(--surface); }
.btn-accent  { background: var(--accent); color: white; }
.btn-ghost   { background: transparent;   color: var(--ink); border-color: var(--line-2); }
.btn-success { background: var(--ok);     color: white; }
.btn-danger  { background: var(--severe); color: white; }
```

**When to use which:**
- `btn-primary` — the most committal action on a page (Publish release, Submit for validation).
- `btn-accent` — primary action *inside* a card or drawer (Manage Metadata, New release).
- `btn-success` — drawer-save / confirmation green (the metadata drawer's Save button).
- `btn-ghost` — secondary / cancel / view.
- `btn-danger` — destructive only.

---

## 7. Inputs & forms

```css
.input, .select, .textarea {
  width: 100%; padding: 8px 10px;
  border: 1px solid var(--line); border-radius: var(--r-sm);
  background: var(--surface); color: var(--ink);
  outline: none; font: inherit; font-size: 13px;
  transition: border-color 120ms, box-shadow 120ms;
}
.input:focus, .select:focus, .textarea:focus {
  border-color: var(--accent);
  box-shadow: 0 0 0 3px oklch(0.65 0.15 270 / 0.2);   /* signature focus ring */
}
label.f {
  display: flex; flex-direction: column; gap: 4px;
  font-size: 11px; text-transform: uppercase; letter-spacing: 0.06em;
  color: var(--ink-2); font-weight: 600;
}
```

The `0 0 0 3px accent/0.2` focus ring is non-negotiable — it's the only glow in the system, so it's instantly readable as "focused".

---

## 8. Tables

```css
.table { width: 100%; border-collapse: collapse; font-size: 12.5px; }
.table th, .table td { padding: 9px 12px; text-align: left;
                       border-bottom: 1px solid var(--line); vertical-align: middle; }
.table th { font-size: 11px; text-transform: uppercase; letter-spacing: 0.06em;
            color: var(--ink-2); font-weight: 600; background: var(--surface-2); }
.table tr:hover td { background: var(--bg-2); }
.table tr.is-active td { background: var(--accent-2); }
```

**Conventions:**
- Numbers / ids / codes / dates / file paths → `.mono`.
- Status → `.chip` with `tone-ok|warn|severe|accent` (see §10).
- Right-align numeric action columns (`text-align: right` on `.right`).

---

## 9. Tree (Scenario Management left rail)

```css
.tree-row { display: flex; align-items: center; gap: 6px;
            padding: 6px 8px; border-radius: var(--r-sm);
            cursor: pointer; color: var(--ink);
            font-size: 12.5px; user-select: none;
            border-left: 3px solid transparent; }
.tree-row:hover { background: var(--bg-2); }
.tree-row.is-on { background: var(--accent-2);
                  border-left-color: var(--severe);    /* red bar = current/highlighted file */
                  color: var(--accent-ink); }
.tree-children { padding-left: 16px; }
```

**Pattern:** folder rows have a chevron + folder glyph (warn-toned) and toggle expanded state on click; file rows have a doc glyph (accent-toned) and select on click. The selected file gets the violet tint + red left-rail — that's the "you are here" mark from the screenshot.

---

## 10. Chips & status

```css
.chip { display: inline-flex; align-items: center; gap: 5px;
        padding: 2px 8px; border-radius: 4px;
        font-size: 11px; font-weight: 500;
        background: var(--bg-2); color: var(--ink-2); }
.chip.tone-ok     { background: var(--ok-bg);     color: var(--ok); }
.chip.tone-warn   { background: var(--warn-bg);   color: var(--warn-ink); }
.chip.tone-severe { background: var(--severe-bg); color: var(--severe); }
.chip.tone-accent { background: var(--accent-2);  color: var(--accent-ink); }

.dot { width: 7px; height: 7px; border-radius: 50%; display: inline-block; }
.dot.ok    { background: var(--ok); }
.dot.warn  { background: var(--warn); }
.dot.severe{ background: var(--severe); }
```

**Run status mapping** (Releases / RFI):

| Status | Chip tone | Dot |
|---|---|---|
| Complete / Ingested | `tone-ok` | ok |
| Running / Validating | `tone-warn` | warn |
| Failed / Rejected | `tone-severe` | severe |
| Draft / Queued | default (no tone) | — |

---

## 11. Drawer (slide-out from right)

The Scenario Hub drawer replaces a full modal — same surface, but anchored to the right edge so the tree stays visible behind a translucent backdrop. Reuse this whenever you're editing a single entity that the user just picked from a list.

```css
.drawer {
  position: fixed; right: 0; top: 0; bottom: 0;
  width: min(540px, 96vw);
  background: var(--surface);
  border-left: 1px solid var(--line);
  box-shadow: -8px 0 32px rgba(20,24,40,0.10);
  transform: translateX(100%); transition: transform 200ms ease-out;
  display: flex; flex-direction: column;
}
.drawer.is-open { transform: translateX(0); }
.drawer-h { padding: 14px 20px; border-bottom: 1px solid var(--line); }
.drawer-b { padding: 18px 20px; overflow: auto; flex: 1; }
.drawer-f { padding: 12px 20px; border-top: 1px solid var(--line);
            background: var(--surface-2);     /* the inset-well rule applies here too */
            display: flex; gap: 8px; justify-content: flex-end; }
```

The footer is `--surface-2` for the same reason modal footers are — it visually separates the action row from the body without needing a heavier rule.

---

## 12. Dropzone

```css
.dropzone {
  border: 1.5px dashed var(--line-2);
  border-radius: var(--r-md);
  background: var(--surface-2);
  padding: 36px;
  text-align: center;
  color: var(--ink-2);
  cursor: pointer;
}
.dropzone:hover { background: var(--bg-2); border-color: var(--accent); }
```

One canonical empty-state pattern — also reusable for "drag a scenario file to import", "drop a CSV to compare", etc.

---

## 13. Toast

```css
.toast { position: fixed; bottom: 24px; left: 50%; transform: translateX(-50%);
         background: var(--ink); color: var(--surface);
         padding: 10px 16px; border-radius: var(--r-md);
         font-size: 12.5px; box-shadow: var(--shadow-md); }
```

Inverse colours (ink background, surface text) so it's obviously a system-level message. Auto-dismiss after ~2.5s.

---

## 14. Composition rules (the bits that make it look like this and not Bootstrap)

1. **Mono everywhere it's a number.** Run ids, month-end codes, file names, paths, timestamps. Inter for prose. Mixing the two in one cell is fine and is part of the look.
2. **Eyebrows over headings for grouping.** Use the `.section-title` pattern (uppercase 11px, tracked, `--ink-3`) before lists / tables, not big H2s.
3. **Cards over rules.** Don't use `<hr>` to separate page sections — separate them with cards. Use `<hr>` only *inside* a card to break up sub-blocks.
4. **One accent.** Violet `--accent` is the only chromatic brand colour; everything else is a functional tone (ok / warn / high / severe) or grey ink.
5. **Status reads two ways at once.** Always pair the *chip tone* with the *coloured dot* — the dot survives at a glance, the chip carries the word.
6. **Borders, not shadows.** Cards rest on the canvas with a 1px line. Shadow only for things actively floating (drawer, toast, hover-lifted feature card).
7. **Inset wells = `--surface-2`.** Drawer footer, table headers, summary strips inside cards all share this background. It signals "this is metadata about the surrounding card", not "this is a new card".
8. **Use `gap`, never margins.** Direct-edit-safe; lets Copilot rearrange children without breaking spacing.
9. **`-0.02em` letter-spacing on display sizes** (page H1, KPI value). Not on body. Helps the workbench feel without feeling tech-bro.
10. **Selected = violet tint + red left-rail (in trees).** The combination is what makes the tree node read as "this one, right now" rather than just "hovered".

---

## 15. Minimal page skeleton

```html
<div class="app">
  <aside class="nav">
    <div class="nav-brand">
      <div class="mark">SH</div>
      <div>
        <div class="name">Your App</div>
        <div class="sub">Risk platform · DEV</div>
      </div>
    </div>

    <div class="nav-section">
      <div class="nav-section-h">Workspace</div>
      <button class="nav-item is-on"><svg class="ico">…</svg>Home</button>
      <button class="nav-item"><svg class="ico">…</svg>About Us</button>
    </div>

    <div class="nav-section">
      <div class="nav-section-h">Data Operations</div>
      <button class="nav-item"><svg class="ico">…</svg>Releases</button>
      <button class="nav-item"><svg class="ico">…</svg>RFI Upload <span class="badge hot">3</span></button>
    </div>

    <div class="nav-foot">
      <div class="ava">YJ</div>
      <div class="who">
        <div class="name">Yunjin Park</div>
        <div class="role">Platform Lead</div>
      </div>
    </div>
  </aside>

  <main class="main">
    <header class="topbar">
      <nav class="crumbs">
        <span>Workspace</span><span class="sep">/</span><span class="here">Home</span>
      </nav>
      <div class="grow"></div>
      <div class="topbar-search"><input placeholder="Search…" /><kbd>⌘K</kbd></div>
      <button class="icon-btn" title="Notifications">🔔</button>
    </header>

    <section class="page">
      <div class="page-h">
        <div>
          <h1 class="page-h-title">Page Title</h1>
          <div class="page-h-sub">Short context · with <span class="mono">CODES</span></div>
        </div>
        <div class="page-h-grow"></div>
        <div class="page-h-actions">
          <button class="btn btn-ghost">Secondary</button>
          <button class="btn btn-accent">Primary</button>
        </div>
      </div>

      <!-- page body — cards, tables, KPI strips … -->
    </section>
  </main>
</div>
```

That's the whole skill. Drop the tokens, copy the components, follow the composition rules — anything you build will look like it belongs to Scenario Hub.
