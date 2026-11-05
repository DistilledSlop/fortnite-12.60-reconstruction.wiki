# Wind interfaces and lifecycle

Wind source recovery centers on `AFortWindManager`, `AFortWorldManager`, wind impulse structs and building responders. The [canonical behavior manifest](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/888d5a72/porting/behavior/MANIFEST.json) identifies the integrated entries and their individual snippet paths. These are source-level reconstructions: build, runtime, and visual verification must be established separately.

## Interfaces and recovered helpers

| Area | Representative entries | Purpose and boundary |
| --- | --- | --- |
| Global state | `OnRep_InitialGlobalWind`, `NativeSetGlobalWind`, `GetGlobalWindIntensityAndDirection`, `GetWindManager` | Replication callback restores global wind state; queries expose intensity/direction and resolve the manager via game state. See [global wind source](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/tree/888d5a72/porting/behavior/maps_wind_runtime) and [queries](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/tree/888d5a72/porting/behavior/maps_wind_queries_runtime). |
| Impulses | `AddWindImpulse`, `SetWindImpulse`, `RemoveWindImpulse`, `HasWindImpulse`, make/break functions | Radius and cylinder data, handles and mutations; exact signatures and struct types are in the manifest. See [impulse source](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/tree/888d5a72/porting/behavior/maps_wind_impulse_runtime) and [mutation evidence](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/888d5a72/porting/behavior/maps_wind_radius_mutation_runtime/evidence.md). |
| Responders | `NativeBuildWindResponder`, `NativeRegisterWindResponder`, `NativeDiscoverWindResponders` | Building construction, registration and discovery have source entries. The [registration evidence](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/888d5a72/porting/behavior/maps_wind_registration_runtime/evidence.md) records bounds, spatial storage and discovery behavior. |
| Materials and proximity | `NativeGetOrCreateMID`, `NativeSetupAnimatingMaterials`, `NativeRefreshNearbyCache` | Helpers recover portions of material setup and nearby responder processing; inspect their individual evidence before asserting a complete update path. |
| Delta and audio | `NativeAdvanceWindDelta`, `NativeStartQueuedWindDelta`, `NativeUpdateWindAudio` | Queue matching and event dispatch are described in [queue evidence](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/888d5a72/porting/behavior/maps_wind_delta_queue_runtime/evidence.md); [audio source](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/888d5a72/porting/behavior/maps_wind_audio_implementation_runtime/AFortWindManager_NativeUpdateWindAudio.inc) provides the recovered helper. |

## Lifecycle status

The global-wind callback is a recovered replication entry point. Discovery scans active `BuildingSMActor` instances under the wind and dedicated-server gates and registers responders requiring wind material parameters. The queue helper matches queued deltas to cylinder handles and dispatches a Blueprint event; unmatched entries are removed with swap semantics, so queue order is not preserved. These descriptions are evidence about individual bodies, not a guarantee that the original execution chain runs end to end.

The [registration evidence](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/888d5a72/porting/behavior/maps_wind_registration_runtime/evidence.md) explicitly says the original initializer and `TickActor` override have not been installed. Source recovery alone carries no runtime or visual milestone credit. The audio helper also requires build and runtime validation. Check the latest handoff and reports before making a newer claim.

## Sampling and updates

`NativeSampleWind(float DeltaSeconds)` is now integrated as a concrete source helper. It updates responder materials, radius impulses, and cylinder-delta lifecycles. `NativeUpdateWindAudio(float DeltaSeconds)` selects and fades responder audio independently. These helpers have not yet been connected to the complete original initialization and `TickActor` chain.

```mermaid
flowchart TD
    Global[Global wind vector] --> Sample[Sample at responder actor location]
    Radius[Radius impulses] --> Sample
    Cylinder[Cylinders and active delta] --> Sample
    Sample --> Normalize[Direction and clamped speed]
    Normalize --> Materials[Curve-driven material parameters]
    Cache[Nearby responder cache] --> Audio[Nearest eligible audio responder]
    Audio --> Fade[Audio component fades and pooling]
```

| API | Input and effect |
|---|---|
| `NativeSampleWind(float DeltaSeconds)` | Advances sampling and impulse state; returns early when wind is disabled, destroys the manager on a dedicated server, and reports a missing world. |
| `NativeRefreshNearbyCache(const FVector& ViewerPosition)` | Queries the manager's quadtree and rebuilds update/audio index caches after sufficient movement. |
| `NativeUpdateWindAudio(float DeltaSeconds)` | Selects the closest eligible cached responder by bounds distance; creates or reuses components, dispatches transitions, and changes volumes. |
| `NativeStartQueuedWindDelta()` | Removes unmatched queued entries; marks the first matching cylinder as changing and dispatches its creation event. |
| `NativeBuildWindSectionBoxes(const FFortWindImpulseCylinderDelta&, TArray<FBox>&)` | Appends outer-box strips around an inner XY section; preserves the original overlapping corners and box validity. |

### Data and ownership

- `FFortWindImpulseRadius` stores position, desired/current radius and magnitude, blend state, world bounds, and a handle. Sampling adds radial falloff at each responder location.
- `FFortWindImpulseCylinder` stores inner/outer radii, position, direction, magnitude, bounds, a handle, and changing/pending flags. The active delta selects previous, transitioning, or desired magnitude by radial section.
- `FFortWindResponder` stores the building actor, curves, sound, materials, parameter indices, bounds, effective distance, and last sampled wind speed. The manager owns responder arrays and the `TQuadTree<int32,16>` that indexes them.
- The default native update budget is 256 responders when impulses are enabled. The nearby index cursor advances across calls.
- Impulse handle default construction consumes a shared identifier, including the temporary cylinder constructed during each sampling update. Event parameter construction also has identifier side effects.

### Blueprint events

`OnWindAudioBecameActive(UAudioComponent*)` and `OnWindAudioBecameInactive(UAudioComponent*)` report audio transitions. `OnWindImpulseCylinderCreation(const FFortWindImpulseCylinder&, const FFortWindImpulseCylinderDelta&)`, `OnWindImpulseCylinderDeath(const FFortWindImpulseCylinder&)`, and `OnWindImpulseCylinderDeltaComplete(const FFortWindImpulseCylinder&)` expose cylinder lifecycle changes. Their declarations preserve the recovered reflection parameter layouts.

Callbacks may mutate responder and impulse state. The recovered implementations preserve callback order, subsequent lookups, swap removal, and component ownership changes.

[Sampling implementation](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/6ea581eb/porting/behavior/maps_wind_sampling_implementation_runtime/AFortWindManager_NativeSampleWind.inc) · [Sampling evidence](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/6ea581eb/porting/behavior/maps_wind_sampling_implementation_runtime/evidence.md)
