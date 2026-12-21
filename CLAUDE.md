# Design System — My Rugby App

See @AGENTS.md for repo facts and the estate pointer.

Canonical design reference: DTCG design tokens (`tokens/*.json`, sole source of truth, built into `dist/`), legacy CSS mirror (`colors_and_type.css`), plus 35 HTML preview cards (`previews/`). Reference, not production code — nothing here ships. Ref branch: `main`.

## Layout
```
tokens/*.json            # SOLE SOURCE OF TRUTH for design values (colour, type, spacing, radius, motion, density, tv)
build.mjs dist/          # Style Dictionary build + generated outputs (see TOKENS.md)
contrast.json            # WCAG contrast pairs checked by `npm run build`
colors_and_type.css      # legacy CSS compatibility mirror (kept in sync with tokens/*.json during migration)
DESIGN_SYSTEM.md         # full reference
README.md                # handoff overview + widget mapping
index.html               # root handoff page linking the docs and previews
previews/                # 35 cards (no _index.html; navigate via root index.html)
IMPLEMENTATION_TASKS.md  # ranked Flutter implementation tasks
CONTRACTS.md             # states this repo consumes no contracts
GIT_SETUP.md             # historical repo-layout notes
```
The previews have no build step. The token build is `npm run build`; `npm run check` must pass before a PR (see `TOKENS.md`). No tests, no CI. View with `open index.html`. GitHub Actions is dead estate-wide; the only machine check touching this repo is `rugby-ci design-drift`.

## Rules
- **Values here, implementation in `my-rugby-app/lib/core/design/tokens/*.dart`.** Change one, change the other in the same logical change. tvOS mirrors the values in `my-rugby-app-tvos/MyRugbyAppTV/Shared/DesignTokens.swift`.
- Previews are references, not code to copy; each maps to a Flutter widget in `README.md`.
- No one-off values: every colour, size, spacing and radius is a named token in `tokens/*.json`; add a token rather than inline a literal.
- Zero emoji; use the line-icon set in `previews/components-icon-set.html`.
- Accessibility is hard: body contrast >= 4.5:1, visible focus, honour reduced-motion (`previews/accessibility-audit.html`), use `[data-theme="hc"]` for high-contrast overrides.

## Changing tokens
1. Edit `tokens/*.json` and bump `version` in `package.json`.
2. Run `npm run build && npm run check` and commit `tokens/` and `dist/` together.
3. Mirror into `colors_and_type.css`, Flutter token files, and tvOS `DesignTokens.swift` during consumer migration.
4. Run `rugby-ci design-drift`.
