# Earth Fingerprints project plan

Created: 2026-12-16T22:43:08Z
Last updated: 2026-12-16T22:43:08Z

**Status:** Accepted plan. Nothing is built yet.

## Goal

Describe every land cell on Earth by many measurements, including radar, gravity,
magnetics, temperature, lidar, and night lights, in one wide table. Then use it to:

1. Find twins: distant places that look alike.
2. Find the weirdest places.
3. Measure how much each layer contributes.
4. Compare the hidden world with the visible one.

Two further goals matter as much as the product: first-hand experience downloading,
processing, analyzing, and visualizing radar and many other datasets, and practice with
current geospatial tools where they fit.

The project owner writes all project code. The agent plans, explains, and reviews under
the [co-authoring protocol](../.rules/coauthoring_protocol.mdc).

## Where things are decided

- Data contracts and invariants: [architecture rule](../.rules/architecture.mdc).
- Grid and land scope: [decision 001](decisions/001-h3-grid-and-land-scope.md).
- Handling gaps: [decision 002](decisions/002-observed-filled-modeled-tables.md).
- App, streaming, and AWS: [decision 003](decisions/003-static-app-and-aws-limits.md).
- Table versioning: [decision 004](decisions/004-iceberg-table-versioning.md).
- Deferred ideas: [backlog](sprints/backlog.md).

## Roadmap

| Phase | Outcome | Done when |
|---|---|---|
| 0. Foundation | Land grid, layer contract and registry, tool comparison, Iceberg trial, one layer end to end | Elevation is in a validated, versioned cell table |
| 1. Thin slice | Five layers, `observed` v1, twins, public map | Someone else can open a link and find a twin |
| 2. Radar depth | Regional scenes and InSAR | Results are checked against independent products |
| 3. More families | Buildings and roads first, then the remaining layers in small groups | Each has provenance, coverage and a sanity check |
| 4. Full analysis | `filled` and `modeled` tables, weirdness, contribution, hidden vs visible, three-way comparison | Findings are written up with their limits |
| 5. Later | NISAR, finer regional grids | Scoped when reached |

AWS setup falls in Phase 1. Phases 2 and 3 can swap or interleave.

### App features by phase

- **Phase 1:** switch layers, click a cell for its fingerprint, compare two cells, and
  show a cell's twins.
- **Phase 3:** buildings and roads streamed from Overture when zoomed in.
- **Phase 4:** switch between `observed`, `filled`, and `modeled`.

## Candidate layers

Sources need a check of access, license and version before each is adopted. Only the Sentinel-1 mosaic, NISAR and Overture have been looked up so far.

