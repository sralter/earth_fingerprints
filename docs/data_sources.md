# Local data: what to download, where from, and how big

Created: 2026-12-21T00:00:00Z
Last updated: 2026-12-21T00:00:00Z

**Status:** Agreed plan for local downloads. Nothing is downloaded yet.

## Scope and limits

- **Region:** the contiguous United States (CONUS). The bounding box is 24-50° N,
  125-66° W. It also holds parts of Canada and Mexico, which the land grid drops.
- **Disk limit:** 50 GB for all local raw data, agreed on 2026-12-21. Free space was
  126 GB on that day.
- **Why CONUS:** it allows offline work while keeping the downloads small. Lesson 001f
  still reads elevation from the cloud without downloading it, and global runs read
  from the cloud too.
- **Where:** everything goes under `data/raw/` at the repository root. Git ignores
  `data/`. Keep raw files unchanged, as
  [pipeline_io.mdc](../.rules/pipeline_io.mdc) requires.

At resolution 5, CONUS has roughly 30,000 to 33,000 cells. That is an estimate: about
8.1 million km² divided by a typical mid-latitude cell area. Lesson 001b gives the real
count. NYC alone would be only a handful of cells.

## Budget

| Data | Lessons | Size | Account | Measured? |
|---|---|---|---|---|
| Natural Earth boundaries | 001b, 001c | 23 MB | None | Yes, from file headers |
| Copernicus DEM GLO-90, CONUS tiles | 001f-001n, offline | 5.3 GB (1,181 tiles) | None | Yes, from the bucket listing |
| Sentinel-1 global seasonal mosaics, 3 products × 4 seasons | Next sprint | 3.9 GB | None | Yes, from the bucket listing |
| MODIS land surface temperature MOD11C3 v061, 2015-2024 | Next sprint | 8.4 GB (120 months) | NASA Earthdata | Yes, from NASA's catalog |
| Black Marble night lights VNP46A4 v2, 2024, CONUS tiles | Next sprint | About 4.5 GB | NASA Earthdata | Estimate: 13.4 GB for 3 years, divided by 3 |
| WGM2012 gravity, global 2′ grids | Next sprint | Under 0.5 GB | Possibly a form | Estimate: 10,800 × 5,400 cells × 4 bytes is 233 MB per grid |
| **Subtotal** | | **About 22 GB** | | |
| Phase 2 radar scenes (not yet) | Phase 2 | About 20 GB | NASA Earthdata | Estimate below |

**Phase 2 scenes stay out of this download.** Over NYC, a Sentinel-1 GRD scene is
1.0-1.7 GB and an SLC scene is 4.5-7.9 GB, according to ASF's search API on
2026-12-21. A few GRD scenes for two or three regions plus one SLC pair would come to
about 20 GB. Processing them makes several times that again, which would pass the
limit. Download them once the processing software is chosen. The InSAR site will
probably be an earthquake such as Ridgecrest, California (2019), not NYC.

Not needed locally: Copernicus GLO-30 (about nine times the size, and finer than cells
16 km across), and the 1° Sentinel-1 tiles at 3″ (about 20 GB for CONUS, where the
0.01° mosaic is already finer than a cell).

## Commands

Run each from the repository root, so the relative `data/raw/...` paths land in this
repository and not in your Downloads folder. The `aws` commands need no AWS account
because of `--no-sign-request`. These commands have not been run.

### Natural Earth boundaries (23 MB)

`countries_lakes` and `states_provinces_lakes` have the large lakes cut out, so the
Great Lakes count as water. Public domain.

```bash
mkdir -p data/raw/natural_earth && cd data/raw/natural_earth && for f in cultural/ne_10m_admin_0_countries_lakes cultural/ne_10m_admin_1_states_provinces_lakes physical/ne_10m_land physical/ne_10m_lakes; do curl -fLO "https://naciscdn.org/naturalearth/10m/$f.zip"; done; cd -
```

### Copernicus DEM GLO-90 for CONUS (5.3 GB)

This copies only the elevation file from each tile folder. A tile is named after its
south-west corner, so `N41_00_W074` covers 41-42° N, 74-73° W. Listing the bucket takes
a minute or two before copying starts. You can stop and rerun the command: `sync`
skips files already copied.

