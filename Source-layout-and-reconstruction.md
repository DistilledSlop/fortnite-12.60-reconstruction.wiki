# Source layout and reconstruction

The goal is a reconstructed UE project and local server that reproduce the supplied Fortnite 12.60 client, with login, lobby, matchmaking and a match verified end to end. The Windows client is an analysis oracle; the repository tracks porting code and notes, while the supplied client and separate Unreal Engine checkout remain outside Git. See the [project README](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/888d5a72/porting/README.md).

## Where to start

- [Current handoff](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/888d5a72/porting/HANDOFF.md): current checkpoint and operational constraints. Historical counts in older notes should not be interpreted as current totals.
- [Native generator guide](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/888d5a72/porting/gen_native_classes.md): reflection inputs, generation options, ordering and limits.
- [Behavior manifest](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/888d5a72/porting/behavior/MANIFEST.json) and [behavior guide](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/888d5a72/porting/behavior/README.md): source snippets, evidence and splice rules. The guide includes historical checkpoint counts.
- [Map compatibility](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/888d5a72/porting/map_compatibility.md) and [asset compatibility](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/888d5a72/porting/asset_compatibility.md): investigations and limitations of cooked content.

## Reconstruction flow

```mermaid
flowchart LR
  A[Original client and cooked assets] --> B[Reflection and binary evidence]
  B --> C[Name, parent and type maps]
  C --> D[Native class generator]
  B --> E[Reviewed behavior snippets]
  E --> D
  D --> F[Generated C++ and splice reports]
  F --> G[Build and focused runtime probes]
  G --> H[End-to-end acceptance gates]
```

Reflection supplies declarations and metadata, while hand-ported `.inc` bodies express recovered behavior. A successful generation or accepted splice establishes a source integration checkpoint; it does not by itself establish compilation, runtime execution, or visual fidelity. Generated and decompiled evidence may be ignored or external, so a source link can point to an evidence summary rather than the underlying capture.

The README records focused successes such as loading selected cooked content and a local join on a reconstructed map. Those probes do not establish original Fortnite gameplay or a complete world. Consult the current handoff and progress dashboard for the newest checkpoint, rather than extrapolating from these examples.

## Related project and tooling

The research checkout at `/opt/fortnite/Fortnite14Research` comes from upstream [FNGameProj](https://github.com/FortniteModdingHub/FNGameProj), a 14.30 modding project inspected at commit `e811487c`. This checkout is reference material; the main reconstruction remains `/opt/fortnite/FortniteClient-12.60-CL-13477524`. Its README credits UE4SS UHT dumping and UE4GameProjectGenerator. It provides useful module, plugin, reflected-signature, and configuration examples. The inspected wind, structural support, frontend, and CommonUI methods are mostly empty or return default values, so they are not recovered implementations to transplant into the 12.60 project. Its engine association is a local GUID; the README does not establish an exact matching engine revision.

| Tool | Potential use here | Boundary |
|---|---|---|
| [UE4SS UHT dumper](https://github.com/UE4SS-RE/RE-UE4SS/blob/main/docs/guides/generating-uht-compatible-headers.md) | Independently compare reflected declarations and selected defaults from a compatible 12.60 runtime. | UE4.25+ support is documented; compatibility with this customized Fortnite shipping build needs verification. No native behavior recovery. |
| [UE4GameProjectGenerator](https://github.com/Buckminsterfullerene02/UE4GameProjectGenerator) | Compare project, module, and plugin scaffolding with the existing generator. | Generated class scaffolding does not restore function implementations or make cooked assets editable. |
| [UEAssetToolkit-Fixes](https://github.com/Buckminsterfullerene02/UEAssetToolkit-Fixes) | Investigate asset dumping and editor asset generation as a complement to mesh/material recovery. | Engine, game, and asset-type compatibility is unverified; the author documents substantial manual work. |

Use 14.30 declarations and configuration as leads. Confirm layouts, defaults, and behavior against the supplied 12.60 reference before adopting them. The research checkout’s included content is not evidence that the original maps or frontend are fully reconstructed.
