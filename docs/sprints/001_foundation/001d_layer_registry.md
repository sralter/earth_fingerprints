# Lesson 001d — The layer registry

Created: 2026-12-21T00:00:00Z
Last updated: 2026-12-21T00:00:00Z

> **Sprint:** 001 · **Workstream:** [Foundation](README.md) · **Tier:** B
> **Phase:** 1 — assignment · **Branch:** `feature/001-foundation`, merging to `main`

**Requires:** 001a's command line (Typer and pytest set up). Nothing from the grid.
**Blocks:** 001e.
**Owner:** You write all the code, and the first registry entry.

> **Written early,** with the human's approval on 2026-12-21. It doesn't depend on
> 001b or 001c, so it can be done before or after them.

## 1. What you will build

A file that describes every layer the project uses, and code that reads it and refuses
mistakes:

```console
$ uv run earth-fingerprints layers
elevation  terrain  visible  global  Copernicus DEM GLO-90  90 m  5 features
```

```console
$ uv run earth-fingerprints layers --registry /tmp/broken.toml
Usage: earth-fingerprints layers [OPTIONS]
Try 'earth-fingerprints layers --help' for help.
╭─ Error ──────────────────────────────────────────────────────────────────────╮
│ Invalid value for --registry: layer 'elevation': view 'seen' is not one of   │
│ ['visible', 'hidden']; period_end 2010-12-31 is before period_start ...      │
╰──────────────────────────────────────────────────────────────────────────────╯
```

The layout is the target and has not been run. The error box is in the shape Typer
prints (001a, Example 5). Your messages fill it.

**Why the project needs it.** Every layer is downloaded, cut into cells, and compared
with others. The [architecture rule](../../../.rules/architecture.mdc) asks for one
versioned file recording each layer's:

- source, version, and licence;
- units and native resolution;
- time period and aggregation method;
- family, and whether it is hidden or visible.

Without it, those facts end up scattered in code and notebooks, and a question like
"which layers are hidden?" has no single answer. 001e's checker reads this file to
judge layer tables. The app's legends and the layer contribution analysis read it
later.

You will write the first entry, elevation, from facts you check yourself.

## 2. Before you start

**No new packages.** `tomllib` (reads TOML), `enum`, `dataclasses`, and `re` all come
with Python 3.13.

**Create the files:**

```bash
touch layers.toml src/earth_fingerprints/registry.py tests/test_registry.py
```

```text
layers.toml                     new: the registry, at the repository root
src/earth_fingerprints/
    registry.py                 new: reading and checking it (steps 1-4)
    cli.py                      plus a `layers` command (step 5)
tests/
    test_registry.py            new (section 6)
```

The registry sits at the root, beside `pyproject.toml`. It is a small hand-written
file that changes with the project, so Git versions it. It is not data, so it doesn't
go in `data/`.

## 3. Concepts

### A registry

A registry is a list of the things a system knows about, with facts about each, kept
in one place that everything reads. It is like a library catalogue: the books are
elsewhere, and the catalogue tells you what each one is.

Here, each entry is a **layer**: one source turned into one table with several
**features** (columns). The elevation layer may have `elevation_mean`, `elevation_std`
and three percentiles, all in metres.

### The fields

| Field | Meaning | Example for a radar layer |
|---|---|---|
| `title` | Human-readable name | `"Sentinel-1 seasonal backscatter"` |
| `family` | Group used to weight layers equally in the analysis | `radar` |
| `view` | Can a person see this from the ground or in a photo? | `hidden` |
| `extent` | Global, or only some regions | `global` |
| `source` | Who made the data, and the product's name | `"Earth Big Data / JPL global coherence"` |
| `url` | Where it comes from | the AWS registry page |
| `version` | The exact release used | `"v2019"` |
| `license` | Licence name | `"CC BY 4.0"` |
| `native_resolution_m` | Source pixel size in metres, before cells | `1000` |
| `period_start`, `period_end` | When the source was measured | `2019-12-01`, `2020-11-30` |
| `aggregation` | How pixels became cell values | `linear_power_mean` |
| `features` | Each column's name and its units | `vv_db = "dB"` |

