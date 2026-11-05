# Assets and materials

The project recovers content from the supplied 12.60 reference for a reconstructed Unreal Engine project. Supplied game files, extraction, engine checkout, generated artifacts and keys are outside Git. An exported file or source-level adapter is not by itself evidence of a correct Linux cook, working runtime content or original visual parity. [Asset pipeline](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/9880716d/porting/asset_pipeline/README.md) · [Material pipeline](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/9880716d/porting/material_pipeline/README.md)

## Mesh export and import preparation

`export_meshes.py` uses a separately built Release Cue4Inspect on loose extracted packages. Its `SM_` discovery is a naming heuristic; exported GLBs contain geometry only. Output and checkpoint are under ignored `porting/generated/asset_pipeline` by default. Each package keeps its full path, and the checkpoint, rather than old unlisted output, identifies authoritative files. For a bounded first batch from the repository root:

```sh
python3 -I porting/asset_pipeline/export_meshes.py --dry-run --batch 5
python3 -I porting/asset_pipeline/export_meshes.py --batch 5
python3 -I porting/asset_pipeline/export_meshes.py --batch 5 --retry-failed
```

Successful jobs are skipped only after checking source and sidecar hashes, tool fingerprints, output hashes and GLB structure. Those checks do not validate all external dependencies or visual correctness. `import_manifest.py` reviews checkpoint inputs and produces original-path import settings; it does not run the editor or verify target assets. The importer requires the matching path patch and has documented collision, LOD and material limitations. Skeletal and animation conversion use separate paths; see the [pipeline instructions](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/9880716d/porting/asset_pipeline/README.md) for prerequisites and exact options.

## Cooked shader recovery

The original materials include cooked shader maps. `shader_archive.py` finds exact library-hash candidates in material bytes and exports selected original wrappers and DXBC; it does not manufacture equivalent material graphs or make DXBC directly render through Linux Vulkan. `translate_dxbc.py` checks wrapper and source identity before translation and publishes only SPIR-V that passes validation, recording tool and file hashes. Consume its receipt rather than assuming every output exists. Compiler success alone does not establish correct semantics, descriptor bindings, uniform values or rendering.

A bounded frontend selection translated 44 original DXBC shaders and passed Vulkan 1.0 validation, but 12 had compiler diagnostics in that checkpoint. Later material-specific experiments establish more than that offline translation for selected owners, not general frontend parity. See [shader recovery and translation](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/9880716d/porting/material_pipeline/README.md).

## Apollo terrain material evidence

The generated preview `M_CommonLandscape` is a different material from the original Apollo landscape material. For D4, surviving original package data identifies the landscape material instance chain, a weightmap and its Gravel, Asphalt, BiomeC and Mud channels. The original master has 32 surviving expression exports across 107 expression slots; its surviving layer blend and function calls do not establish the final blend, roughness, specular or normal outputs. Some original gravel texture references and coordinate scales survive, but their channel meanings and final output remain unproven.

The original D4 material instance retains a cooked shader resource. Both shader maps now decode to their exact boundaries, with 68 records each, including landscape factories and virtual texture shaders. All 136 records match the original shader archive by hash, frequency and uncompressed size. Linux landscape vertex factory and runtime virtual texture bindings still need implementation; runtime loading and visual parity have not been verified. See the [original material evidence](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/behavior/maps_terrain_material_runtime/apollo_d4_original_material_evidence.json).

The landscape ingress bundle now preserves all 136 record occurrences and their pipeline/stage identities while storing 43 unique original shader blobs. It retains both decoded maps, expression graphs and virtual texture metadata. The native reader and Unreal compatibility layer now preserve RVT numeric expressions through Unreal’s existing expression class; the Linux client build passed. VT stacks, original texture-owner binding and landscape rendering remain incomplete. See the [ingress exporter](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/8459e7c4/porting/material_pipeline/export_landscape_ingress.py) and [RVT integration](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/commit/052fd577).

All 43 unique original D4 shaders now translate to validated Vulkan SPIR-V and pass reflection. The translation receipt preserves all 136 occurrences and records 460 explicit descriptor mappings, with no unmatched resource-table entries. These compiler mappings still need live Unreal resource binding and rendering verification. See the [terrain translation helper](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/b5688925/porting/material_pipeline/translate_landscape_ingress.py).

## Runtime ingress and remaining work

The [material ingress record](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/9880716d/porting/material_pipeline/UE_MATERIAL_INGRESS.md) separates historical checkpoints from later work. Selected original owners, including Locker and Donut, have bounded Linux Vulkan probes with shader-map attachment and controlled draws. For Donut, the recorded probe distinguishes the source default texture from the instance override and observes a changed readback; this is not an original-client pixel comparison. Preserve the source owner, inherited shader identity and pinned bundle identities when reproducing these tests.

The current record says all 65 owned frontend resources decode structurally, but texture/property conversion is incomplete and actual root classes encounter the original Paper2D translucent material. Paper2D map decoding and native binding components have source-level progress; provider attachment, value production, render integration and runtime verification remain open. Real widget construction, original pixels and the product milestones are not established by these bounded checkpoints. See [Paper2D and shader recovery status](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/9880716d/porting/material_pipeline/README.md) and [Frontend and account flow](Frontend-and-account-flow).
The VT stack compatibility layer and detached landscape shader-map factory now pass the Linux client build. The factory preserves the regular, XY-offset and fixed-grid landscape variants separately, including pipelines. Original texture ownership, converted output construction and live landscape installation remain incomplete. See the [factory and stack changes](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/commit/d957c627).

