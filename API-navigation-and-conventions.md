# API navigation and conventions

This repository reconstructs native classes and behavior; it is not a complete, authoritative API manual for a running game. Start from a class or function in the [behavior manifest](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/888d5a72/porting/behavior/MANIFEST.json), then follow its `inc_path`, signature, confidence and evidence to the source and investigation. A manifest status of `ported` records a source disposition, not proof of a runtime path.

## Reading declarations

The [generator guide](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/888d5a72/porting/gen_native_classes.md) explains the reflection pipeline. A name map identifies class names by reflection block address; parent and type maps resolve inheritance and referenced types. Unresolved references can appear as `TODO_*` in draft output. Generated declarations include Unreal reflection and replication metadata; declarations do not independently supply gameplay behavior.

Property declarations default to reversed reflection-table order, based on comparison with `AActor`; replication statements remain in table order. Parameter order defaults to recorded offset order, corresponding to declaration order, and manifest signatures must match the selected order. See the guide for exceptions and the evidence behind these choices.

## Reading behavior entries

- `exec` entries describe reflected callable bodies; `onrep` entries describe replication notifications.
- `helper` entries describe reconstructed native helper members. A `Native*` name may be a project-assigned descriptive name, not proof of the original source identifier.
- `member_field` entries describe recovered native storage; offsets are evidence about the investigated build, not a portable ABI guarantee.
- RPC implementation, validation, and native event entries have distinct dispatch semantics. Follow the manifest and generator rather than assuming every function is an ordinary direct call.

The [behavior guide](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/888d5a72/porting/behavior/README.md) describes snippet integration. For a specific function, inspect its linked evidence and callers, including whether lifecycle wiring exists. Generator acceptance, build validation and runtime verification are separate claims. Static client API path templates in the [project README](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/888d5a72/porting/README.md) are only a partial view of the server interface.
