# Species datacube explorer

A single-file demonstration of a rotatable 3D datacube for exploring species trend data, designed around the broad groups and trend categories used in the [State of Nature 2023 report](https://stateofnature.org.uk/).

Open `index.html` in a browser (or serve the folder, e.g. `python3 -m http.server`). There is no build step.

## What it shows

The cube is 8 × 5 × 5 cells:

| Axis | Values |
|---|---|
| What | birds, mammals, butterflies, moths, vascular plants, freshwater invertebrates, fungi and lichens, amphibians and reptiles |
| Where | UK, England, Scotland, Wales, Northern Ireland |
| When | 1970s, 1980s, 1990s, 2000s, 2010s |

Each cell is coloured by one of the report's five ordered trend categories (strong decrease to strong increase), plus a separate "insufficient data" state.

Design choices, following the guidance in `docs/design-notes.md`:

- Abundance and distribution are separate modes and are never combined into one score.
- Missing data is drawn as a grey wireframe, never as "little change".
- Confidence is shown as opacity; cube size is constant.
- Colour scale is diverging and colour-blind-aware, not red/green.
- A 2D slice table sits beside the cube as the analytical view, because occlusion is the main weakness of 3D cubes.
- Dropdowns isolate a decade, group or region.

## Data: read this first

**The values are synthetic placeholders.** They are shaped loosely like the narrative of the report (for example moth and butterfly declines, freshwater invertebrate recovery, later coverage in Northern Ireland) but they are not the report's published figures. Do not cite them. To make the demo faithful, replace the arrays produced in `makeData()` with real indicator output.

## How zarrita.js is used

The cube is encoded as a Zarr v3 array (`measure × group × region × decade`, uint8) in an in-memory store, then read back with [zarrita.js](https://github.com/manzt/zarrita.js) before rendering. This exercises the real read path without a server. If the zarrita import fails (for example offline), the page falls back to the raw arrays and the badge in the heading says so.

The next step towards real data is to point zarrita at a chunked Zarr store served over HTTP (for example `zarr.FetchStore`) instead of the in-memory map.

## Dependencies

Loaded from CDNs at runtime: Three.js r128 (cdnjs) and zarrita 0.5.1 (jsDelivr).

## Possible next steps

- Species occurrence cube (x/y 10 km grid cells, time on z) with explicit states for recorded, modelled, surveyed-not-detected and unsurveyed.
- Extinction-risk (Red List) mode.
- Evidence cube showing recording coverage and structured versus opportunistic data.
- Cutaway corner or exploded view to reduce occlusion.
- Test whether non-specialists can answer in 20 to 30 seconds: which groups or regions are declining, when the main changes occurred, and where evidence is insufficient.

## Licence

MIT. See `LICENSE`.
