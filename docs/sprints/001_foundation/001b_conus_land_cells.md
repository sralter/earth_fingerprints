# Lesson 001b — Land cells for the contiguous United States

Created: 2026-12-21T00:00:00Z
Last updated: 2026-12-21T00:00:00Z

> **Sprint:** 001 · **Workstream:** [Foundation](README.md) · **Tier:** B
> **Phase:** 1 — assignment · **Branch:** `feature/001-foundation`, merging to `main`

**Requires:** 001a's `grid.py` and `cli.py`, and the Natural Earth download in
[data sources](../../data_sources.md). **Blocks:** 001c, 001g, 001h.
**Owner:** You write all the code.

> **Written early.** The human approved drafting this before 001a was accepted, on
> 2026-12-21. Recheck sections 2 and 5 against the accepted 001a before starting.

## 1. What you will build

A command that finds every resolution-5 cell touching the contiguous United States
(CONUS), works out how much of each is land, and saves the result as a table:

```console
$ uv run earth-fingerprints land-cells --countries data/raw/natural_earth/ne_10m_admin_0_countries_lakes.zip --out data/working/grid/conus_res5.parquet
cells          about 32,000
fully land     about 29,000
land area      about 7.7 million km²
saved          data/working/grid/conus_res5.parquet
```

These numbers are estimates, worked out in section 6, and not output. Your program
prints the real ones.

The table has one row per cell:

| Column | Meaning |
|---|---|
| `h3` | Cell ID as a 64-bit integer |
| `cell` | The same ID as text, for people |
| `area_km2` | The cell's own area |
| `land_fraction` | Share of the cell that is land, from just above 0 to 1 |

001c extends this to the world and chooses how much land a cell needs to count. Until
then, every cell with any land is kept, together with its fraction. 001g and 001h use
this table as the cells to summarize elevation into.

## 2. Before you start

**Check that 001a works:** `uv run pytest` passes and
`uv run earth-fingerprints cell --lat 40.7128 --lng -74.0060` prints a cell.

**Download the boundaries** with the Natural Earth command in
[data sources](../../data_sources.md). Then check:

```bash
ls -l data/raw/natural_earth/ne_10m_admin_0_countries_lakes.zip
```

Expect about 5.1 MB.

**Add two packages.** Installed, they and everything they bring take about 300 MB.

```bash
uv add geopandas pyarrow
```

- `geopandas` reads map files into tables with a geometry column. It brings:
  - `shapely`, for shapes and the operations on them;
  - `pyproj`, for coordinate systems and areas on the Earth;
  - `pyogrio`, which reads the file formats;
  - `pandas` and `numpy`.
- `pyarrow` writes Parquet files, described in section 3. It is most of the size. DuckDB
  and Iceberg use it later too.

This lesson was written with geopandas 1.2.1, shapely 2.2.0, pyproj 3.8.0, pandas
3.1.2, and pyarrow 27.0.0.

**Check:**

```bash
uv run python -c "import geopandas, pyarrow; print(geopandas.__version__)"
```

**Create the new files:**

```bash
touch src/earth_fingerprints/land.py tests/test_land.py
```

```text
src/earth_fingerprints/
    grid.py         from 001a
    land.py         new: shapes, areas, land fractions (steps 1-5)
    cli.py          from 001a, plus a second command (step 6)
tests/
    test_grid.py    from 001a
    test_land.py    new (section 6)
data/raw/natural_earth/      downloaded, never changed
data/working/grid/           created by your command
```

## 3. Concepts

### Shapes in longitude, latitude order

A *polygon* is a closed outline: a list of corner points. A *multipolygon* is several of
them treated as one shape, such as a country with islands. A polygon can have *holes*.
In `countries_lakes`, the Great Lakes are holes in the United States.

Shapely is a library of these shapes. It has no idea of the Earth. It treats every point
as `(x, y)` on a flat sheet. Map files store `x` as longitude and `y` as latitude. That
is the opposite of H3, which takes latitude first (001a). When a point goes from H3 to
shapely, the pair must be swapped. Nothing warns you if you forget.

### Area: square degrees mean nothing

Shapely can report an area, but only in square degrees, the units of its flat sheet. A
square of 1° by 1° is about 12,309 km² at the equator and 6,123 km² at latitude 60°.
Lines of longitude get closer together towards the poles. Shapely calls both of these
1.0.

For real areas, `pyproj` measures on the *WGS 84 ellipsoid*, the slightly flattened
sphere that GPS uses. This is a *geodesic* area: measured on the curved surface, with
no flat map in between.

### Land fraction

For each cell:

```text
land_fraction = (area of the cell that is inside the land shape) / (area of the cell)
```

Both areas must be measured **the same way**. H3's `cell_area` measures on a perfect
sphere. pyproj measures on the ellipsoid. For a cell near Reykjavik they differ by 0.6%.
If you divide an ellipsoid area by a sphere area, a cell that is all land comes out at
1.006: more than all of it. So both parts of the fraction come from pyproj. The
`area_km2` column still uses H3's `cell_area`, as in 001a, so every table describes the
grid the same way.

### Which cells touch a shape

H3 can list the cells for a shape in several ways (*containment modes*):

| Mode | A cell is included if |
|---|---|
| `full` | It is entirely inside |
| `center` | Its centre is inside |
| `overlap` | Any part of it is inside |

The coast needs `overlap`. A cell that is 30% land with its centre at sea would be lost
with `center`. `overlap` also returns cells that only touch the edge, with no land in
them. Their fraction is exactly 0 and you drop them.

### Edges are slightly wrong, and that is fine

H3 cell edges are *great-circle arcs*, the shortest paths on a sphere. A shapely polygon
joins its corners with straight lines in longitude and latitude. At resolution 5 the
cell is about 16 km across, and the two kinds of edge differ by a few metres. That is
far below the 1:10 million map scale of Natural Earth, whose coastline is only accurate
to about a kilometre. So these fractions are good to roughly 1%, not 0.001%.

### Parquet

Parquet is a file format for tables. It stores each column's type, so an `int64` ID is
still an `int64` when read back, unlike CSV where everything becomes text. Files are
compressed, and DuckDB, SedonaDB, and Iceberg all read it. Sprint 001 moves to Iceberg
tables in 001j. Until then, Parquet files under `data/working/` are the place for
results.

### Never overwrite a result

The project's [data rule](../../../.rules/pipeline_io.mdc) says a rerun must not
silently replace an earlier result. Your command refuses to write over an existing file.
To make another version, give it a new name, such as `conus_res5_v2.parquet`.

## 4. Worked examples

These use a field in Iceland, made-up islands, and a list of stations, not the United
States. All output is real. Save each one outside the repository, for example as
`/tmp/shapes.py`, and run it with `uv run python /tmp/shapes.py` from the repository
root.

### Example 1: shapes and operations

```python
from shapely.geometry import Point, box

field = box(-22.0, 64.0, -21.0, 64.5)   # min lng, min lat, max lng, max lat
pond = Point(-21.0, 64.2).buffer(0.1)   # a circle on the east edge

print(field.bounds)
print(field.contains(Point(-21.5, 64.2)))
print(field.contains(Point(64.2, -21.5)))

wet = field.intersection(pond)
print(wet.geom_type, round(wet.area / pond.area, 3))

dry = field.difference(pond)
print(round(dry.area + wet.area, 6) == round(field.area, 6))
print(field.area)
```

```text
(-22.0, 64.0, -21.0, 64.5)
True
False
Polygon 0.5
True
0.5
```

- `box(minx, miny, maxx, maxy)` makes a rectangle. With map data, x is longitude.
- `Point(x, y).buffer(r)` makes a circle of radius `r`, in degrees here.
- `.bounds` gives `(minx, miny, maxx, maxy)`.
- `a.contains(b)` is true when `b` lies wholly inside `a`. The second test gives the
  same point with its coordinates swapped, which lands far away.
- `a.intersection(b)` is the shape both cover. Half the pond is in the field.
- `a.difference(b)` is `a` with `b` cut out.
- `field.area` is 0.5 square degrees, which says nothing about km². Example 2 fixes that.

### Example 2: real areas

```python
from pyproj import Geod
from shapely.geometry import box

geod = Geod(ellps="WGS84")

for lat in (0, 30, 60):
    square = box(10, lat, 11, lat + 1)
    area_m2, _ = geod.geometry_area_perimeter(square)
    print(lat, round(area_m2 / 1e6), "km²", square.area, "square degrees")

backwards = box(10, 0, 11, 1, ccw=False)
print(round(geod.geometry_area_perimeter(backwards)[0] / 1e6))
```

```text
0 12309 km² 1.0 square degrees
30 10642 km² 1.0 square degrees
60 6123 km² 1.0 square degrees
-12309
```

- `Geod(ellps="WGS84")` measures on the GPS ellipsoid.
- `geometry_area_perimeter(shape)` returns two numbers, area in m² and perimeter in m.
  `area_m2, _ = ...` keeps the first and ignores the second.