Four of these may only take a few fixed values. Typos there would silently create a new
family or view:

- `family`: `terrain`, `radar`, `thermal`, `potential_fields`, `human`, `optical`,
  `microwave`, `lidar`, `ultraviolet`, `hyperspectral`, `vlf`, `gamma`, `built`. These
  match the families in the [project plan](../../project_plan.md).
- `view`: `visible` or `hidden`.
- `extent`: `global` or `regional`. The plan keeps regional layers out of similarity
  scores by default.
- `aggregation`, from the plan's rules for moving data onto the grid:
  - `area_weighted`: fine rasters, summarized with pixel-area weights;
  - `sampled`: coarse rasters sampled at cells;
  - `linear_power_mean`: radar, averaged before converting to dB;
  - `seasonal_stats`: variables that change over time;
  - `vector_summary`: buildings and roads.

### TOML

TOML is a text format for settings. You already use it: `pyproject.toml`.

```toml
# A comment.
[layers.elevation]              # a table: the entry named "elevation"
title = "Elevation"             # text in double quotes
native_resolution_m = 90        # a whole number; 90.0 would be a decimal
period_start = 2011-01-01       # a real date, no quotes
features = { elevation_mean = "m", elevation_std = "m" }   # an inline table
```

- `[layers.elevation]` puts everything below it under `layers` → `elevation`, until
  the next `[...]` line.
- Dates without quotes are read as dates, not text, so they can be compared.
- Declaring the same table twice is an error, so two layers can't share a name.

Python's `tomllib` reads TOML into dictionaries. It can't write it; you edit the file by
hand.

### Check everything and report everything

A checker that stops at the first problem makes you fix, rerun, and fix again. Better:
collect every problem in a list, then raise one error that lists them all. The rule is
the same either way: **a bad registry is never half-accepted.**

Two mistakes deserve their own checks, because nothing else would catch them:

- **Missing fields.** A layer without a licence would stay unnoticed until publishing.
- **Unknown fields.** `licence = ...` (British spelling) next to a missing `license`
  shows up as one missing field and one unknown one, so the typo is easy to spot.

### Feature names become column names

Every feature becomes a table column, and SQL tools in later lessons treat odd names
badly. So names must be *snake_case*: lowercase letters, digits, and underscores,
starting with a letter. `elevation_mean` passes; `Elevation Mean` and `2m_temp` don't.

## 4. Worked examples

These use a register of bird surveys, not layers. They need only the standard library.
Save the TOML file and each program in one folder outside the repository, such as
`/tmp/birds/`. Then run them from that folder: `cd /tmp/birds`, then
`uv run --no-project --python 3.13 python ex1.py`. All output is real.

`birds.toml`:

```toml
# Bird surveys we use.

[surveys.spring_count]
title = "Spring garden count"
habitat = "garden"
units = { robins = "birds per hour", wrens = "birds per hour" }
started = 2019-03-01
ended = 2024-05-31

[surveys.wetland_walk]
title = "Wetland walk"
habitat = "marsh"
units = { herons = "birds" }
started = 2021-04-01
ended = 2020-04-01
spotter = "Sam"
```

The second survey has two mistakes on purpose: it ends before it starts, and `spotter`
is not a known field.

### Example 1: reading TOML

```python
import tomllib
from pathlib import Path

with Path("birds.toml").open("rb") as file:
    data = tomllib.load(file)

print(list(data))
print(list(data["surveys"]))

spring = data["surveys"]["spring_count"]
print(spring["title"])
print(spring["units"])
print(type(spring["started"]).__name__, spring["started"])
print((spring["ended"] - spring["started"]).days)

try:
    tomllib.loads('title = "unclosed')
except tomllib.TOMLDecodeError as error:
    print("TOMLDecodeError:", error)
```

