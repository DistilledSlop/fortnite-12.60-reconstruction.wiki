# Recovered source and API index

Use this index to navigate evidence and implementation. A reflected declaration, a recovered snippet, a successful build and a verified runtime behavior are distinct levels of evidence.

| Area | Starting point | What it covers |
|---|---|---|
| Native classes | [Native project](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/tree/main/porting/native), [class coverage](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/native_class_coverage.md) | Generated UE classes and structural coverage. |
| Recovered behavior | [Behavior directory](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/tree/main/porting/behavior), [decompilation notes](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/decompilation_notes.md) | C++ re-expressions, manifests and per-batch evidence. Historical README counts may be stale. |
| Frontend | [Frontend evidence](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/tree/main/porting/frontend) | CommonUI, widget behavior and probes. |
| Backend API | [Service implementation](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/tree/main/porting/server), [endpoint evidence](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server/EVIDENCE.md), [surface notes](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_surface.md) | Local routes and evidence labels; static scans are a partial view of the original interface. |
| Networking | [Protocol notes](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/original_client_net_protocol.md), [server authority](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_authority_inventory.md) | Original-client networking observations and authority inventory. |
| World and content | [Map compatibility](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/map_compatibility.md), [streamed levels](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/streamed_levels_inventory.md), [materials](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/tree/main/porting/material_pipeline) | Map loading, content conversion and rendering evidence. |

The local backend can enumerate its route and MCP command tables with `python3 -I porting/server/backend.py --routes` and `--commands`. See each route's evidence label before assuming original-client parity.

## Guides

- [Source layout and reconstruction](Source-layout-and-reconstruction)
- [API navigation and conventions](API-navigation-and-conventions)
- [Maps and world](Maps-and-world)
- [Wind interfaces and lifecycle](Wind-interfaces-and-lifecycle)
- [Documentation](Documentation-Index)
- [Backend and local services](Backend-and-local-services)
- [Frontend and account flow](Frontend-and-account-flow)
- [Assets and materials](Assets-and-materials)
