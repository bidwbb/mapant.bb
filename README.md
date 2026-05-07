# KP — Orienteering Map Generation from LIDAR

This project contains tools, configuration, and workflows for generating orienteering maps from LIDAR data using [Karttapullautin](https://github.com/karttapullautin/karttapullautin) (KP) — the Rust version.

## Overview

KP automatically produces orienteering training maps (contours, vegetation density, cliffs, depressions) from classified LIDAR point cloud data. This repo holds our preprocessing scripts, configuration, and documentation for working with US LIDAR data.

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

## Documentation

- [ABOUT-KP.md](ABOUT-KP.md) — Karttapullautin overview and version comparison
- [ABOUT-LIDAR.md](ABOUT-LIDAR.md) — LIDAR data sources and preprocessing guide
- [ABOUT-MAPANT.md](ABOUT-MAPANT.md) — How MapAnt creates national-scale maps automatically
- [PLAN.md](PLAN.md) — Project plan and next steps
- [CLAUDE.md](CLAUDE.md) — AI assistant context for this project