| Family | Layer | Candidate source | View | Phase |
|---|---|---|---|---|
| Terrain | Elevation, roughness | Copernicus DEM | Visible | **1** |
| Radar | Backscatter, coherence | [Global Sentinel-1 mosaic](https://registry.opendata.aws/ebd-sentinel-1-global-coherence-backscatter/) (~1 km) | Hidden | **1** |
| Thermal | Surface temperature | MODIS or VIIRS | Hidden | **1** |
| Potential fields | Gravity anomaly | WGM2012 or EGM2008 | Hidden | **1** |
| Human | Night lights | VIIRS annual composite | Visible | **1** |
| Potential fields | Magnetic anomaly | EMAG2 | Hidden | 3 |
| Optical | Visible and infrared reflectance | MODIS or Sentinel-2 | Visible / hidden | 3 |
| Water, microwave | Soil moisture, brightness temperature | SMAP | Hidden | 3 |
| Lidar | Canopy height and structure | GEDI (no high latitudes), ICESat-2 | Visible | 3 |
| Ultraviolet | Aerosol index or UV reflectance | TROPOMI or OMI | Hidden | 3 |
| Hyperspectral | Surface minerals | EMIT (mainly arid regions) | Hidden | 3 |
| Very long wavelength | Lightning detected by VLF radio | WWLLN-based climatology | Hidden | 3 |
| Gamma | Potassium, thorium, uranium | National surveys; no uniform global map | Hidden | 3, regional |
| Built environment (vector) | Building density, size, type, height | [Overture Maps](https://docs.overturemaps.org/release-calendar/) | Visible | 3, first group |
| Built environment (vector) | Road density by class, intersections | Overture Maps | Visible | 3, first group |

Overture data is streamed, not copied, as recorded in [decision 003](decisions/003-static-app-and-aws-limits.md). Licenses need checking before the app publishes anything based on it.

Regional layers are shown on the map but stay out of global similarity scores by default.

## Rules for moving data onto the grid

- Fine rasters: aggregate all pixels in the cell (mean, spread, percentiles), weighted by pixel area.
- Coarse rasters: sample to cells and label the native resolution. Neighbouring cells may share a value, and the app says so.
- Radar: average in linear power, then convert to decibels. Averaging decibels directly gives a biased mean.
- Changing variables, such as temperature and soil moisture: use multi-year seasonal statistics, not a single date.
- Vector data: summarize directly with spatial SQL, as described below.

### Bringing in vector layers

Buildings and roads become feature columns in the same kind of layer table, so twins and weirdness treat them like any other layer.

- **Buildings:** count per km², share of ground covered, footprint size, mix of types, and height (mean, min, max) where heights exist, with the share of buildings that have one.
- **Roads:** split lines at cell edges, then take length per km² by road class, plus intersection density.
- **Direct statistics first, kernel density second.** Splitting roads by cell gives an exact density. Kernel density spreads each road into neighbouring cells, and the result depends on the bandwidth you pick. It suits a smooth map backdrop, and comparing the two is a good exercise.
- **Zero or missing?** No mapped buildings can mean none exist or nobody mapped them. Compare against night lights and population to flag doubtful cells, rather than recording a false zero.

## The four questions

1. **Twins:** nearest neighbours on scaled features, using only layers both cells have and requiring a minimum overlap. Nearby cells are excluded, or every twin would be next door.
2. **Weirdest:** distance to nearest neighbours, checked against a second method such as isolation forest. Artifacts and low-coverage cells are screened out first.
3. **Layer contribution:** split each squared distance by layer. Each family gets equal total weight, so a layer with ten columns doesn't win by column count. Also drop one layer at a time and see how the twins change.
4. **Hidden vs visible:** find neighbours separately in each space and measure the overlap. Neighbouring cells resemble each other, so significance tests must account for location. Gravity is partly shaped by terrain, so this needs stating too.

## Radar track

1. **Global:** turn the Sentinel-1 mosaic into seasonal backscatter and coherence columns.
2. **Regional scenes:** take GRD scenes for 2-3 contrasting regions through orbit correction, noise removal, calibration, speckle filtering and terrain correction. Compare with the mosaic and explain differences.
3. **InSAR:** make an interferogram from an SLC pair at one site with known deformation, such as an earthquake. Check it against a published result or an ASF on-demand product.
4. **NISAR (later):** compare L-band with C-band over the same regions. [Validated products](https://www.earthdata.nasa.gov/data/alerts-outages/nisar-validated-l-band-data-products-now-available) exist from October 2026 onward.

Processing software (sarsen, SNAP or ISCE) is chosen at the start of steps 2 and 3, including a check that it runs on Apple Silicon.

## Tools and where each one earns its place

| Tool | Job |
|---|---|
| Xarray, Zarr, Dask | Time-varying rasters such as temperature and soil moisture |
| SedonaDB | Raster-to-polygon statistics and vector joins for buildings and roads. [0.5.0](https://sedona.apache.org/latest/blog/2026/10/13/sedonadb-050-release/) has the raster functions; no mention of H3 support was found. |
| DuckDB with its H3 extension | H3 indexing and building the wide table |
| Iceberg (PyIceberg) | Versioned layer and wide tables |
| GeoParquet | Reading Overture, and cell tables with geometry for exchange. Internal tables need only the H3 ID. |
| PMTiles | Vector map tiles in the app: our basemap, plus Overture's buildings and roads |
| PyTorch | The `modeled` table |
| RaQuet | One raster backdrop, such as the radar mosaic. [The format](https://github.com/CartoDB/raquet/blob/master/format-specs/raquet.md) is still young, so it isn't the store of record. |
| lonboard, marimo | Exploring and checking layers during development |
| deck.gl, MapLibre, TypeScript | Public app |
| Rust | Only if measurement shows a bottleneck; raster-to-H3 binning is the likeliest |

Sprint 001 compares SedonaDB and DuckDB on the same raster-to-H3 task, and an ADR records the choice. Packages are added when a task needs them.

Local downloads get a size limit per layer. Free disk space was 141 GB on 2026-12-16.

## Experience claims and evidence

A claim counts only when its evidence exists and the owner did the work and can explain
it. Add a link when it does.

| Claim | Evidence required | Status |
|---|---|---|
| Downloaded and analyzed global radar data | Sentinel-1 mosaic columns in `observed` | Not started |
| Processed Sentinel-1 scenes | Regional GRD results compared with the mosaic | Not started |
| Produced an interferogram | InSAR result checked against an independent product | Not started |
| Visualized radar data | Radar layer in the public map | Not started |
| Integrated many remote-sensing and geophysical layers | Registry entries with provenance and sanity checks | Not started |
| Turned global vector data into features | Building and road columns from Overture | Not started |
| Streamed cloud-hosted geospatial data | Partial reads in the pipeline and app, with no full copy | Not started |
| Applied deep learning to geospatial data | `modeled` table tested against simpler methods | Not started |
| Used Iceberg, SedonaDB, DuckDB, and Zarr | Each used in a working pipeline step | Not started |
| Ran geospatial work on AWS | A completed job with its recorded cost | Not started |
| Published an interactive map | A public link | Not started |

## Next step

Draft the Phase 0 sprint in detail and outline Phase 1. Later sprints stay as outlines
until Phase 0 settles the tools.
