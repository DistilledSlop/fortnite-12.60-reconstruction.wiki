# Visual progress

The tracked dashboard shows estimated reconstruction effort, not visual fidelity or playable completion. Its current image may change as the repository dashboard is refreshed.

![Effort-weighted progress treemap](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/raw/main/docs/progress.svg)

At snapshot `888d5a72`, Maps and World was estimated at 13.9%; all four runtime milestones were open. [Read the status and evidence limits](Project-Status).

## Map and world workflow

```mermaid
flowchart LR
  P[Supplied 12.60 map packages] --> E[Local extraction and compatibility analysis]
  E --> M[Apollo persistent map and streamed levels]
  E --> T[Converted terrain tile probes]
  M --> R[UE runtime loading and join probes]
  T --> R
  R -. remaining work .-> V[Original world, gameplay and visual fidelity]
```

This is a workflow diagram, not a screenshot or proof of a finished island. Historical probes loaded the Apollo persistent map and converted terrain in limited local scenarios; original streamed levels, full gameplay and visual parity remain unverified. See [Maps and world](Maps-and-world) and the [map compatibility evidence](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/map_compatibility.md).
