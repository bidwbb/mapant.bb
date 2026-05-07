# About MapAnt — Automated National-Scale Orienteering Maps

MapAnt is a family of projects that automatically generate orienteering-style maps at national scale from publicly available LIDAR data. The name references "ants in an anthill" — the colony of computers that collaboratively process the data.

- **Portal:** https://mapant.net/
- **Original (Finland):** https://mapant.fi/about.php

Created by **Jarkko Ryyppö** (also the creator of KP), **Joakim Svensk**, and **Mats Troeng**.

## How MapAnt Works — Architecture

Every MapAnt implementation follows the same general pipeline:

```
National LIDAR data (LAS/LAZ)
        │
        ▼
Pre-processing (LAStools): tiling, thinning, indexing, classification
        │
        ▼
Karttapullautin (KP): contours, cliffs, vegetation → PNG + DXF per tile
        │
        ▼
Tile generation: stitch KP PNGs → web tile pyramid (256×256 tiles, multiple zoom levels)
        │
        ▼
Web tile server: WMTS/WMS served via Leaflet.js frontend
```

### Pre-processing with LAStools

- `lastile` divides raw LIDAR into manageable squares (typically 250×250m with 35m buffer overlap)
- The buffer overlap prevents edge artifacts — each tile can be processed independently
- `lasthin` and `lasindex` optimize data for processing
- `lasheight` classifies vegetation by height: Low (0.3–1.2m), Medium (1.2–4.0m), High (4.0m+)

### KP Processing

- Each tile is processed independently, producing a PNG image
- Batch mode (`batch=1` in `pullauta.ini`) with configurable parallelism (`processes=N`)
- Multiple machines can process different tile subsets simultaneously

### Tile Pyramid Generation