```text
['surveys']
['spring_count', 'wetland_walk']
Spring garden count
{'robins': 'birds per hour', 'wrens': 'birds per hour'}
date 2019-03-01
1918
TOMLDecodeError: Unterminated string (at end of document)
```

- `open("rb")` opens the file as raw bytes, which `tomllib` requires. With `"r"` you get
  `TypeError`.
- `with ... as file:` closes the file when the block ends.
- `tomllib.load` gives nested dictionaries. `[surveys.spring_count]` became
  `data["surveys"]["spring_count"]`.
- The dates are `datetime.date` objects. Subtracting two gives a span with `.days`.
- `tomllib.loads` reads TOML from a string. Broken TOML raises `TOMLDecodeError` with
  the place it broke.

### Example 2: a fixed set of values

```python
from enum import StrEnum


class Habitat(StrEnum):
    GARDEN = "garden"
    MARSH = "marsh"
    WOODLAND = "woodland"


print(Habitat("marsh"), Habitat("marsh") is Habitat.MARSH)
print(Habitat.MARSH == "marsh")
print([h.value for h in Habitat])

try:
    Habitat("swamp")
except ValueError as error:
    print("ValueError:", error)
```

```text
marsh True
True
['garden', 'marsh', 'woodland']
ValueError: 'swamp' is not a valid Habitat
```

- An *enum* is a type with a fixed list of members. `StrEnum` members are also strings,
  so they compare equal to text and print as text.
- `Habitat("marsh")` looks a value up and returns the member. Unknown text raises
  `ValueError`.
- Looping over the class gives each member, and `.value` is its text.

### Example 3: checking an entry and collecting problems

```python
import datetime as dt
import re
from dataclasses import dataclass
from enum import StrEnum


class Habitat(StrEnum):
    GARDEN = "garden"
    MARSH = "marsh"


REQUIRED = {"title", "habitat", "units", "started", "ended"}


@dataclass(frozen=True)
class Survey:
    name: str
    title: str
    habitat: Habitat
    units: dict[str, str]
    started: dt.date
    ended: dt.date


class SurveyError(ValueError):
    """A survey entry breaks the rules."""


def parse_survey(name: str, raw: dict) -> Survey:
    problems = []

    missing = REQUIRED - raw.keys()
    unknown = raw.keys() - REQUIRED
    if missing:
        problems.append(f"missing {sorted(missing)}")
    if unknown:
        problems.append(f"unknown {sorted(unknown)}")

    if "habitat" in raw and raw["habitat"] not in [h.value for h in Habitat]:
        problems.append(f"habitat {raw['habitat']!r} is not one of {[h.value for h in Habitat]}")

    for column in raw.get("units", {}):
        if not re.fullmatch(r"[a-z][a-z0-9_]*", column):
            problems.append(f"column name {column!r} is not snake_case")

    started, ended = raw.get("started"), raw.get("ended")
    if isinstance(started, dt.date) and isinstance(ended, dt.date) and ended < started:
        problems.append(f"ended {ended} is before started {started}")

    if problems:
        raise SurveyError(f"survey {name!r}: " + "; ".join(problems))

    return Survey(name=name, **{**raw, "habitat": Habitat(raw["habitat"])})


good = parse_survey("spring", {
    "title": "Spring garden count", "habitat": "garden",
    "units": {"robins": "birds per hour"},
    "started": dt.date(2019, 3, 1), "ended": dt.date(2024, 5, 31),
})
print(good.habitat is Habitat.GARDEN, good.units)

try:
    parse_survey("wetland", {
        "title": "Wetland walk", "habitat": "swamp", "units": {"Herons": "birds"},
        "started": dt.date(2021, 4, 1), "ended": dt.date(2020, 4, 1), "spotter": "Sam",
    })
except SurveyError as error:
    print(error)
```

