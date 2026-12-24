# Moisture Correction Calculator — house rules for Claude

Repo `Correction` · live at https://mingfahfong-dev.github.io/Correction/ · Claude Project: BHP - FI Laboratory
Owner: Ming, Port Hedland Mining Laboratory (PMLB), BHP iron ore QC, Finucane Island.

## What this repo is
- One work tool, one file: `index.html` (self-contained HTML/CSS/JS). Never add versioned filenames here.
- The version lives in four places: `<meta name="tool-version" content="vN">` (read by the Tool Versions page), the visible header, the footer, and `CHANGELOG.md` ("Current version" line plus a new line under Versions: `- vN — YYYY-MM-DD — change`). Keep all four in step. Leave the `<title>` as the plain tool name.

## Before you edit
1. Read the current version from `<meta name="tool-version">`. Bump it by 1 for any change.
2. Ask Ming clarifying questions if the request is ambiguous or touches more than one feature.
3. For a big change (layout, data model, removing anything), show a preview or options first and wait for his go-ahead.
4. Make focused edits; don't rewrite the file. Never silently drop an existing feature.

## Design rules
- Apple Human Interface style: clean hierarchy, generous spacing, system font stack, rounded cards, restrained colour, one clear primary action.
- Light/dark toggle, **dark by default**, choice saved in `localStorage` (wrapped in try/catch).
- Ultrawide layout by default (max-width about 2400px, multi-column); must still work on a phone.
- Orange icon set (#F7931E family, white glyph, rounded square) whose glyph reflects what the tool does: SVG favicon + 180×180 `apple-touch-icon`. Keep existing icon PNGs in the repo.
- Embedded "About" panel and top-of-file comment with Purpose, Context (source file/formats/formulas) and Changelog (newest first: `vN — YYYY-MM-DD — change`).

## Data and safety
- Data stays in the browser (client-side only). No uploads to outside servers, no tracking.
- Use CDN libraries only when essential.
- Lab terms: CCLAS (LIMS), Herzog/Prepmaster automation, XRF, LOI, LECO TGA, moisture, sizing, CoA, H2H, CSIRO, ESLS. Ask if unsure.

## When finished
1. Check it in the preview pane: no console errors, dark and light both readable, ultrawide and phone widths OK.
2. Update the version in all four places.
3. Commit as `Moisture Correction Calculator vN — <one-line change>`.
4. Remind Ming to update the Work Index, the tool's memory note and the Tool Versions page (Menu repo `versions.json`). Those live outside this repo.
