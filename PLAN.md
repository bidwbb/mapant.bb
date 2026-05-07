# Project Plan — mapant.bb

## Phase 1: Tool Setup (Current)
- [x] Create project documentation (README, CLAUDE.md, ABOUT-*.md)
- [x] Initialize git repository
- [x] Research KP vs. Cassini
- [ ] Download and install Karttapullautin (Rust version) for Windows
- [ ] Download and install LAStools (check if already licensed)
- [ ] Optionally install PDAL via conda
- [ ] Optionally try Cassini via Docker
- [ ] Create directory structure (`data/raw/`, `data/utm/`, `output/`)
- [ ] Test tool installation with a small sample dataset

## Phase 2: First Map
- [ ] Download LIDAR data for a target area
- [ ] Inspect coordinate system with `lasinfo`
- [ ] Reproject to UTM if needed
- [ ] Run KP and review output
- [ ] Try same area with Cassini for comparison
- [ ] Tune `pullauta.ini` settings (vegetation thresholds, magnetic declination, etc.)
- [ ] Import DXF output into OCAD for refinement

## Phase 3: Workflow Refinement
- [ ] Create batch processing scripts for multi-tile areas
- [ ] Document area-specific settings (declination, vegetation tuning)
- [ ] Evaluate KP vs. Cassini output quality side by side
- [ ] Build a library of processed areas

## Phase 4: MapAnt-Style Deployment (Future)
- [ ] Study French mapant-scripts and Spanish MapantES pipelines
- [ ] Build tile pyramid generation from KP/Cassini output
- [ ] Explore contributing to MapAnt USA pilot

## Phase 5: Town-Level GIS Automation (Massachusetts)
- [ ] Research MassGIS town-level data: formats, feature classes, download methods
- [ ] Survey a few towns' GIS data to catalog schema differences (e.g., sidewalks as linear vs. area features, paved surface subtypes)
- [ ] Design a "town adapter" config format that maps each town's GIS feature classes to a common orienteering schema (ISOM symbols: paved area, trail, building, fence, water, etc.)
- [ ] Build a pipeline: download town GIS → normalize via adapter config → convert to shapefiles → overlay on LIDAR in KP/Cassini
- [ ] Create adapter configs for initial pilot towns
- [ ] Look for patterns across towns (shared GIS vendors/schemas) to reduce per-town effort
- [ ] Document the orienteering-symbol mapping decisions (which GIS features → which ISOM symbols)

## Notes
- KP can batch-process multiple LAZ files in a directory — may not need to merge before running
- USGS 3DEP is the primary data source for inland US areas
- NOAA Digital Coast works well for coastal areas (confirmed for eastern MA)
- User has OCAD license — can use for post-processing and potentially Swiss-style MapAnt approach
- Cassini is promising for large-area batch processing but still experimental
