# 004: Version processed tables with Iceberg

Created: 2026-12-16T22:43:08Z
Last updated: 2026-12-16T22:43:08Z

**Status:** Accepted, to be confirmed by the Phase 0 trial
**Context revision:** `76d48aea7bfd36618d6f8cba0def67d87e26a5c34d47120419b78d390cb3b045`. Adaptations to the project rules were uncommitted.
**Implementation commits:** Pending.

## Context

Datasets arrive over time and processing steps are rerun. Earlier states must stay
recoverable, and each published map should trace to exact data.

## Decision

- Store layer tables and the three wide tables as Iceberg tables. Each addition or
  rerun creates a snapshot.
- Write with PyIceberg using its local
  [SQLite catalog](https://py.iceberg.apache.org/). Read with DuckDB.
- Keep raw rasters and Zarr stores as ordinary versioned files.
- Export plain Parquet from a recorded snapshot for the web app.

## Alternatives

- **Parquet in versioned folders:** simplest and the fallback, but version tracking is
  manual.
- **Managed AWS catalog:** closer to production use, but adds cost and setup.

Learning Iceberg is part of the reason for this choice; the data size alone does not
require it.

## Assumptions

From documentation and secondary sources, not yet run here:

- The SQLite catalog suits one writer on one machine. It is not advised for production.
- DuckDB can read these tables through their metadata path.

The Phase 0 trial must settle:

- Whether H3 IDs round-trip exactly. They are 64-bit integers.
- How tables move to S3, since the metadata stores full file paths.
- Whether SedonaDB can read them.

## Invariants

- Snapshots are not expired without agreement.
- Each export records its source snapshot.

## Consequences and risks

Retained snapshots use disk space. Reads and writes go through different tools, which
may support different Iceberg features.

## Revisit when

The trial fails, or a second writer is needed. Using time travel as a feature is in the
[backlog](../sprints/backlog.md).
