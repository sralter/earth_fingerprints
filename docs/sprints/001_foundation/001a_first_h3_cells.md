# Lesson 001a — Describe any place as an H3 cell

Created: 2026-12-17T00:00:28Z
Last updated: 2026-12-21T00:00:00Z

> **Sprint:** 001 · **Workstream:** [Foundation](README.md) · **Tier:** C
> **Phase:** 1 — assignment · **Branch:** `feature/001-foundation`, merging to `main`

**Requires:** Nothing earlier. **Blocks:** 001b.
**Owner:** You write all the code.

## 1. What you will build

A command that takes a latitude and longitude and describes the grid cell there. For
Nairobi:

```console
$ uv run earth-fingerprints cell --lat -1.2921 --lng 36.8219
cell        857a6e43fffffff
number      601132574533746687
centre      -1.2281, 36.8645
area        277.66 km²
neighbours  6
pentagon    no
```

The values come from running the H3 library directly. The layout is the target for your
program and has not been run.

Every fingerprint in this project belongs to one of these cells. The functions behind
this command are the first piece of the grid, and 001b uses them to cover a country.

`cell` is the name of the command. 001b adds a second command beside it, so the program
uses named commands from the start.

You will write three functions, one small data class, the command, and tests.

## 2. Before you start

Run everything from the repository root.

**Check the branch.** The first line should be `## feature/001-foundation`:

```bash
git status -sb
```

**Add three packages.** Installed, they take about 20 MB.

```bash
uv add h3 typer
uv add --dev pytest
```

- `h3` turns coordinates into cells. The program needs it to run.
- `typer` builds the command line from ordinary Python functions. It brings `rich`
  (coloured terminal output) and `pydantic` (checks input values) with it.
- `pytest` runs tests. `--dev` marks it as needed only while developing.

`uv` records them in `pyproject.toml` and the exact versions in `uv.lock`. This lesson
was written with h3 4.5.1, typer 0.29.5, pytest 9.2.0, and Python 3.13.

**Point the command at a new file.** In `pyproject.toml`, change the script line to:

```toml
[project.scripts]
earth-fingerprints = "earth_fingerprints.cli:app"
```

This means "when someone types `earth-fingerprints`, run `app` in `cli.py`". Then
delete everything in `src/earth_fingerprints/__init__.py` and leave the empty file. It
marks the folder as a Python package.

**Create three empty files:**

```bash
mkdir -p tests
touch src/earth_fingerprints/grid.py src/earth_fingerprints/cli.py tests/test_grid.py
```

You should now have:

```text
pyproject.toml
src/earth_fingerprints/
    __init__.py     empty
    grid.py         facts about cells (steps 1-3)
    cli.py          the command (step 4)
tests/
    test_grid.py    tests (section 6)
```

**Check the setup:**

```bash
uv run python -c "import h3; print(h3.__version__)"
```

Expect `4.5.1` or a later 4.x version.

## 3. Concepts

### A grid of hexagons

H3 covers the globe with numbered cells, almost all hexagons. We use cells because our
sources don't line up: one has 30 m pixels, another 25 km. Summarizing each into the
same cells gives one row per place and lets us compare them.

### Resolution

H3 has 16 sizes, from 0 (largest) to 15 (smallest). Each step up splits a cell into
about seven smaller ones. This project uses **resolution 5**: 2,016,842 cells worldwide,
averaging 252.9 km². That is a square about 16 km on a side.

### Cells are not all the same size

Flattening a sphere into hexagons stretches some of them. At resolution 5, Singapore's
cell is 287 km² and Reykjavik's is 226 km². If you divided a road length by the average
area, Singapore's road density would come out about 14% too high (287 / 252.9 = 1.14).
So we always ask for a cell's own area.

### Twelve pentagons

Hexagons alone cannot close into a ball. A football needs 12 pentagons among its
hexagons, and so does H3, at every resolution. A pentagon has **five** neighbours, not
six. Code that assumes six will be wrong in exactly 12 places.