- Divide by `1e6` (1,000,000) to turn m² into km².
- The area is **negative** when the corners run clockwise. `ccw=False` makes such a
  box. Shapes from files and from H3 can run either way, so always take `abs(...)`.
- An empty shape, or a line, has area 0.0.

### Example 3: an H3 cell as a shape

```python
import h3
from pyproj import Geod
from shapely.geometry import Polygon

geod = Geod(ellps="WGS84")
cell = h3.latlng_to_cell(64.1466, -21.9426, 5)

boundary = h3.cell_to_boundary(cell)
print(len(boundary), boundary[0])

wrong = Polygon(boundary)
right = Polygon([(lng, lat) for lat, lng in boundary])
print(wrong.centroid)
print(right.centroid)

ellipsoid = abs(geod.geometry_area_perimeter(right)[0]) / 1e6
sphere = h3.cell_area(cell, unit="km^2")
print(round(ellipsoid, 2), round(sphere, 2), round(ellipsoid / sphere, 4))
```

```text
6 (64.26077193468545, -21.702344960187265)
POINT (64.19782463435729 -21.838466778851565)
POINT (-21.838466778851565 64.19782463435729)
227.72 226.27 1.0064
```

- `h3.cell_to_boundary(cell)` returns the corners as `(lat, lng)` pairs: 6 for a hexagon.
- `Polygon(points)` builds a shape from corners. It joins the last corner to the first
  for you.
- `wrong` passes H3's pairs straight in, so shapely reads latitude as x. Its centre
  shows as `POINT (64.2 -21.8)`, which on a map is in the Indian Ocean. No error is
  raised.
- `[(lng, lat) for lat, lng in boundary]` unpacks each pair and swaps it.
- The last line is the 0.6% from section 3: the ellipsoid area and H3's sphere area of
  the same cell.

### Example 4: cells that cover a shape

```python
import h3
from shapely.geometry import box

area = box(-22.0, 64.0, -21.0, 64.5)
shape = h3.geo_to_h3shape(area)
print(shape)

for mode in ("full", "center", "overlap"):
    cells = h3.h3shape_to_cells_experimental(shape, 5, contain=mode)
    print(mode, len(cells))

full = set(h3.h3shape_to_cells_experimental(shape, 5, contain="full"))
overlap = set(h3.h3shape_to_cells_experimental(shape, 5, contain="overlap"))
print(full <= overlap, len(overlap - full))
```

```text
<LatLngPoly: [4]>
full 6
center 12
overlap 20
True 14
```

- `h3.geo_to_h3shape(shape)` converts a shapely shape, or multipolygon, into H3's own
  shape type. It does the longitude-latitude swap itself.