```text
True {'robins': 'birds per hour'}
survey 'wetland': unknown ['spotter']; habitat 'swamp' is not one of ['garden', 'marsh']; column name 'Herons' is not snake_case; ended 2020-04-01 is before started 2021-04-01
```

- `class SurveyError(ValueError)` makes a new kind of error. Code can catch
  `SurveyError` precisely. Code that catches `ValueError`, such as your 001a command,
  catches it too.
- `raw.keys()` acts like a set, so `REQUIRED - raw.keys()` gives the required fields not
  present, and `raw.keys() - REQUIRED` the extra ones.
- `raw.get("units", {})` returns `{}` if the key is missing, so the loop doesn't crash
  on an entry that is already reported as missing it.
- `re.fullmatch(pattern, text)` is true only if the whole text matches. `[a-z]` is one
  lowercase letter, `[a-z0-9_]*` any number of those or digits or underscores.
- `!r` in an f-string prints the value with quotes, so an empty or spaced name is
  visible.
- `isinstance(x, dt.date)` checks a type. The date comparison runs only when both are
  real dates. A date written in quotes would be text and is reported elsewhere.
- `"; ".join(problems)` joins the messages into one line.
- `{**raw, "habitat": ...}` copies the dictionary and replaces one value. `**` then
  passes each key as a named argument, so `Survey(name=name, title=..., ...)` is filled
  without typing each field. That works only because unknown keys were already refused.
  Otherwise `Survey` would raise `TypeError` for `spotter`.

## 5. Build it

### Step 1: the registry file

**Goal:** the first real entry, from facts you check.

**Where:** `layers.toml`

Start with a comment saying what the file is, then `[layers.elevation]` and every field
from section 3.

Copy these facts, and check what you can:

- `title = "Elevation"`; `family = "terrain"`; `view = "visible"`; `extent = "global"`.
- `source = "Copernicus DEM GLO-90"`, and `url = "https://registry.opendata.aws/copernicus-dem/"`.
- `version`: the AWS copy doesn't name a release, but each tile's metadata file says
  edition 03, dated 2020-10-27. Write `"edition 03 (2020-10-27), AWS copy"`. To see it,
  open any tile folder's `.xml` file and search for `edition`.
- `license`: the Copernicus DEM licence. It is in every tile folder as
  `INFO/eula_F.pdf`. Read its attribution clause and put the name in `license`.
  [Data sources](../../data_sources.md) gives the way to list one tile folder.
- `native_resolution_m = 90`. Pixels are 3 arcseconds, 0.000833°, about 90 m north to
  south. East to west they narrow towards the poles.
- `period_start`, `period_end`: the DEM is built from TanDEM-X radar collected roughly
  2011-2015. Write `2011-01-01` and `2015-12-31`, and add a TOML comment above them
  saying the dates are approximate.
- `aggregation = "area_weighted"`.
- `features`: `elevation_mean`, `elevation_std`, `elevation_p10`, `elevation_p50`,
  `elevation_p90`, each `"m"`. 001g may change this list, and the registry changes with
  it.

**Check:**

```bash
uv run python -c "import tomllib; print(tomllib.load(open('layers.toml', 'rb'))['layers']['elevation']['period_end'])"
```

Expect `2015-12-31`. A `TOMLDecodeError` names the line to fix.

### Step 2: the types

**Where:** `src/earth_fingerprints/registry.py`

```python
"""The layer registry: what each layer is and where it comes from."""

import datetime as dt
import re
import tomllib
from dataclasses import dataclass
from enum import StrEnum
from pathlib import Path

DEFAULT_REGISTRY = Path("layers.toml")
```

**How:** write four `StrEnum` classes, `Family`, `View`, `Extent`, and `Aggregation`,
with the values in section 3 (Example 2). Then:

```python
@dataclass(frozen=True)
class Layer:
    """One layer of the project, as the registry describes it."""

    name: str
    title: str
    family: Family
    view: View
    extent: Extent
    source: str
    url: str
    version: str
    license: str
    native_resolution_m: float
    period_start: dt.date
    period_end: dt.date
    aggregation: Aggregation
    features: dict[str, str]  # column name -> units


class RegistryError(ValueError):
    """The registry file breaks the rules."""
```