### Latitude first

Latitude is north-south, from -90 to 90. Longitude is east-west, from -180 to 180.
South and west are negative. H3 takes **latitude, then longitude**. Many other
geospatial tools take x, then y, which is longitude first. Swapping them often raises
no error, because both numbers can still be valid.

### One cell, two spellings

H3 gives each cell an ID such as `83075dfffffffff`. That text is a whole number written
in hexadecimal (base 16). The same cell as an ordinary number is `590101156118659071`.

We show the text to people and store the number in tables, because numbers are smaller
and faster to match. It needs a 64-bit integer. A decimal (`float`) keeps only about 16
digits, so an 18-digit ID stored that way becomes a *different* number.

## 4. Worked examples

These use other places, another resolution, and an unrelated problem, so the assignment
is still yours. All output is real. To try one, save it outside the repository, for
example as `/tmp/points.py`, then run `uv run python /tmp/points.py` from the repository
root.

### Example 1: a point becomes a cell

```python
import h3

station = h3.latlng_to_cell(64.1466, -21.9426, 3)
print(station)
print(type(station))
print(h3.get_resolution(station))

lat, lng = h3.cell_to_latlng(station)
print(round(lat, 4), round(lng, 4))

for resolution in (3, 4, 5):
    print(resolution, h3.latlng_to_cell(64.1466, -21.9426, resolution))
```

```text
83075dfffffffff
<class 'str'>
3
63.9644 -22.5538
3 83075dfffffffff
4 84075ddffffffff
5 85075dd7fffffff
```

- `h3.latlng_to_cell(lat, lng, resolution)` returns the cell containing a point, as
  text.
- `h3.get_resolution(cell)` reads the size back from the ID.
- `h3.cell_to_latlng(cell)` returns the **centre of the cell**, as a pair. It isn't the
  point you started with: 63.96 here, not 64.15. `lat, lng = ...` unpacks the pair.
- The loop shows the ID changing with resolution. The second character is the resolution.

### Example 2: area

```python
import h3

places = {
    "Reykjavik": (64.1466, -21.9426),
    "Nairobi": (-1.2921, 36.8219),
    "Cape Town": (-33.9249, 18.4241),
    "Singapore": (1.3521, 103.8198),
}

for name, (lat, lng) in places.items():
    cell = h3.latlng_to_cell(lat, lng, 5)
    area = h3.cell_area(cell, unit="km^2")
    print(f"{name:<10} {cell} {area:.2f} km²")

print("average", round(h3.average_hexagon_area(5, unit="km^2"), 2))
print("cells worldwide", h3.get_num_cells(5))
```

```text
Reykjavik  85075dd7fffffff 226.27 km²
Nairobi    857a6e43fffffff 277.66 km²
Cape Town  85ad3617fffffff 238.76 km²
Singapore  856520dbfffffff 287.12 km²
average 252.9
cells worldwide 2016842
```

- `h3.cell_area(cell, unit="km^2")` gives this cell's area. The unit is spelled with
  `^`; `"km2"` raises `ValueError: Unknown unit: km2`.
- `h3.average_hexagon_area` gives the average for a resolution. None of the four places
  matches it.
- In the f-string, `{area:.2f}` rounds to two decimals and `{name:<10}` pads the name to
  10 characters so the columns line up.

### Example 3: neighbours

```python
import h3

cell = h3.latlng_to_cell(64.1466, -21.9426, 3)

disk = h3.grid_disk(cell, 1)
print(type(disk), len(disk))
print(cell in disk)

ring = [c for c in disk if c != cell]
print(len(ring))

pentagon = sorted(h3.get_pentagons(3))[0]
print(pentagon, h3.is_pentagon(pentagon), len(h3.grid_disk(pentagon, 1)) - 1)
print(len(h3.get_pentagons(3)))
```

```text
<class 'list'> 7
True
6
830800fffffffff True 5
12
```

- `h3.grid_disk(cell, 1)` returns every cell within one step, **including the cell
  itself**. That is why a hexagon gives 7.
