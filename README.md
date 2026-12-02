# Travel Guides

Pocket travel guides for friends, compiled by Michael & Micaela. Each guide is a single self-contained HTML file with no build step.

## Guides

| City | Path | Places |
|---|---|---|
| Oaxaca, México | [`oaxaca/index.html`](oaxaca/index.html) | 28 (Eat & Drink, Clay & Craft, Print Studios, Museums & Art, Markets) |
| In Inns: New England & eastern New York | [`in-inns/index.html`](in-inns/index.html) | 1,113 historic inns (80 with written stories) |

## Structure

```
index.html          Landing page listing all guides
oaxaca/index.html   Oaxaca guide
in-inns/            In Inns: find a historic inn halfway between two addresses
  index.html        the page (map, halfway planner, register)
  data/inns.json    the inn register
  data/towns.json   town names used to label the meeting point
  fonts/            Kihim, Sentient, Epilogue, Melodrama (Fontshare)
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

## In Inns

`in-inns/` finds a historic inn halfway between two addresses, by drive time.

- Address search uses [Photon](https://photon.komoot.io) and routes and drive times use [OSRM](https://project-osrm.org), both free and built on OpenStreetMap. No key is needed. The public OSRM server is for light use; times do not include live traffic.
- To switch to Google Maps Platform, add before the main script in `in-inns/index.html`:
  `<script>window.ININNS_CONFIG={ROUTER:'google',GOOGLE_KEY:'YOUR_KEY'}</script>`
  The key needs the Places API (New) and Routes API enabled, restricted to this site's address. The Google path is written but untested until a key is added.
- Each inn in `data/inns.json` has `src`: `curated` (written story) or `listed` (from the iloveinns.com historic inns index, located at its town centre). Inns are 100 years or older (built 1926 or earlier).