**Check:**

```bash
uv run python -c "from earth_fingerprints.registry import Family, View; print(Family('radar'), [v.value for v in View])"
```

Expect `radar ['visible', 'hidden']`.

### Step 3: check one entry

**Goal:** turn one dictionary into a `Layer`, or raise `RegistryError` listing every
problem.

**Where:** `registry.py`

```python
def parse_layer(name: str, raw: dict) -> Layer:
    """Check one registry entry and return it as a Layer."""
```

**How:** follow `parse_survey` in Example 3. Collect into `problems`:

1. Missing and unknown fields. The required set is every `Layer` field except `name`,
   which comes from the table header.
2. For each of the four enums, a value that isn't one of its members.
3. Text fields (`title`, `source`, `url`, `version`, `license`) that aren't non-empty
   text. `isinstance(x, str) and x.strip()` is true only for non-blank text.
4. `native_resolution_m` that isn't a number above 0. Accept `int` and `float`, but not
   `bool`: in Python, `True` counts as the integer 1.
5. `period_start` or `period_end` that isn't a date, and `period_end` before
   `period_start`.
6. `features` that is empty or not a table, any name not in snake_case, and any units
   that aren't non-empty text.

If `problems` has anything, raise `RegistryError` starting with `layer 'name':`. If not,
build the `Layer`, converting the four enum fields and turning `native_resolution_m`
into a `float`.

**Check:**

```bash
uv run python -c "
import tomllib
from earth_fingerprints.registry import parse_layer
raw = tomllib.load(open('layers.toml', 'rb'))['layers']['elevation']
print(parse_layer('elevation', raw).view)
raw['view'] = 'seen'
raw['licence'] = raw.pop('license')
parse_layer('elevation', raw)
"
```

Expect `visible`, then a traceback ending in `RegistryError` that names the missing
`license`, the unknown `licence`, and `view 'seen'`, all in one message.

<details><summary>Hint 1: enum checks without repeating yourself</summary>

Loop over pairs:

```python
for field, kind in [("family", Family), ("view", View), ("extent", Extent), ("aggregation", Aggregation)]:
    allowed = [member.value for member in kind]
    if field in raw and raw[field] not in allowed:
        problems.append(f"{field} {raw[field]!r} is not one of {allowed}")
```

</details>

<details><summary>Hint 2: a number but not a bool</summary>

`isinstance(x, (int, float)) and not isinstance(x, bool) and x > 0`

</details>

<details><summary>Hint 3: the required set</summary>

`dataclasses.fields(Layer)` lists the fields, each with a `.name`.
`{f.name for f in fields(Layer)} - {"name"}` avoids typing them twice.

</details>

### Step 4: the whole file

**Where:** `registry.py`

```python
def load_registry(path: Path = DEFAULT_REGISTRY) -> dict[str, Layer]:
    """Read and check the registry file. Return its layers by name, sorted."""
```

**How:**

1. Read the file (Example 1). If `tomllib` raises `TOMLDecodeError`, raise
   `RegistryError` with its message and the path. Write `raise ... from error` so the
   original stays attached for debugging.
2. If the top level has anything other than `layers`, or no layer at all, that is a
   problem.
3. For each layer, call `parse_layer` inside `try`. Collect each `RegistryError`'s
   message rather than stopping, so a file with two bad layers reports both.
4. Layer names follow the same snake_case rule as features.
5. If any problem was collected, raise one `RegistryError` joining them with a newline.
6. Return the layers as a dictionary, sorted by name: `dict(sorted(layers.items()))`.

**Check:**

```bash
uv run python -c "from earth_fingerprints.registry import load_registry; print(list(load_registry()))"
```

Expect `['elevation']`.

### Step 5: the command