- `[c for c in disk if c != cell]` builds a list without the starting cell, leaving 6.
- `h3.get_pentagons(resolution)` lists the 12 pentagons, and `h3.is_pentagon(cell)`
  tests for one. The pentagon has 5 neighbours.

### Example 4: the two spellings of an ID

```python
import h3

text_id = h3.latlng_to_cell(64.1466, -21.9426, 3)
number_id = h3.str_to_int(text_id)
print(text_id, number_id)
print(h3.int_to_str(number_id) == text_id)

print(number_id < 2**63)
print(int(float(number_id)) == number_id)
```

```text
83075dfffffffff 590101156118659071
True
True
False
```

- `h3.str_to_int` and `h3.int_to_str` convert between text and number without loss.
- `2**63` is the limit of a signed 64-bit integer, the kind most tables use. This ID
  fits.
- The last line passes the ID through a `float` and back. `False` means it was damaged,
  and Python raised no error.

### Example 5: a data class and a command

This one converts temperatures. Your command has the same shape. Save it as
`convert.py`, outside the repository like the others.

```python
from dataclasses import dataclass
from typing import Annotated

import typer

app = typer.Typer()


@dataclass(frozen=True)
class Reading:
    celsius: float
    fahrenheit: float


def convert(celsius: float) -> Reading:
    if celsius < -273.15:
        raise ValueError(f"celsius must be at least -273.15, got {celsius}")
    return Reading(celsius=celsius, fahrenheit=celsius * 9 / 5 + 32)


@app.callback()
def main() -> None:
    """Temperature tools."""


@app.command()
def fahrenheit(
    celsius: Annotated[float, typer.Option(help="temperature in °C")],
) -> None:
    """Convert a temperature to °F."""
    try:
        reading = convert(celsius)
    except ValueError as error:
        raise typer.BadParameter(str(error), param_hint="--celsius")

    print(f"{reading.celsius:.1f} °C is {reading.fahrenheit:.1f} °F")


if __name__ == "__main__":
    app()
```

```console
$ uv run python convert.py fahrenheit --celsius 20
20.0 °C is 68.0 °F
$ uv run python convert.py fahrenheit --celsius -40
-40.0 °C is -40.0 °F
$ uv run python convert.py fahrenheit --celsius -300
Usage: convert.py fahrenheit [OPTIONS]
Try 'convert.py fahrenheit --help' for help.
╭─ Error ──────────────────────────────────────────────────────────────────────╮
│ Invalid value for --celsius: celsius must be at least -273.15, got -300.0    │
╰──────────────────────────────────────────────────────────────────────────────╯
$ uv run python convert.py fahrenheit
Usage: convert.py fahrenheit [OPTIONS]
Try 'convert.py fahrenheit --help' for help.
╭─ Error ──────────────────────────────────────────────────────────────────────╮
│ Missing option '--celsius'.                                                  │
╰──────────────────────────────────────────────────────────────────────────────╯
```

`uv run python convert.py --help` lists the commands, and
`uv run python convert.py fahrenheit --help` lists that command's options. Typer writes
both pages from the docstrings and `help` texts.

- `@dataclass` writes the repetitive parts of a class for you. List the fields and their
  types, then create one with `Reading(celsius=..., fahrenheit=...)` and read
  `reading.celsius`. `frozen=True` stops anyone changing it later.
- `convert` does the work and knows nothing about the terminal, so it is easy to test.
  `raise ValueError(...)` stops it with a message when the input makes no sense.
- `app = typer.Typer()` creates the program. `@app.command()` turns the function below it
  into a command named after the function, here `fahrenheit`.
- `@app.callback()` gives the program itself a description. It also makes Typer always
  expect a command name. Without it, a program with only one command runs that command
  directly, and adding a second command later would change how the first one is typed.
- Each parameter becomes something the user types. Its type hint, `float`, makes Typer
  turn the text into a number, and refuse text that isn't one.