- KP output PNGs are assembled into a standard web map tile pyramid
- The French [mapant-scripts](https://github.com/NicoRio42/mapant-scripts) includes `pullautin_to_tiles` for this step (Python/Pillow)
- Finland generated ~4 million tiles across all zoom levels

### Web Serving

- Standard WMTS/WMS tile services
- Leaflet.js web frontends for interactive viewing
- Some implementations serve via national geoportal infrastructure

## Country Implementations

### Finland (Original)
- **URL:** https://mapant.fi
- **LIDAR source:** National Land Survey of Finland laser scanning (2008–2016)
- **Additional data:** Topographic maps 1:10,000
- **Coverage:** ~80% of Finland
- **Scale:** 150 gigapixels at highest zoom, 0.7 pixels/meter
- **Tiles:** ~4 million at multiple zoom levels
- **Data processed:** ~10 TB
- **Compute:** 100 multi-processor computers in parallel, completed in 3 weeks (estimated 8 years on a single machine)
- **Services:** WMTS in TM35FIN/EPSG:3067 and Web Mercator/EPSG:3857

### Norway
- **URL:** https://mapant.no
- **Creators:** Terje Mathisen, Jan Kocbach, Henning Spjelkavik
- **LIDAR source:** National laser scanning + FKB cadastral/geographic data
- **Coverage:** >200,000 km² of 324,000 km² total
- **Compute:** 30 TB disk, peak ~200 CPU threads
- **Terje Mathisen's detailed pipeline guide:** http://tmsw.no/mapping/basemap_generation.html
  - 250×250m tiles with 35m buffer (320×320m processing squares)
  - 25cm contour intervals with triple-ring knoll/depression detection
  - Vegetation mapped to 2×2m grids with weighted circular averaging
  - Iterative calibration using benchmark reference locations

### Spain
- **URL:** https://mapant.es
- **GitHub:** https://github.com/manudona92/MapantES
- **LIDAR source:** PNOA-LIDAR (national aerial survey), 0.5–4 pts/m²
- **Additional data:** BTN25 topographic map, SIGPAC, OpenStreetMap
- **Architecture:** 1×1 km tiles; estimated 14 years for one PC to process all 505,000 km²
- **Innovation — MapAnt Client:** Desktop app that lets volunteers download tiles → process locally with KP → upload results
- **Peak:** 50 volunteers simultaneously, processing 2,500 tiles/hour
- **Stack:** PostgreSQL, PostGIS, GDAL, LAStools, .NET, Karttapullautin

### France
- **URL:** https://mapant.fr
- **GitHub:** https://github.com/NicoRio42/mapant-scripts
- **LIDAR source:** IGN (French Geographic Institute)
- **Language:** Python (96.9%)
- **Pipeline steps:**
  1. `lidar_download` — retrieve LAS/LAZ from IGN
  2. `lidar_thin_index` — thin and spatially index
  3. `lidar_merge` — merge overlapping files
  4. `lidar_delete_overlap` — remove duplicate coverage
  5. KP processing (generates PNGs)
  6. `lidar_sort` — organize outputs
  7. `pullautin_to_tiles` — build web tile pyramid from PNGs
- **Dependencies:** Python, Pillow, LAStools, Karttapullautin

### Switzerland
- **URL:** https://mapant.ch
- **Distinct approach:** Uses **OCAD** software instead of pure KP
- **Data sources** (from swisstopo): swissALTI3D (elevation), swissSURFACE3D (vegetation), swissTLM3D (features)
- **OCAD wiki:** https://www.ocad.com/wiki/ocad/en/index.php?title=MapAnt

### Estonia
- **URL:** https://routegadget.net/ee/about.php (beta)
- **LIDAR source:** Estonian Land Board (Maa-amet), full national coverage
- **Software:** Rust version of KP
- **Pipeline:** LIDAR → KP → merge with Basic Map GeoTIFF → re-color to orienteering style

### New Zealand
- **URL:** https://omap.nz
- **Creator:** Cameron de L'Isle (won ONZ Innovation Award)
- **Coverage:** ~25% of NZ as of 2022, expanding via volunteer processing
- **Started during 2020 COVID lockdown**

### Luxembourg
- **GitHub:** https://github.com/jgaffuri/mapantLU
- **Tools:** KP, Java-based pipeline
- **LIDAR source:** ACT 2019 Luxembourg LIDAR data

### Bavaria (Germany)
- **GitHub:** https://github.com/grst/mapant-bayern/
- **Tools:** KP + GDAL + GNU Parallel
- **LIDAR source:** Geoportal Bayern (CC-BY-4.0) + OpenStreetMap
- **Status:** Proof-of-concept for the Allgäu region

### USA (Pilot)
- **URL:** https://www.mapant.us
- **LIDAR source:** USGS 3DEP
- **Status:** Pilot project by Orienteering USA (OUSA)
- **OUSA ran an "O Forum" in April 2026** on orienteering basemap creation, with mapper Jon Torrance demonstrating Terje Mathisen's basemap tools
- **Reference:** https://orienteeringusa.org/2026/04/april-o-forum-orienteering-basemap-creation/

## Related Tools

### Garmin MapAnt Viewer
- **GitHub:** https://github.com/trygveasp/mapant
- Python tool that converts MapAnt PNG + world file (.pgw) into Garmin CustomMap KMZ files for viewing on Garmin GPS devices

## Two Models for Distributed Processing

**Centralized cluster** (Finland, Norway): A pool of machines processes all tiles centrally. Finland used 100 machines for 3 weeks.

**Distributed volunteer model** (Spain, New Zealand): Tiles distributed to volunteer PCs. Spain's MapAnt Client automates download → process → upload. Achieved 50 simultaneous volunteers at 2,500 tiles/hour.

## Key References

- Terje Mathisen's basemap generation guide: http://tmsw.no/mapping/basemap_generation.html
- Cassini — What and Why: https://cassini-map.com/what-and-why/
- MapAnt Spain ICA paper: https://ica-abs.copernicus.org/articles/3/136/2021/ica-abs-3-136-2021.pdf
- French mapant-scripts: https://github.com/NicoRio42/mapant-scripts
- Spanish MapantES ([English README](https://github.com/manudona92/MapantES/blob/main/README_ENG.md)): https://github.com/manudona92/MapantES
- Luxembourg mapantLU: https://github.com/jgaffuri/mapantLU
- Bavaria mapant-bayern: https://github.com/grst/mapant-bayern/
- Garmin viewer: https://github.com/trygveasp/mapant
- KP vegetation mapping guide: http://www.routegadget.net/karttapullautin/greenmapping.pdf
- OUSA basemap forum: https://orienteeringusa.org/2026/04/april-o-forum-orienteering-basemap-creation/