**Where:** `cli.py`

```python
@app.command()
def layers(
    registry: Annotated[
        Path, typer.Option(help="registry file", exists=True, dir_okay=False)
    ] = DEFAULT_REGISTRY,
) -> None:
    """List the layers in the registry."""
```

The `= DEFAULT_REGISTRY` makes the option optional.

**How:** load the registry inside `try`. On `RegistryError`, raise
`typer.BadParameter(str(error), param_hint="--registry")`. Then print one line per
layer, as in section 1:

- the name, family, view, and extent;
- the source;
- the resolution, formatted with `:g` so 90.0 prints as `90`;
- the number of features.

**Check:**

```bash
uv run earth-fingerprints layers
uv run earth-fingerprints layers --help
```

Then copy `layers.toml` to `/tmp/broken.toml`, set `view = "seen"`, and set
`period_end` before `period_start`. Run with `--registry /tmp/broken.toml`. Expect the
box from section 1, with no traceback.

## 6. Test it

A registry test needs entries you control, so build them in the test, not from
`layers.toml`. The real file gets one test of its own.

**A complete model:**

```python
import datetime as dt

import pytest

from earth_fingerprints.registry import (
    DEFAULT_REGISTRY, RegistryError, View, load_registry, parse_layer,
)


def good_entry() -> dict:
    return {
        "title": "Test layer", "family": "terrain", "view": "visible",
        "extent": "global", "source": "Made up", "url": "https://example.org",
        "version": "1", "license": "CC0", "native_resolution_m": 30,
        "period_start": dt.date(2020, 1, 1), "period_end": dt.date(2020, 12, 31),
        "aggregation": "area_weighted", "features": {"height_mean": "m"},
    }


def test_a_good_entry_becomes_a_layer():
    layer = parse_layer("test", good_entry())

    assert layer.view is View.VISIBLE
    assert layer.native_resolution_m == 30.0
    assert layer.features == {"height_mean": "m"}
```

`good_entry` is a plain function the tests call, not a test. Each test changes one
thing in a fresh copy and expects one problem. You know the answer because you made
exactly one change.

**Now write these:**

| Test | Change to `good_entry()` | Expect |
|---|---|---|
| Missing field | delete `license` | `RegistryError` matching `license` |
| Typo field | rename `license` to `licence` | both names in the message |
| Extra field | add `notes = "x"` | `RegistryError` matching `notes` |
| Bad enum | one test per enum field, with `parametrize` | the field name in the message |
| Backwards dates | `period_end` a year before `period_start` | `before` |
| Not a date | `period_start = "2020-01-01"`, text | `period_start` |
| Bad resolution | `0`, `-5`, `True`, `"90"` | `native_resolution_m` |
| Bad feature names | `"Height Mean"`, `"2m_temp"`, `""` | `snake_case` |
| No features | `{}` | `features` |
| All at once | three changes | all three in one message |
| Real file | none; load `DEFAULT_REGISTRY` | `"elevation"` is present, with view `hidden` or `visible` |

For whole files, write TOML text to `tmp_path` (001b section 6) with
`path.write_text(...)`. Test a duplicate `[layers.x]`, broken TOML, and two bad layers
reported together.

**Run:** `uv run pytest`.

**Make sure a test can fail:** remove the unknown-field check from `parse_layer`.
"Typo field" should fail, because the message no longer mentions `licence`. "Extra
field" should fail differently: nothing is missing, so the entry reaches
`Layer(**raw)`, which raises `TypeError` instead of `RegistryError`. That is the crash
the check exists to prevent. Put it back.

The "Real file" test reads `layers.toml` by a relative path, so run pytest from the
repository root, as everywhere else.

## 7. When it goes wrong

### With an error