- `Annotated[float, typer.Option(help=...)]` adds details to the type. `typer.Option`
  makes it a named option, typed `--celsius -40`, rather than a bare value. That matters
  for negative numbers: Typer reads a bare `-40` as an unknown option called `-4`, and
  fails.
- An option without a default is required, which is why the last run fails.
- `try` / `except` catches the error. `raise typer.BadParameter(...)` prints a short
  message naming the option and exits instead of showing a long traceback.
  `param_hint` says which option to name.
- `app()` at the end runs the program when the file is run directly.

### Example 6: tests

```python
import pytest

from convert import convert


def test_water_boils_at_212_fahrenheit():
    assert convert(100).fahrenheit == pytest.approx(212)


@pytest.mark.parametrize("too_cold", [-273.16, -1000])
def test_rejects_temperatures_below_absolute_zero(too_cold):
    with pytest.raises(ValueError, match="at least -273.15"):
        convert(too_cold)
```

```text
...                                                                      [100%]
3 passed in 0.01s
```

To try it, save it as `test_convert.py` in the same folder as `convert.py`, then run
`uv run pytest` followed by its path.

- pytest runs every function whose name starts with `test_`. `assert` fails the test
  when its condition is false.
- `pytest.approx` compares decimals with a tiny tolerance, since they are rarely exact.
- `@pytest.mark.parametrize` runs one test once per value, so this file has 3 tests.
- `pytest.raises` passes only if the code inside raises that error. `match` checks the
  message.

## 5. Build it

Steps 1-3 go in `src/earth_fingerprints/grid.py`. Start that file with:

```python
"""Facts about cells in the project's H3 grid."""

from dataclasses import dataclass

import h3

DEFAULT_RESOLUTION = 5
```

### Step 1: find the cell for a point

**Goal:** turn coordinates into a cell ID, and refuse coordinates that can't exist. H3
won't do this for you. Given latitude 95, it returns a cell near latitude 85 on the far
side of the pole, with no error.

**Where:** `grid.py`

```python
def cell_at(lat: float, lng: float, resolution: int = DEFAULT_RESOLUTION) -> str:
    """Return the ID of the H3 cell containing a point, given in degrees."""
```

**How:**

1. If `lat` is not between -90 and 90, raise `ValueError` with a message that names
   latitude and shows the value.
2. Do the same for `lng`, between -180 and 180.
3. Return the result of `h3.latlng_to_cell` (Example 1).

**Check:**

```bash
uv run python -c "from earth_fingerprints.grid import cell_at; print(cell_at(-1.2921, 36.8219))"
```

Expect `857a6e43fffffff`, the Nairobi cell from Example 2. Now change `-1.2921` to `95`.
Expect a traceback whose last line is your `ValueError` message.

<details><summary>Hint 1: checking a range</summary>

Python lets you chain comparisons: `0 <= x <= 10` is true when `x` is from 0 to 10.

</details>

<details><summary>Hint 2: which way round to write it</summary>

Test for "not inside" rather than "below or above". `nan` ("not a number", a common
stand-in for missing data) makes every comparison false. So `x < 0 or x > 10` lets `nan`
through, while `not 0 <= x <= 10` catches it.

</details>

<details><summary>Hint 3: nearly the whole thing</summary>

```python
if not -90 <= lat <= 90:
    raise ValueError(f"latitude must be between -90 and 90, got {lat}")
```

Repeat for longitude, then return the cell.

</details>

### Step 2: list a cell's neighbours

**Goal:** return only the surrounding cells. Later, twin search uses this to ignore
places next door.

**Where:** `grid.py`, below `cell_at`

```python
def neighbours(cell: str) -> list[str]:
    """Return the IDs of the cells that touch a cell, sorted."""
```

**How:**

1. Get every cell within one step using `h3.grid_disk` (Example 3).
2. Leave out `cell` itself.
3. Return the rest in sorted order. `sorted(...)` takes any collection and returns a
   list. H3 doesn't promise an order, and a fixed one makes results repeatable.

