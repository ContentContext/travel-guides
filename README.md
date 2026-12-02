# Travel Guides

Pocket travel guides for friends, compiled by Michael & Micaela. Each guide is a single self-contained HTML file with no build step.

## Guides

| City | Path | Places |
|---|---|---|
| Oaxaca, México | [`oaxaca/index.html`](oaxaca/index.html) | 28 (Eat & Drink, Clay & Craft, Print Studios, Museums & Art, Markets) |

## Structure

```
index.html          Landing page listing all guides
oaxaca/index.html   Oaxaca guide
.nojekyll           Serve files as-is on GitHub Pages
```

## Editing a guide

All place data lives in the `SECTIONS` array near the bottom of each guide's `<script>`. Each place has:

- `name`, `where`, `desc`: what shows on the card
- `hours`: opening hours as text; set `check: true` to show a "Confirm before visiting" note
- `tip`, `trip`, `link`: optional
- `map`: a Google Maps URL
- `art`: `[motif, background, accent, pattern]`, which drives the card's illustration (motifs are defined in `M`)

Hours were last checked in November 2026. Fonts are Young Serif (titles) and Libre Baskerville (text), loaded from Google Fonts, with Georgia as the fallback offline.

## Publishing

To publish, enable GitHub Pages under Settings → Pages, deploying from the `main` branch root. The guide will then be at `https://contentcontext.github.io/travel-guides/oaxaca/`.
