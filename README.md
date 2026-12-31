# wattwhere

A static, scrolly + dashboard explainer of the GB electricity grid and market.

**Live site:** https://muhammad-hazimi-yusri.github.io/wattwhere/

Status: v0 — scrolly explainer (`/`) + live dashboard (`/explore`).

## Stack

- [Astro 5](https://astro.build) (static output) with React + Tailwind.
- [MapLibre GL JS](https://maplibre.org) with [OpenStreetMap](https://www.openstreetmap.org)
  standard raster tiles, darkened in the browser (no API key).
- [deck.gl](https://deck.gl) for animated power-flow trip layers.
- [Observable Plot](https://observablehq.com/plot) for the carbon-intensity
  and fuel-mix time series, [Scrollama](https://github.com/russellgoldenberg/scrollama)
  for the scroll triggers, and a Tailwind card strip for the bill breakdown.
- TypeScript strict everywhere.

## Local development

```bash
npm install
npm run dev              # http://localhost:4321/wattwhere/
npm run build            # outputs to dist/
npm run preview          # serves the production build locally
```

The basemap loads directly from OpenStreetMap's tile servers — no setup, but their
[tile usage policy](https://operations.osmfoundation.org/policies/tiles/) applies:
normal viewing only, visible credit, no bulk downloads. The overlay data files
under `public/data/gb-*.geojson` are committed populated, so a fresh clone shows
the region fills and power infrastructure overlays without running anything.
`.github/workflows/refresh-data.yml` re-runs the pipeline monthly (and on
`workflow_dispatch`) and commits any changes. To regenerate them on demand:

```bash
npm run data:bootstrap   # fetches gb-power.geojson (OSM Overpass) and
                         # gb-regions.geojson (NESO DNO boundaries)
```

## Deployment

Pushes to `main` trigger `.github/workflows/deploy.yml`, which builds with
`BASE_PATH=/wattwhere` and publishes `dist/` to GitHub Pages.

## Project rules

See [`AGENTS.md`](./AGENTS.md) — read it before each session.

## Licence

MIT — see [`LICENSE`](./LICENSE).

## Attribution

- Map data and basemap tiles © [OpenStreetMap](https://www.openstreetmap.org/copyright)
  contributors (ODbL).
- BMRS data © Elexon Limited.
- Carbon Intensity © National Grid ESO (CC-BY 4.0).