**Check:**

```bash
uv run python -c "from earth_fingerprints.grid import neighbours; print(len(neighbours('857a6e43fffffff')), len(neighbours('85080003fffffff')))"
```

Expect `6 5`. The second cell is a pentagon off the coast of Norway. If you see `7 6`, the cell is
still in its own list.

<details><summary>Hint</summary>

Put the list from Example 3 that skips the starting cell inside `sorted(...)`.

</details>

### Step 3: gather the facts

**Goal:** collect everything about a cell in one object, so the command only has to
print it.

**Where:** `grid.py`. Put the class above your functions and the function at the end.

```python
@dataclass(frozen=True)
class CellSummary:
    """Facts about one H3 cell."""

    cell: str              # ID as text
    number: int            # the same ID as a 64-bit integer
    lat: float             # centre latitude, degrees
    lng: float             # centre longitude, degrees
    area_km2: float        # this cell's own area
    neighbour_count: int   # 6, or 5 for a pentagon
    is_pentagon: bool


def describe_cell(cell: str) -> CellSummary:
    """Return the facts about one H3 cell."""
```

**How:**

1. Get the centre and unpack it into `lat` and `lng` (Example 1).
2. Return a `CellSummary`, filling each field by name as Example 5 does with `Reading`.

| Field | Where it comes from |
|---|---|
| `number` | `h3.str_to_int` (Example 4) |
| `area_km2` | `h3.cell_area` (Example 2) |
| `neighbour_count` | the length of your own `neighbours(cell)` |
| `is_pentagon` | `h3.is_pentagon` (Example 3) |

**Check:**

```bash
uv run python -c "from earth_fingerprints.grid import describe_cell; print(describe_cell('85080003fffffff'))"
```

Expect one long line containing these values. The last decimals may differ:

| Field | Value |
|---|---|
| `number` | 599119489002373119 |
| `lat`, `lng` | 64.70000..., 10.53619... |
| `area_km2` | 127.7855... |
| `neighbour_count` | 5 |
| `is_pentagon` | True |

This pentagon is about half the average size, which is why we never assume an area.

<details><summary>Hint</summary>

```python
lat, lng = h3.cell_to_latlng(cell)
return CellSummary(
    cell=cell,
    number=h3.str_to_int(cell),
    # five more fields
)
```

</details>

### Step 4: make the command

**Goal:** run your functions from the terminal.

**Where:** `src/earth_fingerprints/cli.py`

```python
"""Command line for Earth Fingerprints."""

from typing import Annotated

import typer

from earth_fingerprints.grid import cell_at, describe_cell

app = typer.Typer()


@app.callback()
def main() -> None:
    """Earth Fingerprints tools."""


@app.command()
def cell(
    lat: Annotated[float, typer.Option(help="latitude in degrees, -90 to 90")],
    lng: Annotated[float, typer.Option(help="longitude in degrees, -180 to 180")],
) -> None:
    """Describe the H3 cell at a latitude and longitude."""
```

The parameters are given in full because they set what you type. The callback is
copied from Example 5: it keeps `cell` a named command, so 001b can add another.

**How:** follow `fahrenheit` in Example 5.

1. Inside `try`, call `cell_at` with `lat` and `lng`, and keep the ID in a variable.
2. On `ValueError`, raise `typer.BadParameter` with the message. Leave out `param_hint`:
   your message already says whether latitude or longitude was wrong.
3. Call `describe_cell` on the ID.
4. Print the six lines from section 1: the centre with 4 decimals, the area with 2.

Don't name the ID variable `cell`. That is already the name of the function you are
inside, and reusing it makes the code confusing to read.

You don't need the `if __name__ == "__main__":` lines from the example, because
`pyproject.toml` already names `app`.

**Check:**

```bash
uv run earth-fingerprints cell --lat -1.2921 --lng 36.8219
uv run earth-fingerprints cell --lat 95 --lng 10
uv run earth-fingerprints cell --help
```