```bash
aws s3 sync --no-sign-request s3://copernicus-dem-90m/ data/raw/copernicus_dem_glo90/ --exclude "*" --include "*_N2[4-9]_00_W06[6-9]_00_DEM.tif" --include "*_N2[4-9]_00_W0[7-9][0-9]_00_DEM.tif" --include "*_N2[4-9]_00_W1[01][0-9]_00_DEM.tif" --include "*_N2[4-9]_00_W12[0-5]_00_DEM.tif" --include "*_N[34][0-9]_00_W06[6-9]_00_DEM.tif" --include "*_N[34][0-9]_00_W0[7-9][0-9]_00_DEM.tif" --include "*_N[34][0-9]_00_W1[01][0-9]_00_DEM.tif" --include "*_N[34][0-9]_00_W12[0-5]_00_DEM.tif"
```

- **Check:** `find data/raw/copernicus_dem_glo90 -name "*_DEM.tif" | wc -l` should show
  about 1,181.
- **Facts:**
  - Heights are in metres above the EGM2008 geoid. The CRS is WGS 84 (EPSG:4326).
  - Pixels are 3″ (0.000833°), about 90 m.
  - Ocean has no tiles; the readme says to treat it as height 0.
  - The tile metadata says edition 03, dated 2020-10-27.
  - Licence: the Copernicus DEM licence, in each tile's `INFO/eula_F.pdf`.

### Sentinel-1 global seasonal mosaics (3.9 GB)

These are VV and VH backscatter amplitude, plus 12-day VV coherence, for each of four
seasons (December 2019 to November 2020). The pixels are 0.01°, about 1 km. Licence
CC BY 4.0.

```bash
aws s3 sync --no-sign-request s3://sentinel-1-global-coherence-earthbigdata/data/mosaics/ data/raw/s1_global_coherence/mosaics/ --exclude "*" --include "*_vv_AMP_*" --include "*_vh_AMP_*" --include "*_vv_COH12_*"
```

- **Check:** 12 files.
- **Leave the rest for now:** the bucket has 88 mosaics in total (11 GB), including
  6- to 48-day coherence and decay-model parameters. Add them if the radar lesson
  needs them.

### NASA Earthdata: temperature (8.4 GB) and night lights (about 4.5 GB)

One free NASA Earthdata account covers both. Night lights come from NASA's Black
Marble here, not the Colorado School of Mines files, so no second account is needed.

**Make the account (about 5 minutes):**

1. Register at <https://urs.earthdata.nasa.gov/users/new>, then confirm the email.
2. Store the login once. This asks for your username and password in the terminal and
   saves them to `~/.netrc`, which only your user can read. Don't put them in the
   repository or in chat.

   ```bash
   uv run --no-project --with earthaccess python -c "import earthaccess; earthaccess.login(strategy='interactive', persist=True)"
   ```

3. If a download later fails with 401 or 403, sign in at the same site, open
   **Applications → Authorized Apps**, and approve the data centre it names (LP DAAC
   for MODIS, LAADS for Black Marble).

**Download** (both run as one command):

```bash
uv run --no-project --with earthaccess python -c "
import earthaccess as ea
ea.login(strategy='netrc')
lst = ea.search_data(short_name='MOD11C3', version='061', temporal=('2015-01-01', '2024-12-31'))
ea.download(lst, 'data/raw/modis_mod11c3_v061')
vnl = ea.search_data(short_name='VNP46A4', version='2', temporal=('2024-01-01', '2024-12-31'), bounding_box=(-125, 24, -66, 50))
ea.download(vnl, 'data/raw/black_marble_vnp46a4_v2')
"
```

- **Check:** 120 MOD11C3 `.hdf` files of about 73 MB each. For Black Marble, check
  that the file names start with `VNP46A4.A2024001`. If 2023 files appear too, delete
  them before the next step needs the space.
- **Facts:**
  - MOD11C3 is a monthly global grid at 0.05°, in HDF4. Its `LST_Day_CMG` and
    `LST_Night_CMG` are kelvin × 50 (scale factor 0.02), and 0 means no data.
  - VNP46A4 is a yearly composite in 10° tiles, in HDF5, at 15″ (about 500 m).

### WGM2012 gravity (under 0.5 GB)

Download in a browser from the Bureau Gravimétrique International:
<https://bgi.obs-mip.fr/grids-and-models-2/> → **Download global grids** (DOI
10.18168/bgi.23). Take the Bouguer and free-air anomaly grids. Put them in
`data/raw/wgm2012/`.

The page says the grids are "provided for academic purposes". Read its terms of use
before anything based on them is published.

## After downloading

Write down when you downloaded each source. For a browser download, also note the file
names and sizes. 001d turns these facts into registry entries.