- `h3.h3shape_to_cells_experimental(shape, resolution, contain=mode)` lists the cells.
  "Experimental" means its name or arguments may change in a later h3 version. If an
  upgrade breaks it, look for the new name in the
  [H3 Python docs](https://uber.github.io/h3-py/api_quick.html).
- `set(...)` holds each item once and supports set maths. `a <= b` asks whether every
  item of `a` is in `b`. `a - b` is what is in `a` and not in `b`. Here 14 cells touch
  the box without lying inside it.

### Example 5: reading a map file

```python
import shutil
from pathlib import Path

import geopandas as gpd
from shapely.geometry import MultiPolygon, box

folder = Path("/tmp/islands")
folder.mkdir(exist_ok=True)

islands = gpd.GeoDataFrame(
    {
        "NAME": ["Northland", "Southland"],
        "geometry": [
            MultiPolygon([box(0, 10, 2, 12), box(5, 10, 6, 11), box(40, 50, 41, 51)]),
            box(0, -12, 3, -10),
        ],
    },
    crs="EPSG:4326",
)
islands.to_file(folder / "islands.shp")
shutil.make_archive("/tmp/islands", "zip", folder)

read = gpd.read_file("/tmp/islands.zip")
print(read.crs, len(read))
print(list(read.columns))

north = read[read["NAME"] == "Northland"]
print(len(north), north.geometry.iloc[0].geom_type)

parts = north.explode(index_parts=False)
print(len(parts))
print(parts.geometry.bounds.round(1).to_string(index=False))

near = parts[parts.geometry.bounds["minx"] < 10]
print(len(near))

outline = near.geometry.union_all()
print(outline.geom_type, outline.area)
```

```text
EPSG:4326 2
['NAME', 'geometry']
1 MultiPolygon
3
 minx  miny  maxx  maxy
  0.0  10.0   2.0  12.0
  5.0  10.0   6.0  11.0
 40.0  50.0  41.0  51.0
2
MultiPolygon 5.0
```

The first part only makes a test file: a country with three islands, one far away, like
Alaska. Natural Earth files are the same kind, a *shapefile* zipped together with its
companion files.

- `gpd.read_file(path)` reads a map file, zipped or not, into a *GeoDataFrame*: a table
  with one row per feature and a `geometry` column.
- `read.crs` is the coordinate system. `EPSG:4326` means longitude and latitude on WGS
  84.
- `read[read["NAME"] == "Northland"]` keeps the rows where the condition is true.
- `.explode(index_parts=False)` gives each part of a multipolygon its own row.
- `.geometry.bounds` is a table of each row's bounds. `bounds["minx"] < 10` is true or
  false per row, and selecting with it drops the far island.
- `.geometry.union_all()` merges what is left into a single shape.

For each part, `parts.geometry.representative_point()` gives a point guaranteed to lie
inside it. `.within(shape)` asks, per row, whether each one lies inside `shape`. Step 3
uses both.

### Example 6: saving a table without overwriting

```python
from pathlib import Path

import pandas as pd


def save(table: pd.DataFrame, path: Path) -> None:
    if path.exists():
        raise FileExistsError(f"{path} already exists; choose a new name")
    path.parent.mkdir(parents=True, exist_ok=True)
    table.to_parquet(path, index=False)


rows = [
    {"station": 590101156118659071, "name": "Reykjavik", "share": 0.75},
    {"station": 601132574533746687, "name": "Nairobi", "share": 1.0},
]
table = pd.DataFrame(rows)
print(table.dtypes.to_string())
print(round(table["share"].sum(), 2), (table["share"] > 0.9).sum())

path = Path("/tmp/stations/run1.parquet")
path.unlink(missing_ok=True)
save(table, path)

back = pd.read_parquet(path)
print(back["station"].dtype, back["station"].iloc[0] == 590101156118659071)

try:
    save(table, path)
except FileExistsError as error:
    print(error)
```

```text
station      int64
name           str
share      float64
1.75 1
int64 True
/tmp/stations/run1.parquet already exists; choose a new name
```

- `pd.DataFrame(rows)` builds a table from a list of dictionaries, one per row.
- `.dtypes` shows each column's type. The IDs are `int64`, so they survive (001a,
  Example 4).
- `table["share"].sum()` adds up a column. `(table["share"] > 0.9).sum()` counts rows
  where the condition holds, because true counts as 1.
- `Path` (from the standard library) is a file path with useful methods:
  - `.exists()` checks whether the file is there;
  - `.parent.mkdir(parents=True, exist_ok=True)` creates the missing folders;
  - `.unlink(missing_ok=True)` deletes the file. It is here only so the example can
    rerun. Your command never deletes anything.
- `to_parquet(path, index=False)` writes the file without pandas' row numbers.
  `pd.read_parquet` reads it back with the same types.

## 5. Build it

Steps 1-5 go in `src/earth_fingerprints/land.py`. Start it with:

```python
"""Land outlines and the share of each H3 cell that is land."""

from pathlib import Path

import geopandas as gpd
import h3
import pandas as pd
import shapely
from pyproj import Geod
from shapely.geometry import Polygon, box
from shapely.geometry.base import BaseGeometry

from earth_fingerprints.grid import DEFAULT_RESOLUTION

GEOD = Geod(ellps="WGS84")

# Contiguous United States: min lng, min lat, max lng, max lat.
CONUS_BOX = box(-125.0, 24.0, -66.0, 50.0)
```

`BaseGeometry` is the type every shapely shape belongs to. Use it in type hints for "any
shape".

### Step 1: a cell as a shape

**Goal:** the land fraction needs each cell as a shapely polygon.

**Where:** `land.py`

```python
def cell_polygon(cell: str) -> Polygon:
    """Return an H3 cell's outline as a shapely polygon in (lng, lat) order."""
```

**How:** get the corners with `h3.cell_to_boundary`, swap each pair, and build a
`Polygon` (Example 3).

**Check:**

```bash
uv run python -c "from earth_fingerprints.land import cell_polygon; print(cell_polygon('857a6e43fffffff').centroid)"
```

Expect about `POINT (36.86 -1.23)`: the Nairobi centre from 001a with longitude first.
If you see `POINT (-1.23 36.86)`, the pairs weren't swapped.

<details><summary>Hint</summary>

`right` in Example 3 is the whole answer.

</details>

### Step 2: area in km²

**Goal:** measure any shape on the ellipsoid, for both parts of the fraction.

**Where:** `land.py`

