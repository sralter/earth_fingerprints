# 001: H3 resolution 5 over land

Created: 2026-12-16T22:43:08Z
Last updated: 2026-12-16T22:43:08Z

**Status:** Accepted
**Context revision:** `76d48aea7bfd36618d6f8cba0def67d87e26a5c34d47120419b78d390cb3b045`. Adaptations to the project rules were uncommitted.
**Implementation commits:** Pending.

## Context

Every layer is summarized onto one grid. The grid sets the table size, how local a
match between places can be, and how far coarse sources are stretched. Work must fit
on an M2 laptop with 24 GB of RAM, a small AWS budget, and a browser.

## Decision

- Use H3 resolution 5, averaging about 253 km² per cell, or roughly 600,000 land cells.
- Cover land only. Leave Antarctica out of v1 and keep Greenland.
- Count a cell as land above a set land fraction, stored as a column. The first sprint
  chooses the threshold.
- Keep resolution a parameter so finer grids remain possible.

Gravity and soil moisture sources are roughly 10-25 km, close to this cell size, so
little detail is implied that the source lacks.

## Alternatives

- **Resolution 6 (~36 km², ~4 million land cells):** sharper, but coarse layers repeat
  across neighbours and the map would need tiling from the start.
- **Resolution 4 (~1,770 km²):** quicker, but blends cities, mountains, and coast.
- **Land and ocean:** adds the seafloor, but many layers are empty there.

## Assumptions

- Cell counts and source resolutions are estimates until the grid is built and each
  source is checked.
- Antarctica lacks enough layers to compare fairly and would dominate unusual places.

## Invariants

- Every layer table uses the same cell set and resolution.
- Densities use each cell's actual area, because H3 cells vary in size.

## Consequences and risks

Cities and coastlines mix with their surroundings. Results depend on cell size and
placement, so strong claims need a check at another resolution.

## Revisit when

The v1 app works within its limits, or a finding needs finer cells.
