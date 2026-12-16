# 003: Static web app and a $5 monthly AWS limit

Created: 2026-12-16T22:43:08Z
Last updated: 2026-12-16T22:43:08Z

**Status:** Accepted
**Context revision:** `76d48aea7bfd36618d6f8cba0def67d87e26a5c34d47120419b78d390cb3b045`. Adaptations to the project rules were uncommitted.
**Implementation commits:** Pending.

## Context

The map should be a public portfolio link. AWS experience is a goal, but the bill must
stay under $5 a month.

## Decision

**App**

- Static files only: deck.gl over MapLibre on a flat map, with no server.
- Cell features load as compact Parquet. Twin search runs in the browser.
- A small self-hosted PMTiles file supplies the basemap.
- Buildings and roads stream from Overture's hosted PMTiles as an optional detail layer.

**AWS**

- Use `us-west-2`, where the Sentinel-1 mosaic and Overture are hosted.
- Store only derived tables, small Zarr stores, PMTiles, and app files, under 50 GB.
- Run short spot jobs that shut themselves down. Avoid always-on services, NAT gateways,
  and managed clusters.
- Create budget alerts at $1, $3, and $5 before any other resource.
- Estimate cost before using a requester-pays source.

## Evidence

Checked on 2026-12-16 against Overture release `2026-12-16.0`. Partial reads returned
`206` with cross-origin access open to any site.

| Files | Size |
|---|---|
| Buildings PMTiles | 181 GB |
| Transportation PMTiles | 135 GB |
| Buildings GeoParquet (512 files) | 278 GB |

Three releases were available. Loading these tiles in a real map was not tested.

## Alternatives

- **Python app (lonboard, marimo):** quicker, but harder to share. Used for exploration.
- **Web app with an API:** handles heavier queries, but needs hosting and upkeep.
- **Own copy of Overture:** independent, but breaks the storage limit.

## Assumptions

- About 600,000 cells by a few dozen features can be searched on a phone. The first app
  sprint tests this.
- AWS prices are checked in the AWS sprint; none were verified here.

## Invariants

- The app works when Overture's tiles are unavailable.
- The pipeline can run without AWS.
- Dates are shown for both the streamed tiles and the computed columns, since they can
  come from different releases.

## Consequences and risks

- Overture [advises against](https://docs.overturemaps.org/examples/overture-tiles/)
  using its tiles as a production basemap, and may change or restrict them.
- Global building and road columns still need one full pass over the source, tested on
  one region first.
- Budget alerts warn but do not stop spending.
- Overture's license terms must be checked before publishing.

## Revisit when

Browser search is too slow, costs approach the limit, or Overture's access changes.
