# Prototype

A portable "quiet enterprise" design-system kit for an internal "Scenario Hub" tool. The three markdown files below describe the design language, per-screen component spec, and how to drop the kit into another repo as a GitHub Copilot utility.

## `NewProject/`

- [`SKILL_DESIGN_SYSTEM.md`](NewProject/SKILL_DESIGN_SYSTEM.md) — full token + component recipe (light/dark themes, left sidebar, topbar, tables, drawer, toast, …).
- [`SPEC_COMPONENTS.md`](NewProject/SPEC_COMPONENTS.md) — per-screen spec for the Scenario Hub prototype (Home, About Us, Releases, RFI File Upload, MD File Download, Scenario Management), with suggested data model and REST contracts.
- [`copilot-instructions.md`](NewProject/copilot-instructions.md) — how to use this kit as a GitHub Copilot utility in any other repo, including the snippet to paste into `.github/copilot-instructions.md`.

The design system is inherited from an earlier "Credit Watchlist (CWLnext)" prototype; the lineage is documented inline in `SKILL_DESIGN_SYSTEM.md`.

The standalone clickable HTML prototype (`ScenarioHub-standalone.html`) and source screenshots are tracked separately and will be added in a follow-up commit.

## Using the kit in another repo

1. Copy `NewProject/` into the target repo (e.g. as `docs/ui-kit/`).
2. Add the snippet from [`NewProject/copilot-instructions.md`](NewProject/copilot-instructions.md) to that repo's `.github/copilot-instructions.md`.
3. Open `ScenarioHub-standalone.html` in a browser once — it's the visual reference Copilot quotes back at you.

## Stack

Pure HTML + CSS + vanilla JS. No build step, no `npm install`. The design tokens are CSS custom properties on `:root` / `[data-theme="dark"]`; framework ports (React, Vue, Tailwind) are documented in `copilot-instructions.md`.
