# Global Building Explorer

A single HTML file that shows published building footprints on a world map and measures
them in the browser.

[![Licence: MIT](https://img.shields.io/badge/licence-MIT-6fcf97)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.1.3-4d9fe8)](CHANGELOG.md)
[![Single file](https://img.shields.io/badge/single_file-278_KB-8593a6)](index.html)
[![No build step](https://img.shields.io/badge/build_step-none-8593a6)](#setup-and-run)
[![Built at NARSS](https://img.shields.io/badge/built_at-NARSS-e0a34a)](#credits-and-data-sources)

**Live:** <https://ali-ezz.github.io/building-explorer/>

![The explorer over Imbaba, Giza: building outlines on satellite imagery, one building selected, and its measurements in the side panel](docs/images/preview.jpg)

<sub>Imbaba, Giza, from an earlier working session. Imagery © Esri World Imagery.
Building outlines © Google, Microsoft and Overture contributors.</sub>

## What it does

The page streams building footprints, height data, roads and historical satellite imagery
from their publishers. You can read the record of one building, summarise a selected area,
export the result for GIS software, or compare your own imagery and polygons with the
published data. There is no server or database of its own, and no build step.

## Features

**On the map**

- **Building record:** footprint area, perimeter, compactness, number of neighbouring
  buildings (outlines within 0.6 m), street access, block height for 2023 and 2020,
  estimated floors, and share of the built volume in view.
- **Imagery history:** a slider over the Esri World Imagery Wayback archive. The app says
  when two years show the same photograph at that location.
- **"Sharpest here":** searches archive releases for finer imagery of the current place.
- **Search and location:** place search through Nominatim, a find-me button, and the map
  position kept in the URL so that a view can be shared as a link.
- **Latin-script names:** English names where the data has them. Otherwise Greek,
  Cyrillic, Arabic, Persian, Hebrew, Thai and Devanagari names are transliterated
  character by character.
- Light and dark themes.

**Area analysis and export**

- Drag a rectangle to get count, density, footprint sizes, covered ground, street access
  and **block complexity** (how many parcels must be crossed to reach a street). The app
  cites the method as *Infrastructure deficits and informal settlements in sub-Saharan
  Africa*, Nature, 2025.
- Download one ZIP: a two-colour mask with a one-pixel seam between touching buildings, an
  instance mask, footprints as GeoJSON, statistics as CSV, world files, `.prj` files and
  a text README. Rasters are in EPSG:3857.

**Your own data**

- **Imagery:** GeoTIFF placed from its own header (WGS84, Web Mercator or UTM), a JPEG
  placed from its EXIF GPS position, or a plain picture placed by hand and then snapped to
  the map imagery by correlation.
- **Polygons:** GeoJSON, KML and CSV (points or WKT), compared building by building with
  the published data by testing whether a centroid falls inside a polygon.
- **Optional model:** a public 15 MB building-segmentation model that runs in the browser
  on your picture. Its result is scored against the published footprints.

### Measured or estimated

| | |
|---|---|
| **Computed from footprints** | area, perimeter, compactness, neighbours, counts, density, coverage, block complexity. They are only as accurate as the source outlines and roads. |
| **Published by the source** | footprint confidence, where the source provides it |
| **Estimated** | height (from a grid of about 76 m, so it describes the block and not one roof), floors (height ÷ 3.0 m), population share (a share of built volume to multiply by a total you trust, **not a headcount**) |

## How it works

```mermaid
flowchart LR
    subgraph P[Public data publishers]
        F[Footprints: VIDA and Overture]
        R[Roads and divisions: Overture]
        H[Height and density: Microsoft]
        I[Imagery: Esri Wayback]
        S[Search: Nominatim]
    end
    U[Your imagery or polygons] --> B[index.html in the browser]
    P --> B
    B --> M[Map and side panel]
    B --> Z[ZIP export]
```

Overture keeps only recent releases online, so the page reads the current release name from
Overture's STAC catalogue. If that lookup fails, it uses the release written in the code
(`2026-11-18.0`).

Map rendering uses MapLibre GL JS 4.7.1 and PMTiles 3.2.0. geotiff.js 2.1.3 and ONNX
Runtime Web 1.20.1 are loaded only when a feature needs them. Where two footprint sources
cover the same view, the app draws the denser one, and the other can be switched on under
**Sources**.

Your files are processed in the browser and the code sends no upload request for them.
Search text goes to Nominatim, and map requests go to the publishers listed below.

## Setup and run

An internet connection is required: no data or library is stored in this repository.

```bash
git clone https://github.com/ali-ezz/building-explorer.git
cd building-explorer
python3 -m http.server 8765
```

Then open <http://localhost:8765/index.html>. To host it, serve `index.html` from any
static web server.

Once the map loads:

1. Click a building to open its record. The page opens over Imbaba, Cairo.
2. Switch Buildings to **In selection** and drag a rectangle to analyse an area.
3. Press **Download all** to get the ZIP export.

## Results

These figures are recorded by the author in the text and code comments of
[`index.html`](index.html). The scripts and input data behind them are not in this
repository, and they were not measured again for this README.

| Finding | Where it applies |
|---|---|
| Imagery positional accuracy 0.40 to 0.60 m (aerial survey) | Johannesburg, New York, Berlin |
| Imagery positional accuracy 8.47 m (satellite) | the other places listed in the code, including Cairo, Lagos, Dhaka and Paris |
| One archive release 1.6× sharper than another, with about half the position error | Kibera |
| Height data about 2 m lower than finer data | one test city |
| 74 to 90% of one source's polygons lie on a building the other source already has | the comparison noted in the code |
| VIDA footprints in one maximum-zoom tile: 3,208 in Imbaba, none in Beijing; Overture: 3,819 in Beijing | single tiles |

### Earlier study (not checkable here)

The author reports that this explorer came out of a study on segmenting individual
buildings in dense informal settlements, in which:

- a fine-tuned model added about 9.5% over the public building data at roughly 50%
  precision, and separated touching buildings worse than the public data;
- 0.26 m per pixel was the finest free imagery found over the study area.

That research repository is private, so **these numbers cannot be checked from here**.

## What was checked, and what is not verified

Checked on 28 November 2026 with headless Chromium, on a local copy of this version:

- The map loaded Overture release `2026-11-18.0`, with no HTTP errors and no page errors.
- Over Imbaba, clicking a building opened its record, and selecting an area produced the
  area report with street access figures.
- The downloaded ZIP held the two masks with their world and `.prj` files, GeoJSON, CSV
  and a README.

Not verified:

- The fallback release used when the STAC lookup fails.
- Imagery history, "Sharpest here", search, find-me, transliterated names, light theme.
- Loading your own GeoTIFF, JPEG or polygons, and the segmentation model.
- Phones, tablets, and browsers other than Chromium.
- Opening the export in QGIS, and the accuracy of any computed figure.
- There is no automated test suite.

## Limitations

- The app depends on third-party services. If one removes or moves a file, features can
  stop working, and the page can stay on the "Starting the map…" screen. This happened when
  a fixed Overture release was removed.
- The fallback Overture release will also be removed in time. After that, loading depends
  on the STAC lookup succeeding within 4 seconds.
- Coverage differs by place and source. Some areas have few or no footprints.
- Building outlines and imagery can be from different dates.
- A footprint cannot be positioned better than the imagery it was traced from.
- Height, floors and population share are block-level estimates.
- Street access and block complexity depend on the road data. Unmapped alleys make access
  look worse than it is.
- The segmentation model's quality on dense informal areas is unmeasured.

## Project structure

```text
index.html           the whole application
docs/images/         screenshot used in this README
ATTRIBUTION.md       data and software licences
CHANGELOG.md         release notes
CITATION.cff         citation data
LICENSE              MIT licence for the viewer code
```

`index.html` first came from a generator in a private project repository and is now edited
here directly.

## Credits and data sources

Built at **NARSS** (National Authority for Remote Sensing and Space Sciences, Egypt).

Attribution is a condition of these data licences. Keep it in any copy you publish or
redistribute.

| Layer | Source | Licence |
|---|---|---|
| Buildings | Google Open Buildings + Microsoft, combined by VIDA | CC BY-4.0 |
| Buildings | Overture Maps | ODbL / CC BY-4.0 |
| Height, density | Microsoft Building Density | CDLA-Permissive-2.0 |
| Imagery | Esri World Imagery Wayback | Esri terms |
| Roads, divisions | Overture Maps / OpenStreetMap | ODbL |
| Place search | Nominatim / OpenStreetMap | ODbL |
| Segmentation model | geobase, via geoai.js | MIT |

The **About the data** panel in the app and the README inside each export carry the
credits. Links and software licences are in [ATTRIBUTION.md](ATTRIBUTION.md).

## Licence

The viewer code is **MIT**, see [LICENSE](LICENSE). The map data keeps its own licences.

To cite the software, use [CITATION.cff](CITATION.cff) or GitHub's "Cite this repository"
button.
