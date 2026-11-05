# Maps and world

Maps and world reconstruction spans cooked map compatibility, streaming and terrain, map UI and fog, playsets, and world systems such as wind. These tracks share runtime dependencies but have separate evidence and verification. The [project README](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/888d5a72/porting/README.md) and [map compatibility notes](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/888d5a72/porting/map_compatibility.md) explain the wider asset and loading work.

```mermaid
flowchart TD
  M[Cooked maps and streamed levels] --> L[Compatibility and loading]
  L --> W[World and actors]
  W --> UI[Map and minimap state]
  W --> F[Fog and texture upload]
  W --> P[Playset level state]
  W --> WIND[World manager and wind manager]
```

This is a navigation map, not a claim that all paths are connected or verified in the reconstructed runtime.

## Evidence and boundaries

- Map source recovery includes main-map and minimap visibility operations, capture-location reset, and a playset level-loading query. The README states that build and runtime verification were pending at that source checkpoint.
- Fog source includes team-map array lifetimes, isolated gradient and fast-disk raster paths, and borrowed render-thread texture upload. Mode selection and notification callbacks remain incomplete. The fourth array preserves eight-byte payloads without asserting a semantic entry type. See the [fog raster source](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/tree/888d5a72/porting/behavior/maps_fog_raster_runtime) and README.
- Landscape compatibility work includes a legacy cooked-data reader and streaming/renderer adaptations. Original Linux terrain loading and visual parity remain unverified at the documented checkpoint.
- Apollo has entered play in a partial reconstruction and local client/server probes have joined it. Converted terrain meshes are a proxy; the original streamed levels and original gameplay remain incomplete. See [map compatibility](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/888d5a72/porting/map_compatibility.md).
- The initial global-wind replication callback and a range of wind helpers have source entries. Their existence does not establish a functioning original initializer or tick path; see [[Wind interfaces and lifecycle]].

Progress metrics and screenshots should be read with their capture date, scope, and verification level. This page makes no visual-parity claim from source integration alone.