```python
def geodesic_area_km2(shape: BaseGeometry) -> float:
    """Return a shape's area on the WGS 84 ellipsoid in km², always 0 or more."""
```

**How:** `GEOD.geometry_area_perimeter`, keep the area, make it positive, and convert
to km² (Example 2).

**Check:**

```bash
uv run python -c "from shapely.geometry import box; from earth_fingerprints.land import geodesic_area_km2; print(round(geodesic_area_km2(box(10, 60, 11, 61))), round(geodesic_area_km2(box(10, 0, 11, 1, ccw=False))))"
```

Expect `6123 12309`. A negative second number means `abs` is missing.

<details><summary>Hint</summary>

`abs(GEOD.geometry_area_perimeter(shape)[0]) / 1e6`

</details>

### Step 3: the CONUS outline

**Goal:** one shape for the 48 contiguous states and DC, with the large lakes cut out.

**Where:** `land.py`

```python
def conus_outline(countries: Path) -> BaseGeometry:
    """Return the contiguous United States from a Natural Earth countries file."""
```

**How:**

1. Read the file with `gpd.read_file` (Example 5).
2. Keep the row where `ADM0_A3` is `"USA"`. In this file, `ADM0_A3` is a three-letter
   country code; `ADMIN` and `NAME` hold the full name.
3. If no row is left, raise `ValueError` saying the file has no `USA` row. A wrong file
   should fail here, not much later.
4. Explode the row into its parts: the mainland and each island, Alaska, and Hawaii.
5. Keep the parts whose representative point is within `CONUS_BOX` (end of Example 5).
6. Merge them with `union_all()` and return the result.

The box rule drops Alaska and Hawaii and keeps the Florida Keys and the islands off the
coasts, which lie inside it.

**Check:**

```bash
uv run python -c "from pathlib import Path; from earth_fingerprints.land import conus_outline; s = conus_outline(Path('data/raw/natural_earth/ne_10m_admin_0_countries_lakes.zip')); print(s.geom_type, [round(b, 1) for b in s.bounds])"
```

Expect `MultiPolygon` and bounds near `[-124.7, 24.5, -67.0, 49.4]`. These come from
the country's extreme points: Cape Alava in Washington, the Florida Keys, West Quoddy
Head in Maine, and the Northwest Angle in Minnesota. Natural Earth's coastline is
simplified, so the decimals may differ. A west bound near -180 or a north bound near
71 means Alaska is still in.

<details><summary>Hint 1: the filter</summary>

`parts[parts.geometry.representative_point().within(CONUS_BOX)]`

</details>

<details><summary>Hint 2: nearly all of it</summary>

```python
world = gpd.read_file(countries)
usa = world[world["ADM0_A3"] == "USA"]
if usa.empty:
    raise ValueError(f"{countries} has no row with ADM0_A3 == 'USA'")
parts = usa.explode(index_parts=False)
```

Then filter (Hint 1) and merge.

</details>

### Step 4: the land fraction of one cell

**Goal:** the share of a cell inside the outline, from 0 to 1.

**Where:** `land.py`

```python
def land_fraction(cell: str, land: BaseGeometry) -> float:
    """Return the share of a cell's area that lies inside a land shape."""
```

**How:**

1. Get the cell's polygon (step 1).
2. If `land.contains(polygon)`, return `1.0`. Most cells are wholly inside, and this
   check is far quicker than step 3.
3. Otherwise intersect the polygon with `land` (Example 1).
4. Return the intersection's area divided by the polygon's area, both from step 2.

**Check:** a cell deep in Kansas, then one on the coast at Cape Hatteras.

```bash
uv run python -c "
from pathlib import Path
from earth_fingerprints.grid import cell_at
from earth_fingerprints.land import conus_outline, land_fraction
land = conus_outline(Path('data/raw/natural_earth/ne_10m_admin_0_countries_lakes.zip'))
print(land_fraction(cell_at(38.5, -98.0), land))
print(round(land_fraction(cell_at(35.25, -75.53), land), 2))
"
```

Expect `1.0`, then a number between 0 and 1. Cape Hatteras is a thin strip of sand
between the ocean and a sound, so expect a small value. Check it against a map if it
looks odd. If the Kansas cell shows something like `1.006`, the two areas came from
different methods.

<details><summary>Hint</summary>

```python
polygon = cell_polygon(cell)
if land.contains(polygon):
    return 1.0
inside = polygon.intersection(land)
```

</details>

### Step 5: every cell

**Goal:** the whole table.

**Where:** `land.py`

