# Earth Fingerprints

Created: 2026-12-16T16:18:39Z
Last updated: 2026-12-16T22:43:08Z

Compare any two places on Earth by what satellites and surveys measure there, including
radar, gravity, magnetics, temperature, elevation, and night lights.

**Status: planned, not built.** The repository holds the plan and a Python package stub.

## What it will do

Each land cell of about 253 km² gets a fingerprint: one row with a column for every
measurement. With those fingerprints, the project will:

- Find twins, distant places that look alike.
- Find the weirdest places.
- Show how much each layer contributes to a match.
- Compare the hidden world, such as gravity and radar, with the visible one.

Results will be explored on a public web map.

## Read more

- [Project plan](docs/project_plan.md): goals, layers, phases, and tools.
- [Decisions](docs/decisions/): the main choices and why they were made.
- [Backlog](docs/sprints/backlog.md): ideas saved for later.
- [Agent instructions](AGENTS.md): how people and coding agents work on this project.

## License

See [LICENSE](LICENSE).