The first should match section 1. The second should print a usage line, then a box
holding `Invalid value:` and your latitude message, with no traceback. The third lists
`--lat` and `--lng` with your help texts.

<details><summary>Hint 1: lining up the labels</summary>

`{'area':<12}` inside an f-string pads the word to 12 characters. Or type the spaces.

</details>

<details><summary>Hint 2: printing yes or no</summary>

`"yes" if summary.is_pentagon else "no"` gives one word or the other.

</details>

<details><summary>Hint 3: the middle of the command</summary>

```python
try:
    cell_id = cell_at(lat, lng)
except ValueError as error:
    raise typer.BadParameter(str(error))

summary = describe_cell(cell_id)
print(f"area        {summary.area_km2:.2f} km²")
```

</details>

## 6. Test it

Tests go in `tests/test_grid.py`. A useful test compares your code with something you
know independently. Copying your program's output into a test only proves that it still
does whatever it did before.

**A complete model.** The 122 cells at resolution 0 cover the whole Earth, so their
areas must add up to the Earth's surface. Geometry gives that separately: a sphere's
surface is 4πr². With r = 6,371.007 km, the radius of a sphere with the Earth's surface
area, that is about 510,065,600 km².

```python
import math

import h3
import pytest

from earth_fingerprints.grid import cell_at, describe_cell, neighbours


def test_cell_areas_add_up_to_the_earth():
    earth_km2 = 4 * math.pi * 6371.007**2

    total = sum(describe_cell(cell).area_km2 for cell in h3.get_res0_cells())

    assert total == pytest.approx(earth_km2, rel=1e-6)
```

`rel=1e-6` allows a difference of one part in a million, because we rounded the radius.
Calling H3 directly gives a total of 510,065,621.7, which is within that.

**Now write these:**

| Test | What to assert | Why you know the answer |
|---|---|---|
| Resolution | `h3.get_resolution` gives 5 by default, and 3 when you pass 3 | It is what you asked for |
| Centre | `cell_at` on a cell's own centre returns that cell | A centre lies inside its cell |
| Bad latitude | 95, -90.1, and `math.nan` each raise `ValueError` | Latitude stops at 90 |
| Bad longitude | 400 and -180.1 each raise `ValueError` | Longitude stops at 180 |
| Neighbour count | 6 for the Nairobi cell, 5 for `h3.get_pentagons(5)[0]`, and neither lists itself | Geometry of the grid |
| Mutual neighbours | The Nairobi cell is in `neighbours(n)` for each of its neighbours `n` | If A touches B, B touches A |
| Number ID | `h3.int_to_str(number)` gives the original text | Both spell the same cell |

Use `parametrize` for the two bad-value tests, and `match="latitude"` or
`match="longitude"` to check that the message names the right one.

**Run them:**

```bash
uv run pytest
```

With one test function per row, expect `11 passed`: the model, plus 1 + 1 + 3 + 2 + 1 +
1 + 1. Yours may differ if you split them another way.

**Make sure a test can fail.** Remove the latitude check from `cell_at` and run the
tests again. The cases for 95 and -90.1 should fail. The `nan` case should fail too,
because H3's own error doesn't contain the word "latitude". Put the check back.

## 7. When it goes wrong

### With an error

| What you see | Why | Fix |
|---|---|---|
| `ModuleNotFoundError: No module named 'h3'` | Python ran outside the project | Put `uv run` in front, from the repository root |
| `ModuleNotFoundError` or `ImportError` naming `earth_fingerprints.cli` or `app` | `cli.py` is missing or has no `app`, or the script line is mistyped | Compare with section 2 |
| `Unknown unit: km2` | H3 spells it `km^2` | `unit="km^2"` |
| `No such option: -1` | A coordinate was typed without its option name, as in `cell -1.2921 36.8219` | Type `--lat` and `--lng` before the numbers |
| `Missing option '--lng'` (or `'--lat'`) | Only one coordinate was given | Give both |
| `No such option: --lat` | The command name is missing, as in `earth-fingerprints --lat ...` | Put `cell` first |
| `must be real number, not str` | A parameter has no `float` type hint, so it stayed text | Write `Annotated[float, ...]` for both |
| `TypeError` about missing arguments for `CellSummary` | A field wasn't filled in | All seven are required |

