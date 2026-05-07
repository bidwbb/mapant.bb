# mapant.bb — Orienteering Map Generation from LIDAR

Tools, configuration, and workflows for generating orienteering maps from LIDAR data using [Karttapullautin](https://github.com/karttapullautin/karttapullautin) (KP) and potentially [Cassini](https://github.com/NicoRio42/cassini).

## Overview

KP and Cassini automatically produce orienteering training maps (contours, vegetation density, cliffs, depressions) from classified LIDAR point cloud data. This repo holds preprocessing scripts, configuration, and documentation for working with US LIDAR data — with an eye toward the [MapAnt USA](https://www.mapant.us) pilot project led by Orienteering USA.

## Workflow

1. **Acquire LIDAR data** — download LAZ files from USGS 3DEP, NOAA, or state programs
2. **Inspect** — check coordinate system and classification with `lasinfo` or `pdal info`
3. **Reproject** — transform to UTM (meters) if needed using `las2las` or `pdal translate`
4. **Merge** — stitch tiles together with `lasmerge` if needed (or use KP batch mode)
5. **Run KP** — `pullauta input.laz` to generate map images and DXF vectors
6. **Import to OCAD / OOM** — load DXF files into mapping software for final editing

## Prerequisites

- **Karttapullautin** (Rust version) — [download from GitHub releases](https://github.com/karttapullautin/karttapullautin/releases)
- **LAStools** — [download](https://rapidlasso.de/downloads/) or `choco install lastools`
- **PDAL** (optional) — `conda install -c conda-forge pdal`
- **OCAD** (optional) — commercial orienteering map editor, [ocad.com](https://www.ocad.com/)

## Documentation

- [ABOUT-KP.md](ABOUT-KP.md) — Karttapullautin overview, version comparison, and Cassini alternative
- [ABOUT-LIDAR.md](ABOUT-LIDAR.md) — LIDAR data sources and preprocessing guide
- [ABOUT-MAPANT.md](ABOUT-MAPANT.md) — How MapAnt creates national-scale maps automatically
- [PLAN.md](PLAN.md) — Project plan and next steps
- [CLAUDE.md](CLAUDE.md) — AI assistant context for this project

## References

### Map Generation Tools

| Tool | Description | Link |
|------|-------------|------|
| **Karttapullautin (KP)** | Main map generator (Rust). Self-contained binary, mature, powers most MapAnt projects | [GitHub](https://github.com/karttapullautin/karttapullautin) · [Website](https://www.routegadget.net/karttapullautin/) |
| **Cassini** | Alternative generator (Rust). Uses PDAL, better tile-edge handling, powers mapant.fr | [GitHub](https://github.com/NicoRio42/cassini) · [Website](https://cassini-map.com/) |
| **LAStools** | LIDAR preprocessing suite (lasinfo, las2las, lasmerge) | [GitHub](https://github.com/LAStools/LAStools) · [Download](https://rapidlasso.de/downloads/) |
| **PDAL** | Open-source point cloud processing library | [Website](https://pdal.io/) · [GitHub](https://github.com/PDAL/PDAL) |

### MapAnt Projects — National-Scale Automated Maps

| Country | URL | Notes |
|---------|-----|-------|
| **Portal** | https://mapant.net/ | Directory of all MapAnt projects |
| **Finland** | https://mapant.fi · [About](https://www.mapant.fi/about.php) | The original. 100 machines, 3 weeks, 150 gigapixels |
| **Norway** | https://mapant.no | Terje Mathisen's pipeline. [Technical guide](http://tmsw.no/mapping/basemap_generation.html) |
| **Sweden** | https://gokartor.se | Branded "Gokartor" |
| **Estonia** | https://mapantee.gokartor.se/ · [About](https://routegadget.net/ee/about.php) | Beta, uses Rust KP |
| **France** | https://mapant.fr | Uses **Cassini** (not KP). By Nicolas Rio |
| **Spain** | https://mapant.es | Volunteer distributed processing via MapAnt Client |
| **Switzerland** | https://mapant.ch | Uses **OCAD** instead of KP |
| **New Zealand** | https://omap.nz | Community volunteer effort |
| **Luxembourg** | [mapantLU](https://github.com/jgaffuri/mapantLU) | Uses KP, Java-based pipeline |
| **USA** | https://www.mapant.us | **OUSA pilot project** |

### MapAnt Code Repositories

| Repo | What it does | Link |
|------|-------------|------|
| **mapant-scripts** (France) | Python pipeline: download LIDAR → thin/index → merge → KP/Cassini → tile pyramid | [GitHub](https://github.com/NicoRio42/mapant-scripts) |
| **MapantES** (Spain) | Full MapAnt system with volunteer client app ([English README](https://github.com/manudona92/MapantES/blob/main/README_ENG.md)) | [GitHub](https://github.com/manudona92/MapantES) |
| **mapantLU** (Luxembourg) | KP-based pipeline for Luxembourg using ACT 2019 LIDAR | [GitHub](https://github.com/jgaffuri/mapantLU) |
| **mapant-bayern** (Bavaria) | Proof-of-concept for Allgäu region, KP + GDAL + GNU Parallel | [GitHub](https://github.com/grst/mapant-bayern/) |
| **mapant (Garmin)** | Python tool to convert MapAnt PNGs to Garmin CustomMap KMZ files | [GitHub](https://github.com/trygveasp/mapant) |

### Guides and Community

- [Terje Mathisen's basemap generation guide](http://tmsw.no/mapping/basemap_generation.html) — the most detailed technical reference for the LAStools + KP pipeline
- [Cassini — What and Why](https://cassini-map.com/what-and-why/) — explains the architectural differences from KP
- [KP vegetation mapping guide (PDF)](http://www.routegadget.net/karttapullautin/greenmapping.pdf)
- [Orienteering BC basemap guide](https://orienteeringbc.ca/basemap-generation/)
- [OUSA April 2026 O Forum — Basemap Creation](https://orienteeringusa.org/2026/04/april-o-forum-orienteering-basemap-creation/)
- [MapAnt Spain ICA paper (PDF)](https://ica-abs.copernicus.org/articles/3/136/2021/ica-abs-3-136-2021.pdf)
- [Attackpoint discussion threads](http://www.attackpoint.org/discussionthread.jsp/message_1467929)
