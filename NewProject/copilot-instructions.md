# Scenario Hub UI kit — Copilot utility

This folder is a **drop-in design-system utility** for GitHub Copilot. Copy it into any project's `.github/` or `docs/` directory and Copilot will use the same "quiet enterprise" visual language for anything UI-shaped it generates.

## What's in the kit

| File | What it is | When Copilot should read it |
|---|---|---|
| `ScenarioHub-standalone.html` | Single-file clickable prototype — all 6 screens, runnable in any browser, no build. | When asked to scaffold a new screen, copy patterns from here. |
| `SKILL_DESIGN_SYSTEM.md` | The full token + component recipe (colors, type, cards, buttons, tables, tree, drawer, toast). | Whenever generating CSS / styled JSX. **Always reference token names, never raw hex.** |
| `SPEC_COMPONENTS.md` | Per-screen component spec — layouts, interactions, data model, suggested API. | When asked to implement a backend, add a screen, or change a workflow. |
| `IMG_607{4..7}.jpg` | Source screenshots that drove the prototype. | When clarifying intent — these are ground truth for the look. |

## How to use this utility in a new repo

1. **Copy this folder** into the target repo (e.g. as `docs/ui-kit/` or `.github/ui-kit/`).
2. **Add a project root file** named `.github/copilot-instructions.md` (or extend an existing one) with the snippet below.
3. **Open the standalone HTML in a browser** once — it's the visual reference Copilot quotes back at you.

### Snippet for the repo's `.github/copilot-instructions.md`

```markdown
This project uses the "Scenario Hub / CWLnext quiet-enterprise" design system.

When generating any UI code (HTML, CSS, React/JSX, Vue, etc.):

1. Read `docs/ui-kit/SKILL_DESIGN_SYSTEM.md` first. Use the CSS custom-property
   tokens defined there (`--bg`, `--ink`, `--accent`, `--ok`, `--warn`,
   `--severe`, `--surface-2`, `--line`, etc.) instead of raw hex / rgb values.
2. For any new screen, look in `docs/ui-kit/SPEC_COMPONENTS.md` first — if the
   pattern (tree, drawer, KPI strip, table-with-filters) already exists, copy
   it verbatim from `ScenarioHub-standalone.html` and adapt the data, not the
   structure.
3. Numbers, ids, codes, dates, and file paths are always rendered in
   `font-family: var(--mono)`. Prose is `var(--font)` (Inter).
4. Status reads two ways at once: a coloured dot + a chip. Use
   `.chip.tone-ok|warn|severe|accent` paired with `.dot.ok|warn|severe`.
5. Cards have a 1px `--line` border and **no shadow** by default. Floating
   elements (drawer, toast, hovered feature card) are the only things with
   shadow.
6. Primary actions inside a card or drawer use `.btn-accent`. The hardest-
   committal action on a page (publish, submit, decide) uses `.btn-primary`.
   Save in a confirmation drawer uses `.btn-success`.

If the user asks for a layout that doesn't fit this system, prefer extending
the system (add a token, document it) over breaking from it.
```

## How to extend the kit

When you add a new pattern to the prototype:

1. **Implement it once** in `ScenarioHub-standalone.html` so it's runnable and visible.
2. **Document it** in `SKILL_DESIGN_SYSTEM.md` under the appropriate section (or add a new one).
3. **Reference it** in `SPEC_COMPONENTS.md` for the screen that uses it.

Three steps, in that order. Don't document patterns that don't run.

## How to port the look to another framework

The kit is intentionally framework-agnostic — it ships as plain HTML + CSS + a tiny vanilla-JS state layer. To port:

| Target | What you copy |
|---|---|
| React / Next.js | The `:root` CSS block → `globals.css`. The component patterns (`.card`, `.btn-*`, `.table`, `.drawer`, `.tree-row`) → either a `styled-components` theme or Tailwind preset that maps utilities to these tokens. |
| Vue / Nuxt | Same CSS, mounted as a global stylesheet; components become SFCs with `<style scoped>` consuming `var(--accent)` etc. |
| Plain HTML page | Copy `ScenarioHub-standalone.html` as a starting point and delete what you don't need. |
| Tailwind project | Generate a preset that maps `bg-surface`, `text-ink`, `border-line`, `bg-accent`, etc. to the CSS variables. Keep token names — don't bake hex values into the tailwind config. |

## Mental model

The kit is a **skill**, not a library. There's nothing to `npm install`. The point is that the design tokens, type system, and component recipes are written down clearly enough that Copilot (or a human) can re-implement them on demand in whatever stack the target repo uses — and the result will still look like Scenario Hub.

That's what makes it portable across projects: the contract is the documentation, not a built artifact.
