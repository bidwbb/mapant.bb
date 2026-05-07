# Project Plan

## Phase 1: Tool Setup (Current)
- [x] Create project documentation (README, CLAUDE.md, ABOUT-*.md)
- [x] Initialize git repository
- [ ] Download and install Karttapullautin (Rust version) for Windows
- [ ] Download and install LAStools
- [ ] Optionally install PDAL via conda
- [ ] Create directory structure (`data/raw/`, `data/utm/`, `output/`)
- [ ] Test tool installation with a small sample dataset

## Phase 2: First Map
- [ ] Download LIDAR data for a target area
- [ ] Inspect coordinate system with `lasinfo`
- [ ] Reproject to UTM if needed
- [ ] Run KP and review output
- [ ] Tune `pullauta.ini` settings (vegetation thresholds, magnetic declination, etc.)

## Phase 3: Workflow Refinement
- [ ] Create batch processing scripts for multi-tile areas
- [ ] Document area-specific settings (declination, vegetation tuning)
- [ ] Explore importing DXF output into OpenOrienteering Mapper
- [ ] Build a library of processed areas

## Notes
- KP can batch-process multiple LAZ files in a directory — may not need to merge before running
- USGS 3DEP is the primary data source for inland US areas
- NOAA Digital Coast works well for coastal areas (confirmed for eastern MA)