```python
def land_cells(land: BaseGeometry, resolution: int = DEFAULT_RESOLUTION) -> pd.DataFrame:
    """Return the cells that hold any land, with each cell's land fraction.

    Columns: h3 (int64), cell (str), area_km2, land_fraction. Sorted by h3.
    """
```

**How:**

1. Call `shapely.prepare(land)`. It builds an index inside the shape, so the 30,000-odd
   `contains` checks run much faster. It changes nothing you can see.
2. List the candidate cells with `h3.geo_to_h3shape` and
   `h3.h3shape_to_cells_experimental(..., contain="overlap")` (Example 4).
3. For each candidate, work out its land fraction. Skip it if the fraction is 0.
   Otherwise append a dictionary with the four columns (Example 6). Use
   `h3.str_to_int` for `h3` and `h3.cell_area(cell, unit="km^2")` for `area_km2`, as in
   001a.
4. Build the DataFrame and sort it with `.sort_values("h3", ignore_index=True)`.
   `ignore_index=True` renumbers the rows after sorting.

H3 lists cells in no promised order. Sorting makes reruns give identical files.

Expect this to take somewhere from several seconds to a minute. It is an estimate,
since the code hasn't been run. Shapely 2 can also work on whole arrays of shapes at
once, which would be quicker. A plain loop is easier to check first.

**Check:**

```bash
uv run python -c "
from pathlib import Path
from earth_fingerprints.land import conus_outline, land_cells
cells = land_cells(conus_outline(Path('data/raw/natural_earth/ne_10m_admin_0_countries_lakes.zip')))
print(len(cells), cells['h3'].dtype, cells['land_fraction'].min() > 0, cells['land_fraction'].max())
print(round((cells['area_km2'] * cells['land_fraction']).sum() / 1e6, 2))
"
```

Expect roughly 30,000 to 34,000 rows, `int64 True 1.0`, and a land area around 7.7
(million km²). Section 6 explains these numbers.

<details><summary>Hint 1: the loop</summary>

```python
rows = []
for cell in candidates:
    fraction = land_fraction(cell, land)
    if fraction == 0:
        continue
    rows.append({"h3": h3.str_to_int(cell), "cell": cell, ...})
```

`continue` skips to the next cell.

</details>

<details><summary>Hint 2: an empty result</summary>

If no cell has land, `pd.DataFrame([])` has no columns at all, and `sort_values` fails.
Pass `columns=["h3", "cell", "area_km2", "land_fraction"]` to `pd.DataFrame` so the
columns always exist.

</details>

### Step 6: the command

**Goal:** run it from the terminal and save the table.

**Where:** first `land.py`, then `cli.py`.

```python
def save_table(table: pd.DataFrame, path: Path) -> None:
    """Write a table to a new Parquet file, refusing to replace an existing one."""
```

`save_table` is `save` from Example 6. In `cli.py`, add a second command below `cell`:

```python
@app.command()
def land_cells(
    countries: Annotated[
        Path,
        typer.Option(help="Natural Earth admin-0 countries file", exists=True, dir_okay=False),
    ],
    out: Annotated[Path, typer.Option(help="new Parquet file to write")],
) -> None:
    """Find the land cells of the contiguous United States and save them."""
```

This needs `from pathlib import Path` at the top of `cli.py`, and imports from
`earth_fingerprints.land`. Typer turns the function name `land_cells` into the command
`land-cells`.

- `Path` as the type makes Typer hand you a `Path`, not text.
- `exists=True` makes Typer refuse a missing input file with a clear message.
- `dir_okay=False` refuses a folder.

**There is a name clash.** The command function is called `land_cells`, and so is the
function in `land.py`. Import the module instead of the name, as
`from earth_fingerprints import land`, and call `land.land_cells(...)`.

**How:**

1. Load the outline, then build the table.
2. Inside `try`, call `land.save_table`. On `FileExistsError`, raise
   `typer.BadParameter(str(error), param_hint="--out")`.
3. Print the four lines from section 1:
   - the row count;
   - the count with `land_fraction == 1.0`;
   - the land area, from `area_km2 * land_fraction` summed;
   - the path.

`f"{n:,}"` prints a number with thousands separators.

**Check:**

```bash
uv run earth-fingerprints land-cells --countries data/raw/natural_earth/ne_10m_admin_0_countries_lakes.zip --out data/working/grid/conus_res5.parquet
uv run earth-fingerprints land-cells --countries data/raw/natural_earth/ne_10m_admin_0_countries_lakes.zip --out data/working/grid/conus_res5.parquet
uv run earth-fingerprints cell --lat 40.7128 --lng -74.0060
```

