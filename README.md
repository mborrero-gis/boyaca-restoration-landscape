# Diagnosing a Degraded Andean Landscape: Villa de Leyva, Boyacá, Colombia

**Live page:** https://mborrero-gis.github.io/boyaca-restoration-landscape/

Four maps follow one degraded, semi-arid Andean landscape (Villa de Leyva – Sáchica – Sutamarchán) from regional rainfall down to forest change, as a baseline for restoration planning.

| # | Chapter | Key finding |
|---|---|---|
| BL01 | Accumulated precipitation, last 90 days (Ricaurte Province) | 396.7 – 1,125.4 mm; the study valley is the driest sector (~400 mm) |
| BL02 | Watershed characterization, Moniquirá River Basin | 515.88 km², mean slope 21.4%, drainage density 0.80 km/km² |
| BL03 | Land cover classification, Landsat 8 SVM | 51.1% bare soil and sparse vegetation; Kappa 0.28 vs. Esri 2020 (reported honestly) |
| BL04 | Forest cover loss, 2017–2021 | 1,080.31 ha lost (~8% of 2017 forest), mostly to grassland/shrubland |
| FS01 | Environmental zoning from a drone orthophoto (Tocancipá) | 61.96 ha in 7 management zones, 127 polygons |

**Tools:** ArcGIS Pro (Spatial Analyst, Image Classification, Change Detection, editing) · Python for verification only

## Repository contents

- `index.html` — the project page (GitHub Pages)
- `maps/` — maps for the web (JPG, 150 dpi) · `thumbs/` — chapter thumbnails

## Data and limitations

NASA GPM IMERG Late Daily via Climate Engine · Copernicus GLO-30 DEM via OpenTopography · Landsat 8 C2 L1 (USGS) · Esri / Impact Observatory Sentinel-2 10 m Land Cover · DANE MGN · Esri basemaps. Drone orthophoto provided by Escuela Ambiental GIS (not redistributed here).

Satellite rainfall is not calibrated with stations. The land cover classification agrees with an independent reference mainly as a vegetation/soil split. The forest-loss "built-up" class is likely eroded soil misclassified by the source product.

Developed as part of the Escuela Ambiental GIS certification (2026).

---

Mariana Borrero · Biologist & GIS Analyst · [LinkedIn](https://www.linkedin.com/in/mariana-borrero-71008876)
