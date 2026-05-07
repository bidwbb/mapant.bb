# About Karttapullautin (KP)

Karttapullautin (Finnish for roughly "map machine") is an open-source tool that automatically generates orienteering training maps from classified LIDAR point cloud data. Created by Jarkko Ryyppö, it won a Maps4Finland award and placed 3rd (plus public vote winner) in Apps4Finland 2012.

KP has been used in major projects including MapAnt Finland (covering nearly all of Finland), plus MapAnt projects for New Zealand, Spain, Estonia, Norway, and ongoing work on MapAnt USA.

- **Website:** https://www.routegadget.net/karttapullautin/
- **GitHub (Rust version):** https://github.com/karttapullautin/karttapullautin
- **Releases:** https://github.com/karttapullautin/karttapullautin/releases

## Rust Version vs. Original Perl Version

### Recommendation: Use the Rust Version

The Rust rewrite is the clear choice for all new users. Here's why:

| Aspect | Perl (Original) | Rust (Current) |
|--------|-----------------|----------------|
| Last release | v20190203 (Feb 2019) | v2.12.0 (May 2026) |
| Actively maintained | No | Yes (92 releases, active development) |
| Speed | Baseline | **7–10x faster** (up to 30x reported) |
| External dependencies | LAStools, Perl, GD, GDAL | **None** — self-contained binary |
| Platform support | Windows native; Mac/Linux via workaround | Pre-built binaries for Windows, macOS (Intel + ARM), Linux |
| LAS/LAZ handling | Requires external LAStools | Built-in via las-rs library |
| Parallel processing | Limited | Native multi-threading |
| License | Free for non-commercial/sport use | GPL-3.0 |

### Key advantages of the Rust version:

1. **Actively maintained** — The Perl version hasn't been updated since 2019. The Rust version has had 92 releases through May 2026.
2. **Dramatically faster** — Real-world benchmarks show 125 km² processed in under 2 minutes on an M3 MacBook Pro. Processing that previously took 25 minutes now takes 2 minutes.
3. **No external dependencies** — Just download a single binary. No need to install Perl, LAStools, or compile anything. (You still need LAStools for *preprocessing* — coordinate transforms, merging — but KP itself doesn't need it.)
4. **The original author contributes** — Jarkko Ryyppö (@jagge) is a contributor to the Rust version, so it carries forward his domain expertise.
5. **Even kartta-pack (the Perl packager) recommends it** — The maintainer of the Perl packaging project directs users to the Rust version.

### The only reason to consider the Perl version:

If you have an existing workflow tied to specific deprecated utility commands that weren't carried over. This is unlikely for most users.

## How KP Works

1. **Input:** Classified LIDAR data (LAS, LAZ, or XYZ format) in metric coordinates
2. **Configuration:** `pullauta.ini` controls parameters:
   - `northlinesangle` — magnetic declination
   - `thinfactor` — point cloud thinning (e.g., 0.25 keeps 25% of points)
   - `greenshades` — vegetation density thresholds
   - `batch` — enables batch processing with configurable parallel threads
   - `coordzfactor` — Z-coordinate scale factor (e.g., 0.3048 for feet-to-meters)
3. **Run:** `pullauta input.laz`
4. **Output:**
   - `pullautus.png` — 600 DPI georeferenced map image
   - `pullautus.pgw` — world file for georeferencing
   - `pullautus_depr.png` — version with purple depression markings
   - DXF vector files: contours (multiple intervals), cliffs, knolls, depressions, vegetation
5. **Post-processing:** Import DXF files into OpenOrienteering Mapper or OCAD using CRT symbol mapping files

## Installation (Rust Version)

### Windows
1. Go to https://github.com/karttapullautin/karttapullautin/releases
2. Download the Windows binary (e.g., `pullauta-windows-amd64.zip`)
3. Extract and add to PATH or place in your project directory

### Building from Source
```bash
# Install Rust from https://rustup.rs
cargo build --release
# For optimal performance on your CPU:
RUSTFLAGS="-C target-cpu=native" cargo build --release
```

## Cassini — An Alternative to KP

[Cassini](https://cassini-map.com/) is a newer open-source tool (also written in Rust) created by **Nicolas Rio** as the rendering engine for [MapAnt France](https://mapant.fr). It is explicitly inspired by KP and Terje Mathisen's pipeline but takes a different architectural approach.

- **GitHub:** https://github.com/NicoRio42/cassini
- **Website:** https://cassini-map.com/what-and-why/
- **License:** GPL-3.0
- **Latest release:** v0.16.0 (Feb 2026), 37 total releases
- **Status:** Self-described as "very early stage and still experimental"

### Key Architectural Difference: Tile Edge Handling

In KP, avoiding edge artifacts between tiles requires reading neighboring LIDAR tiles as a buffer zone — meaning each LIDAR point gets read 10+ times across overlapping tile processes. This is the classic approach used by all KP-based MapAnt projects.

Cassini uses a **two-step pipeline**:
1. **Step 1:** Process all LIDAR tiles once via PDAL, generating intermediary raster files (DEMs and vegetation density)
2. **Step 2:** Render the final map from those rasters, with buffering applied at the raster stage

Since rasters are much smaller and faster to read than raw LIDAR, this dramatically reduces processing time for large areas. Each LIDAR point is read only once.

### KP vs. Cassini Comparison

| Aspect | KP | Cassini |
|--------|-----|---------|
| Dependencies | **None** — single binary | Requires PDAL + GDAL (via Docker or Conda) |
| Windows setup | Download and run | Docker recommended (Conda unstable on Windows) |
| Maturity | Mature, 92 releases, battle-tested | Experimental, 37 releases, evolving API |
| User community | Large, extensive docs/tutorials | Small, primarily French orienteering community |
| Tile edge handling | Buffer overlap (reads each point 10+ times) | Two-step raster approach (reads each point once) |
| Large-area speed | Slower due to point re-reading | Faster for national-scale batch processing |
| Re-rendering | Must re-process LIDAR | Can re-render from cached rasters without re-processing LIDAR |
| Output | PNG + DXF vectors | PNG + world files (no DXF) |
| Used by | MapAnt Finland, Norway, Spain, Estonia, NZ, Luxembourg, Bavaria | MapAnt France |

### Which to Use?

**For getting started and single-area maps: Use KP.** It's a single binary download, mature, well-documented, and produces both raster and vector output. The DXF output lets you refine maps in OCAD or OpenOrienteering Mapper.

**For national-scale batch processing: Cassini may be worth evaluating** once it matures, especially if you're processing hundreds of km². The two-step architecture is genuinely more efficient at scale. But it's still experimental, lacks DXF output, and requires Docker on Windows.

**Community consensus:** There are no direct quality comparisons in English-language orienteering forums yet. Cassini's creator notes that automated maps "do not replace the work of a true cartographer" — which is equally true of KP output. Both produce base maps that benefit from manual cartographic refinement.

## Resources

- [Vegetation mapping guide (PDF)](http://www.routegadget.net/karttapullautin/greenmapping.pdf)
- [Attackpoint discussion threads](http://www.attackpoint.org/discussionthread.jsp/message_1467929)
- [Orienteering BC basemap guide](https://orienteeringbc.ca/basemap-generation/)
- [Cassini — What and Why](https://cassini-map.com/what-and-why/)
- [Cassini tutorial (French)](https://mapant.fr/blog/cassini-pour-les-nuls)