The first writes the file and prints the summary. The second must refuse, naming
`--out`, and leave the file alone. The third shows that 001a's command still works.

## 6. Test it

### Where the expected numbers come from

- **Land area.** The US Census gives the contiguous states 7,663,942 km² of land and
  8,080,464 km² in total, water included
  ([Wikipedia, citing the Census](https://en.wikipedia.org/wiki/Contiguous_United_States)).
  Natural Earth cuts out only large lakes and draws a simplified coast. So your total
  should fall **between those two figures, probably nearer the first**.
- **Cell count.** 8.1 million km², divided by cells of about 250-280 km² at these
  latitudes, gives about 29,000-32,000 cells. Coastal cells that are partly sea add
  some. So expect **roughly 30,000-34,000**. This is an estimate. Your program gives the
  real figure, and that figure goes in the review.
- **Exactly 1.0.** A cell wholly inside returns 1.0 from the `contains` check, not from
  division. That is why the Kansas check prints `1.0` exactly.

### A complete model

Build a land shape from two neighbouring cells. Then you know the answer exactly: those
two cells, each fully land. Their outer neighbours touch the shape only along an edge,
so they come back from `overlap` with fraction 0 and must be dropped.

```python
import h3
import pytest
from shapely.ops import unary_union

from earth_fingerprints.grid import cell_at, neighbours
from earth_fingerprints.land import cell_polygon, land_cells


def test_two_cell_island_gives_exactly_those_cells():
    a = cell_at(40.7128, -74.0060)
    b = neighbours(a)[0]
    island = unary_union([cell_polygon(a), cell_polygon(b)])

    table = land_cells(island)

    assert sorted(table["cell"]) == sorted([a, b])
    assert list(table["land_fraction"]) == [1.0, 1.0]
    assert table["h3"].dtype == "int64"
```

`unary_union` merges a list of shapes into one. Edges shared by the two cells were
checked to give an intersection area of exactly 0.0, with shapely 2.2.0.

### Now write these

Each uses only made-up shapes, so the tests run without the download.

| Test | What to assert | Why you know the answer |
|---|---|---|
| Swap | `cell_polygon(c).centroid.x` is near `h3.cell_to_latlng(c)[1]` | x is longitude |
| Area | `geodesic_area_km2` of a 1° box at the equator is about 12,309, and positive for a clockwise box | Example 2 |
| Area of nothing | `geodesic_area_km2(Polygon())` is 0 | An empty shape has no area |
| Full cell | `land_fraction(c, cell_polygon(c))` is 1.0 | The cell lies inside itself |
| Half cell | For the NYC cell, use a `box` from 1° west of its centre to exactly its centre longitude, and 1° above and below; the fraction is between 0.45 and 0.55 | A hexagon is symmetric through its centre, so any line through the centre cuts it in half |
| No land | `land_fraction` of a cell against a box far away is 0 | Nothing overlaps |
| Bad file | `conus_outline` on a small file with no `USA` row raises `ValueError` | Step 3 |
| Overwrite | `save_table` twice to the same path in `tmp_path` raises `FileExistsError` the second time | Step 6 |

`tmp_path` is a pytest feature: name a test argument `tmp_path` and pytest hands you a
new empty folder as a `Path`. For "Bad file", write a GeoDataFrame with an `ADM0_A3`
column to `tmp_path`, as Example 5 does.

**Run them:** `uv run pytest`. All of 001a's tests should still pass too.

**Make sure tests can fail.** In `cell_polygon`, pass H3's pairs straight to
`Polygon` without swapping them, then run the tests. "Swap" should fail. Other tests
may fail too, depending on where the swapped shapes land. Put the swap back.

Some mistakes these tests won't catch. Divide by `h3.cell_area` instead of the
polygon's geodesic area, and every test still passes: the `contains` shortcut handles
full cells, and 0.6% doesn't push the half cell outside 0.45-0.55. Try it, print one
partial cell's fraction both ways, then undo it. Section 3 is the protection here, not
a test.

## 7. When it goes wrong

### With an error

| What you see | Why | Fix |
|---|---|---|
| `DataSourceError` or `No such file` | Wrong path, or the download is missing | Run from the repository root; check the `ls` in section 2 |
| `KeyError: 'ADM0_A3'` | A different Natural Earth file | Use `ne_10m_admin_0_countries_lakes.zip` |
| `AttributeError: ... has no attribute 'h3shape_to_cells_experimental'` | A different h3 version renamed it | See the note in Example 4 |
| `File ... already exists` | The protection worked | Choose a new `--out` name |
| `TypeError` from `land_cells` in `cli.py` | The command function's name hides the import | `from earth_fingerprints import land`, then `land.land_cells` |

### Without an error

- **Swapped coordinates.** Every cell gets fraction 0, so the table is empty, or the
  outline sits in the wrong place. Step 1's check catches it.
- **Mixed area methods.** Partial cells are off by about 0.5%, and full cells aren't if
  the shortcut handles them. Results look fine.
- **Alaska included.** Thousands more cells and a west bound near -180. Step 3's check
  catches it.
- **`center` instead of `overlap`.** Coastal cells quietly vanish. The land total drops,
  and the count of cells under 0.5 land is too small.
- **Areas in square degrees.** Fractions still look reasonable, because both parts are
  wrong in the same way. They are biased by latitude within a cell, which is small at
  16 km. The `area_km2` column would be nonsense, though.

## 8. Done when

| # | Result | Proof |
|---|---|---|
| 1 | The table is written | The step 6 command prints a summary and the file exists |
| 2 | Numbers are believable | Land area between 7.66 and 8.08 million km²; count roughly 30,000-34,000 |
| 3 | Nothing is overwritten | Rerunning the same command refuses and names `--out` |
| 4 | Both commands work | `cell` from 001a still prints Nairobi |
| 5 | All tests pass, and you saw the experiment in section 6 | `uv run pytest` |
| 6 | You can answer section 9 | In your own words |

Record the real cell count, full-cell count, and land area in the review. 001c needs
them. `data/` stays out of Git. Commit `pyproject.toml`, `uv.lock`, the code, and the
tests.

## 9. Check your understanding

**Why does shapely's `.area` give 0.5 for a box half a degree tall, whatever its
latitude?**

<details><summary>Answer</summary>

Shapely works on a flat sheet in the units it is given, here degrees. It doesn't know a
degree of longitude shrinks towards the poles. Real areas need a measurement on the
Earth's shape, which pyproj gives.

</details>

**Why use `overlap` and then drop fractions of 0, not `center`?**

<details><summary>Answer</summary>

`center` drops coastal cells whose centre is at sea, even with plenty of land. `overlap`
keeps every cell with any land, plus some that only touch the edge. Those have exactly 0
land and are easy to remove.

</details>

**Why must both parts of the fraction use the same area method?**

<details><summary>Answer</summary>

The sphere and the ellipsoid give areas that differ by up to about half a percent. Mixed,
a fully land cell could score above 1, and partial cells would be biased by latitude.

</details>

**The table keeps cells that are 1% land. Is a cell that is 1% land a land cell?**

<details><summary>Answer</summary>

Not decided yet. 001c chooses the threshold, using the fractions this table records.
Keeping them all now means no information is lost before that choice.

</details>

## 10. Scope and choices

- **Why Natural Earth?** It is small, public domain, and has a lakes-cut version.
  OpenStreetMap's land polygons are far more detailed (930 MB). At 16 km cells,
  Natural Earth's kilometre accuracy changes fractions only at the coast.
- **Why geopandas, not DuckDB's spatial extension?** Reading one file and one country
  is what geopandas does most simply. DuckDB and SedonaDB are compared on the bigger
  pixel task in 001g-001i.
- **Why Parquet, not Iceberg?** Iceberg arrives in 001j, once the layer contract
  exists.
- **Assumptions:** the grid is built from today's Natural Earth file. The download
  date is recorded in the review. Inland water smaller than Natural Earth's lakes
  counts as land.
- **Left out:**
  - the land threshold (001c);
  - the 180° line and the rest of the world (001c);
  - Alaska and Hawaii;
  - more detailed coastlines.
- **Decision:** [H3 resolution 5 over land](../../decisions/001-h3-grid-and-land-scope.md).
- **Further reading, not needed here:**
  - [Shapely manual](https://shapely.readthedocs.io/en/stable/manual.html)
  - [geopandas user guide](https://geopandas.org/en/stable/docs/user_guide.html)

**What was run:**
- The worked examples, the shared-edge check under the model test, and the empty-shape
  area, on 2026-12-21. The environment was outside the repository, with h3 4.5.1,
  geopandas 1.2.1, shapely 2.2.0, pyproj 3.8.0, pandas 3.1.2, pyarrow 27.0.0, and
  Python 3.13.18.
- Natural Earth's fields were read from the remote file without saving it: `ADM0_A3` is
  `USA` for the United States.
- Not run: the assignment, its checks, and its tests. Section 6 explains where their
  expected numbers come from.

**Status / next action:** Drafted early. Attempt after 001a is accepted.

## Retrospective (Phase 3 — review)

**Not started.**
