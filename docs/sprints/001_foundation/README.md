# Sprint 001 — Foundation

Created: 2026-12-17T00:00:28Z
Last updated: 2026-12-21T00:00:00Z

> **Sprint:** 001 · **Parent:** [Project plan](../../project_plan.md), Phase 0 · **Tier:** A
> **Phase:** 1 — assignment · **Status:** 001a ready; 001b and 001d drafted early
> **Branch:** `feature/001-foundation`, merging to `main`

## North star

Put one real layer, elevation, through the whole pipeline: from a public archive to a
checked, versioned table with one row per land cell. Every later layer reuses this path.

References: [architecture rule](../../../.rules/architecture.mdc),
[grid decision](../../decisions/001-h3-grid-and-land-scope.md),
[Iceberg decision](../../decisions/004-iceberg-table-versioning.md), and the
[lesson standard](../../../.rules/task_documents.mdc#what-a-lesson-must-do).

## Why this sprint exists

The repository has a plan and a package stub, with no working code. The sprint is done
when global elevation and roughness are in a validated Iceberg table on the land grid,
and the choice between SedonaDB and DuckDB is recorded.

No AWS resources are used.

**Regional focus (agreed 2026-12-21).** Local downloads cover the contiguous United
States (CONUS) only, within a 50 GB limit, so the work can continue offline. Steps that
need the rest of the world read it from the cloud. Sizes and commands are in
[data sources](../../data_sources.md). The grid, which needs only small boundary files,
still becomes global in 001c.

## Lessons

Only lessons marked `Ready` can be attempted. An `Outline` is written in full once the
results it depends on are accepted.

| ID | You build | Tier | Status |
|---|---|---|---|
| | **The grid** | | |
| [001a](001a_first_h3_cells.md) | Project setup and a command that describes any H3 cell | C | Ready |
| [001b](001b_conus_land_cells.md) | Land cells for the contiguous United States, with the land fraction of each | B | Ready (drafted early) |
| 001c | The global land grid, including the 180° line and leaving out Antarctica | B | Outline |
| | **The layer contract** | | |
| [001d](001d_layer_registry.md) | The layer registry | B | Ready (drafted early) |
| 001e | A checker that rejects bad layer tables | B | Outline |
| | **Elevation for one region** | | |
| 001f | Reading part of a remote elevation file without downloading all of it | B | Outline |
| 001g | Pixels to cells with DuckDB | B | Outline |
| 001h | The same task with SedonaDB | B | Outline |
| 001i | A comparison of the two and a decision record | B | Outline |
| | **Versioned storage** | | |
| 001j | A first Iceberg table, with an exact check of H3 IDs | B | Outline |
| 001k | Snapshots: rerun a step and read the earlier version | C | Outline |
| 001l | A test of moving tables elsewhere and reading them from SedonaDB | B | Outline |
| | **Elevation for the world** | | |
| 001m | Roughness for one region | C | Outline |
| 001n | CONUS in batches that can resume after a failure | B | Outline |
| 001o | The global run and its checks | A | Outline |

## Order

Work from 001a to 001o. These are the hard dependencies:

| Lesson | Needs | Reason |
|---|---|---|
| 001b, 001c | The lesson before | The grid grows from one cell, to a country, to the world |
| 001e | 001d | The checker reads the registry |
| 001g, 001h | 001b, 001f | They need cells and pixels for the same region |
| 001i | 001g, 001h | Both results must exist to compare |
| 001j | 001e, 001i | It stores a checked table made with the chosen tool |
| 001k, 001l | 001j | They need an Iceberg table |
| 001m | 001i | It uses the chosen tool |
| 001n | 001c, 001k, 001m | It needs the full grid, reruns, and both elevation features |
| 001o | 001n | It extends the batches to the world |

Each lesson is reviewed and accepted before one that depends on it begins.

**Exception, approved 2026-12-21:** 001b was written in full before 001a was accepted,
so it could be worked on offline. Recheck it against the accepted 001a before
starting. 001d depends on nothing earlier. 001c waits for 001b's results, because the
land threshold it chooses depends on the fractions 001b measures.

## Decisions made along the way

| Decision | Lesson |
|---|---|
| Local data covers CONUS only, within 50 GB | Agreed 2026-12-21, before 001a |
| Typer for the command line, with `--lat` / `--lng` options | Agreed 2026-12-21, in 001a |
| How much land makes a cell count as land | 001c |
| SedonaDB or DuckDB for pixels to cells (decision record 005) | 001i |
| Whether the Iceberg choice is confirmed | 001l |

## Not in this sprint

Other layers, radar, twin search, the web app, and AWS. The
[project plan](../../project_plan.md) covers these.

## What the labels mean

- **Outline:** an agreed idea only.
- **Ready:** written in full, read through, and its worked examples run. The assignment
  itself has not been built in advance.
- **In review:** the human has finished and checks are being gone through.
- **Accepted:** the human has explicitly accepted the result.

## Known gaps and next action

- Elevation source, access, and download size are checked when 001f is written.
- Downloads are listed in [data sources](../../data_sources.md) and have not been run.
- **Next:** attempt [Lesson 001a](001a_first_h3_cells.md).
