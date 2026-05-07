# LIDAR Data Sources and Preprocessing for KP

## LIDAR Data Sources in the USA

### USGS 3DEP (3D Elevation Program) — Primary Source for Inland Areas

The largest and most comprehensive US LIDAR source. Goal is nationwide coverage on an 8-year cycle.

- **URL:** https://www.usgs.gov/3d-elevation-program
- **Download tool:** [USGS LidarExplorer](https://apps.nationalmap.gov/lidar-explorer/)
- **Also:** [The National Map Downloader](https://apps.nationalmap.gov/downloader/)
- **AWS mirror:** https://registry.opendata.aws/usgs-lidar/
- **Coverage:** Nationwide (check LidarExplorer for specific area availability)
- **Format:** LAZ (compressed LAS)
- **Cost:** Free, no registration required
- **Quality levels:** QL1 (best, ~8 pts/m²), QL2 (standard, ~2 pts/m²)

**Important:** 3DEP does NOT use a uniform coordinate system. Each collection project may use UTM, State Plane, or other projections. Some use feet. Always check with `lasinfo` before processing.

**Bulk download tip:** Use the cart feature to collect tiles, then generate a wget/curl script for batch downloading. Plan for overnight downloads for county-sized areas.

### NOAA Digital Coast — Coastal Regions

- **URL:** https://coast.noaa.gov/digitalcoast/data/coastallidar.html
- **Download tool:** [Data Access Viewer (DAV)](https://coast.noaa.gov/dataviewer/)
- **Coverage:** All US coastal states, Puerto Rico, USVI, Guam, American Samoa — 600+ datasets
- **Format:** LAZ via bulk download, or custom-processed output (you can choose projection and datum)
- **Advantage:** You can request data pre-reprojected to UTM during the custom download process

Works well for eastern Massachusetts. Limited to coastal regions — no inland coverage.

### OpenTopography

- **URL:** https://opentopography.org/
- **Data catalog:** https://portal.opentopography.org/datasets
- **Coverage:** Hundreds of datasets across the US and internationally, often very high density (50+ pts/m²)
- **Access:** No account required for basic downloads; free account for bulk downloads
- **Note:** Access to USGS 3DEP via OpenTopography is restricted to academic use, but you can get the same data directly from USGS for free

### State-Level Programs

Many states have their own LIDAR portals with excellent coverage:

- **Massachusetts (MassGIS):** https://www.mass.gov/info-details/massgis-data-lidar-terrain-data — full state coverage, 2021 data for central/eastern MA
- **Minnesota:** https://www.mngeo.state.mn.us/chouse/elevation/lidar.html — full state
- **Vermont:** https://vcgi.vermont.gov/data-and-programs/lidar-program
- Check your state's GIS office for availability

### Other Sources

- **NEON:** https://data.neonscience.org/ — ecological research sites, 81 locations across US
- **US Interagency Elevation Inventory:** inventory of what LIDAR exists by state (helps you know what to look for)

---

## Preprocessing Tools

### LAStools (Recommended for Command-Line Preprocessing)

A suite of command-line tools for LAS/LAZ processing. Created by Martin Isenburg, maintained by rapidlasso GmbH.

- **GitHub:** https://github.com/LAStools/LAStools
- **Download:** https://rapidlasso.de/downloads/ or `choco install lastools`

**Free/open-source tools** (the ones we need):

| Tool | Purpose |
|------|---------|
| `lasinfo` | Print file metadata (projection, bounds, point count, classification breakdown) |
| `las2las` | Filter, transform, reproject, clip LAS/LAZ files |
| `lasmerge` | Merge multiple LAS/LAZ files into one |
| `las2txt` | Convert LAS to text (XYZ) format |
| `laszip` | Compress/decompress LAS ↔ LAZ |
| `lasindex` | Create spatial index for fast queries |

**Licensed tools** (free for small files, watermarked for large): `lasground`, `lasclassify`, `lasheight`, `lastile`, etc. — needed only for advanced processing like ground classification.

### PDAL (Fully Open-Source Alternative)

Point Data Abstraction Library — BSD licensed, pipeline-based processing.

- **Website:** https://pdal.io/
- **Install:** `conda install -c conda-forge pdal`
- **Python bindings:** `conda install -c conda-forge python-pdal`

### CloudCompare (Visual Inspection)

Free, open-source 3D point cloud viewer. Good for visual QA, not for batch processing.

- **Website:** https://www.cloudcompare.org/

### Python Libraries

- **laspy:** `pip install laspy[lazrs]` — read/write LAS/LAZ in Python
- **pyproj:** coordinate transformations
- **python-pdal:** PDAL bindings for Python

---

## Preprocessing Workflow

### What KP Expects

- LAS, LAZ, or XYZ (with classification) format
- **Coordinates must be in meters** (metric projection like UTM)
- Point cloud should be classified (at minimum: Class 2 = Ground; Class 1 = Unclassified)
- Vegetation classes (3/4/5 = Low/Medium/High Vegetation) improve green mapping quality

### Step 1: Download LAZ Files

**From USGS 3DEP:**
1. Go to https://apps.nationalmap.gov/lidar-explorer/
2. Navigate to your area of interest
3. Draw a polygon to select tiles
4. Add tiles to cart → generate download script → run it

**From NOAA:**
1. Go to https://coast.noaa.gov/dataviewer/
2. Draw area of interest → select datasets → submit custom download
3. You can request UTM output projection during this step
4. Wait for email with download link

### Step 2: Check Coordinate System

```bash
lasinfo -i downloaded_file.laz
```

Look for CRS/projection info. Key things to identify:
- **Projection type:** UTM (ready to use), State Plane (needs reprojection), Geographic/lat-lon (needs reprojection)
- **Units:** meters (ready) or feet (needs conversion)
- **EPSG code:** identifies the exact coordinate system

Alternative with PDAL:
```bash
pdal info --metadata downloaded_file.laz
```

### Step 3: Reproject to UTM If Needed

**From geographic coordinates (lat/lon) with auto zone detection:**
```bash
las2las -i input.laz -o output.laz -longlat -target_utm auto
```

**From State Plane (feet) to UTM Zone 19N (for eastern MA):**
```bash
las2las -i input.laz -o output.laz -epsg 2805 -target_epsg 32619 -feet -target_meter
```

**Using explicit EPSG codes:**
```bash
las2las -i input.laz -o output.laz -epsg <source_epsg> -target_epsg <target_epsg>
```

**Batch reproject all files in a directory:**
```bash
las2las -i raw\*.laz -odir utm -olaz -epsg <source> -target_epsg 32619 -cores 4
```

**Using PDAL:**
```bash
pdal translate input.laz output.laz reprojection --filters.reprojection.out_srs="EPSG:32619"
```

### Step 4: Merge Tiles (Optional)

KP can batch-process multiple files, so merging is optional. But if you want a single file:

```bash
lasmerge -i utm\*.laz -o merged.laz
```

Or with PDAL:
```bash
pdal_wrench merge --output=merged.laz utm\*.laz
```

### Step 5: Verify Classification

```bash
lasinfo -i merged.laz
```

Check the classification histogram. You want:
- Class 2 (Ground) — essential
- Class 1 (Unclassified/Default) — normal
- Classes 3/4/5 (Vegetation) — improves green mapping

Most USGS 3DEP data is pre-classified. If not, you'd need licensed LAStools (`lasground`) or other classification tools.

### Step 6: Run KP

```bash
pullauta input.laz
```

---

## Common EPSG Codes for US Regions

| Region | UTM Zone | WGS84 EPSG | NAD83 EPSG |
|--------|----------|------------|------------|
| Eastern MA | 19N | 32619 | 26919 |
| Western MA / CT | 18N | 32618 | 26918 |
| Central US (Chicago) | 16N | 32616 | 26916 |
| Mountain West (Denver) | 13N | 32613 | 26913 |
| Pacific NW (Seattle) | 10N | 32610 | 26910 |
| Southern CA | 11N | 32611 | 26911 |

## Alternative to Reprojection: KP's coordfactor Settings

If your data is in feet but otherwise in a suitable projection, you can skip reprojection and instead set scale factors in `pullauta.ini`:

```ini
coordxfactor=0.3048
coordyfactor=0.3048
coordzfactor=0.3048
```

This converts feet to meters on the fly. However, full reprojection to UTM is generally cleaner.
