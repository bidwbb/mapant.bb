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

## Resources

- [Vegetation mapping guide (PDF)](http://www.routegadget.net/karttapullautin/greenmapping.pdf)
- [Attackpoint discussion threads](http://www.attackpoint.org/discussionthread.jsp/message_1467929)
- [Orienteering BC basemap guide](https://orienteeringbc.ca/basemap-generation/)