### Without an error

These matter more, because nothing tells you.

- **Swapped coordinates.** `cell_at(36.8219, -1.2921)` returns `853820a7fffffff`, a real
  cell off the coast of Spain. The range check can't catch this, as both numbers are
  valid. Name your arguments `lat` and `lng` everywhere, and check a place you know.
- **Average area used for every cell.** Results look reasonable but are off by a
  different amount in each place.
- **The cell counted as its own neighbour.** You get 7 and 6 instead of 6 and 5.
- **IDs turned into decimals.** A table column with gaps may be converted to `float`,
  which damages the IDs as in Example 4. 001j tests for this.

## 8. Done when

| # | Result | Proof |
|---|---|---|
| 1 | The command describes a cell | `uv run earth-fingerprints cell --lat -1.2921 --lng 36.8219` matches section 1 |
| 2 | Impossible coordinates are refused clearly | `uv run earth-fingerprints cell --lat 95 --lng 10` shows your message and no traceback |
| 3 | Pentagons are handled | The neighbour count test passes |
| 4 | All tests pass, and you saw one fail | `uv run pytest`, then the experiment in section 6 |
| 5 | You can answer section 9 | In your own words |

Then tell me it is ready for review. Commit when you're happy with it. `pyproject.toml`
and `uv.lock` both belong in the commit.

## 9. Check your understanding

**Why not use 252.9 km² as the area of every cell?**

<details><summary>Answer</summary>

Cells differ in size. The ones in this lesson run from 128 to 287 km². Anything measured
per km² would be wrong by a different amount in each place, which could create false
twins.

</details>

**`cell_at(95, 10)` raises an error, but H3 alone would return a cell. Why is the error
better?**

<details><summary>Answer</summary>

The input is certainly a mistake. A cell near the pole would look like a valid result and
the mistake would travel into the tables, where it is much harder to find.

</details>

**Your test for the Earth's area passes. What could still be wrong?**

<details><summary>Answer</summary>

It checks areas only, and at resolution 0. It says nothing about finding the right cell
for a point, about neighbours, or about IDs. Each of those has its own test.

</details>

**Why store IDs as integers and not decimals?**

<details><summary>Answer</summary>

A decimal keeps about 16 digits and these IDs have 18. The last digits change, so the ID
points to another cell or to none.

</details>

## 10. Scope and choices

- **Why a command?** It is a quick way to inspect a cell while building later layers.
- **Why Typer?** It builds the command line from type hints and writes the help pages,
  so later commands stay short. The cost is a dependency, plus `rich` and `pydantic`.
  The standard library's `argparse` would also work.
- **Why `--lat` and `--lng`, not two bare values?** Typer reads a bare negative number
  as an option, so every southern or western place would fail. Named options also make
  swapped coordinates harder to type by accident.
- **Why text IDs in functions and numbers in tables?** H3's Python functions use text by
  default, and text is easier to read while debugging.
- **Left out:** deciding what is land (001b), covering the world (001c), and saving
  tables (001j).
- **Decision:** [H3 resolution 5 over land](../../decisions/001-h3-grid-and-land-scope.md).
- **Further reading, not needed here:** [H3 documentation](https://h3geo.org/docs/).

**What was run:** the worked examples and the H3 values quoted in steps and tests, on
2026-12-16 with h3 4.5.1, pytest 9.2.0, and Python 3.13.18 on an Apple M2. Example 5
was rewritten for Typer and rerun on 2026-12-21 with typer 0.29.5, along with Example 6. The
assignment, its setup commands, and its tests were not run.

**Status / next action:** Ready to attempt.

## Retrospective (Phase 3 — review)

**Not started.**
