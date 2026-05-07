# CLAUDE.md — Project Context for AI Assistants

## Project

This repo supports generating orienteering maps from LIDAR data using Karttapullautin (KP).

## Key Terms

- **KP** — Karttapullautin, the map generation tool (Rust version)
- **LAZ/LAS** — LIDAR point cloud formats (LAZ is compressed LAS)
- **UTM** — Universal Transverse Mercator projection; KP requires metric coordinates
- **3DEP** — USGS 3D Elevation Program, primary US LIDAR source
- **OOM** — OpenOrienteering Mapper, open-source orienteering map editor
- **DXF** — vector output format from KP, importable into OOM/OCAD
- **MapAnt** — national-scale automated orienteering map projects using KP (https://mapant.net/)
- **OUSA** — Orienteering USA, running a MapAnt USA pilot project

## Tools

- **Karttapullautin** (Rust): `pullauta` binary from https://github.com/karttapullautin/karttapullautin/releases
- **LAStools**: `lasinfo`, `las2las`, `lasmerge`, `las2txt` (free/open-source subset)
- **PDAL**: open-source alternative for reprojection and merging (`conda install -c conda-forge pdal`)

## Conventions

- All LIDAR data must be in UTM coordinates (meters) before running KP
- Eastern MA uses UTM Zone 19N (EPSG:32619 WGS84 / EPSG:26919 NAD83)
- Store raw downloads in `data/raw/`, reprojected files in `data/utm/`, KP output in `output/`
- `pullauta.ini` is the KP configuration file — adjust `northlinesangle` for local magnetic declination

## Common Commands

```bash
# Check LIDAR file info
lasinfo -i input.laz

# Reproject to UTM (auto-detect zone from lat/lon)
las2las -i input.laz -o output.laz -longlat -target_utm auto

# Reproject State Plane (feet) to UTM 19N
las2las -i input.laz -o output.laz -epsg 2805 -target_epsg 32619 -feet -target_meter

# Merge tiles
lasmerge -i *.laz -o merged.laz

# Run KP
pullauta input.laz
```