| What you see | Why | Fix |
|---|---|---|
| `TypeError: File must be opened in binary mode` | `open(path)` instead of `open(path, "rb")` | Add `"rb"` |
| `TOMLDecodeError: Invalid value` | Text without quotes, such as `view = visible` | Quote text; leave dates and numbers bare |
| `Cannot declare ('layers', 'x') twice` | Two layers share a name | Rename one |
| `TypeError: Layer.__init__() got an unexpected keyword argument` | An unknown field reached `Layer(**raw)` | Check unknown fields first (step 3) |
| `FileNotFoundError` for `layers.toml` | Run from another folder | Run from the repository root |

### Without an error

- **Dates in quotes.** `period_start = "2011-01-01"` is text, and a text comparison would
  still order it correctly, so nothing seems wrong. Your "not a date" check is what
  catches it.
- **`1` vs `1.0`.** TOML keeps whole numbers and decimals apart. Converting to `float`
  in `parse_layer` means code using the layer never has to care.
- **A new family by typo.** Without the enum check, `terain` would quietly become a
  14th family with one layer, and get its own share of the weight.

## 8. Done when

| # | Result | Proof |
|---|---|---|
| 1 | The registry describes elevation from checked facts | `layers.toml` exists; the licence and version came from the tile's own files |
| 2 | The command lists it | `uv run earth-fingerprints layers` |
| 3 | A broken file is refused with every problem at once | The `/tmp/broken.toml` run in step 5 |
| 4 | All tests pass, and you saw one fail | `uv run pytest`, then the experiment in section 6 |
| 5 | You can answer section 9 | In your own words |

Commit `layers.toml` with the code. It is a versioned project file.

## 9. Check your understanding

**Why refuse unknown fields instead of ignoring them?**

<details><summary>Answer</summary>

An unknown field is usually a typo for a known one. Ignored, the real field would just
be missing, or worse, have a default, and nobody would notice.

</details>

**Why does `family` have fixed values when `source` doesn't?**

<details><summary>Answer</summary>

Code groups and weights layers by family, so a new spelling silently creates a new
group. Source is only shown to people. Any text is fine there.

</details>

**Why collect every problem before raising?**

<details><summary>Answer</summary>

So one run shows everything wrong with the file, instead of one problem per run. The
file is still refused as a whole.

</details>

**Elevation's period is approximate. Why record it anyway?**

<details><summary>Answer</summary>

Comparing layers measured years apart matters, for example night lights against
buildings. An approximate period, marked as such, is more useful than none, and the
comment keeps it honest.

</details>

## 10. Scope and choices

- **Why TOML?** It is in the standard library, has real dates, and the project already
  uses it for `pyproject.toml`. YAML would need a package, and has surprising
  conversions: `no` turns into `False`.
- **Why hand-written checks, not pydantic?** Typer already brings `pydantic`, and it
  could do these checks. Writing them once by hand shows exactly what is checked, and
  001e uses the same pattern on tables. Pydantic is a reasonable change later. If you
  use it, add it to `pyproject.toml` directly, not just through Typer.
- **One file for all layers:** the architecture rule asks for it, and Git's history
  then shows when each fact changed.
- **Left out:**
  - checking that `url` answers;
  - checking a layer table against its entry (001e);
  - entries for other layers, which each arrive with their layer;
  - citation text beyond the licence name.
- **Assumptions:** the family list is the plan's on 2026-12-21. New families need an
  edit to the enum and a note in the plan.
- **Further reading, not needed here:**
  - [TOML specification](https://toml.io/en/v1.0.0)
  - [`tomllib`](https://docs.python.org/3/library/tomllib.html)
  - [`enum`](https://docs.python.org/3/library/enum.html)

**What was run:**
- Examples 1-3, on 2026-12-21 with Python 3.13.18 and nothing else installed.
- TOML's rejection of a table declared twice, and its integer and date types.
- Not run: the assignment and its tests. Copernicus edition 03 and its date were read
  from tile `N41_00_W074`'s metadata on 2026-12-21.

**Status / next action:** Drafted early. Attempt after 001a is accepted.

## Retrospective (Phase 3 — review)

**Not started.**
