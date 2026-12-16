# 002: Separate observed, filled, and modeled tables

Created: 2026-12-16T22:43:08Z
Last updated: 2026-12-16T22:43:08Z

**Status:** Accepted
**Context revision:** `76d48aea7bfd36618d6f8cba0def67d87e26a5c34d47120419b78d390cb3b045`. Adaptations to the project rules were uncommitted.
**Implementation commits:** Pending.

## Context

Layers have different coverage and resolution. Filling gaps makes comparisons more
complete, but can create similarity that was never measured.

## Decision

Keep three wide tables with the same cells and feature columns:

| Table | Gaps |
|---|---|
| `observed` | Stay empty |
| `filled` | Interpolated from neighbouring cells |
| `modeled` | Predicted by a neural network from the cell's other layers and its neighbours |

- `filled` and `modeled` flag each value that was not observed. `modeled` also records
  its model version and an uncertainty estimate.
- Both methods take the same test: hide known cells in spatial blocks, fill them, and
  measure error per layer.
- Gradient boosting is a further baseline. A masked autoencoder in PyTorch is the
  intended model, and is reported honestly if it does not beat the baselines.

## Alternatives

- **Observed only:** most honest, but gives up the comparison of methods.
- **One table with filled values:** simpler, but hides which values are real.
- **Predicting finer detail for coarse layers:** deferred to the
  [backlog](../sprints/backlog.md).

## Assumptions

Nearby cells and other layers carry enough information to predict some gaps. This may
fail for layers such as magnetics.

## Invariants

- `observed` is never overwritten or given invented values.
- Layer contribution and hidden-versus-visible analysis use `observed` only. The model
  predicts hidden layers from visible ones, so its output would build in the answer.
- Test cells are hidden in spatial blocks, not at random, because neighbours give
  random cells away.

## Consequences and risks

Three tables cost more storage and explanation. Every view must state which it shows.

## Revisit when

One method adds nothing over the others, or uncertainty estimates prove unreliable.
