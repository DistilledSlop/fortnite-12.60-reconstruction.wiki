# Server-first progress: original Wine client

This page tracks the work needed for the **original 12.60 client under Wine** to play against the reconstructed local backend and dedicated server. The client supplies its own UI, rendering and audio. The reconstructed server must still implement the network protocol, replicated state, authoritative gameplay and required world data. This is a separate scope from rebuilding the client.

**Current result:** the original client has reached local sign-in and the Battle Royale locker in a diagnostic run, using in-memory launcher/security patches. A reconstructed Linux client and server have completed a headless Apollo join. **An original Wine-client join to the reconstructed game server and a playable match have not been verified.** Neither result proves the other. See [backend evidence](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server/README.md) and [the 3,058-body checkpoint](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/progress/native-checkpoint-3058.json).

## Native-function source status

The table is a snapshot of `porting/server_scope/functions.jsonl` and its associated recovery queue, not a measurement of a working server. The classifier matches reflected functions to entries marked `ported` in the behavior manifest; that is **source status**, not proof that each body is complete, built, correct for a dedicated server, or exercised by the original client. The classification and manifest snapshot may become stale as source changes. Function counts are not equal units of effort.

| Static classification / recovery state | Functions | Manifest marked ported | Remaining in snapshot |
|---|---:|---:|---:|
| Proven, strong or likely server relevance | 1,681 | 571 | 1,110 |
| Conservatively required, including 5,541 unresolved | 7,222 | 3,055 | 4,167 |
| All reflected natives in the classifier | 14,391 | 4,400 | 9,991 |

The 1,681 group is a useful **high-evidence subset**, not a definitive server requirement or completion percentage. Blueprint import/closure evidence can over-count client-only branches, while pruning and unknown native dispatch can miss server needs. The 5,541 unresolved functions are not proven required or unnecessary. The classifier's 4,400 is manifest-only; the main dashboard uses a broader source accounting method and its counts are not directly interchangeable. See [classification method and limitations](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/tree/main/porting/server_scope).

Of the 1,110 remaining high-evidence functions, the recovery queue set aside 308 using battle-royale name heuristics and targeted the other 802. There are **435 draft `.inc` files** for that target, leaving 367 without such a draft. These are proposals, not integrated manifest bodies; some explicitly contain unresolved helpers, stripped behavior or packed calls. A file's presence does not establish a completed function. The 308 excluded by name remain in the 1,110 above; they have not been proven unnecessary. The useful recovery notes and individual evidence are in [the local recovery inventory](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/tree/main/porting/server_scope/local_model).

The last recorded Linux build checkpoint covers 3,058 recovered **bodies** and a headless join between reconstructed Linux peers. It is a different measurement from the reflected-function counts above. Later source and all 435 proposals must not be credited as built or validated by that checkpoint. The current original-client network join remains open.

## Server-first treemap

![Server-first treemap](server-first-treemap-v4.svg)

The treemap filters client-only leaves from the existing effort model. The native-functions tile uses **571 manifest-marked functions out of the 1,681 high-evidence subset**; draft files are unfilled, and the 308 name-based cuts are still included. Other tiles retain the full-project model's mixed evidence and manual effort estimates. The overall figure is a rough weighted accounting view, **not a percentage of a playable server**; in particular, unknown native functions, server-only behavior absent from the client, protocol compatibility, server-world requirements and unequal function complexity limit its accuracy. The model retains full terrain and mesh weights even where a headless server only needs some data.

The retained categories are Wine launch/security, asset and server-world data, gameplay, network protocol and backend services. A rendered tile does not mean the vanilla client can connect or a feature works end to end. Regenerate the view with `python3 -I porting/progress/server_first/refresh_wiki.py /path/to/wiki`; this renders the current repository dashboard snapshot and does not reclassify or validate native bodies. This page is the single wiki location for the server-native progress figures.

## How the static inventory was derived

The inventory uses a pruned content closure, Blueprint imports, RPC flags, a direct-call graph and data-pointer references. The snapshot separates 1,301 functions tagged required and 380 tagged likely; 5,541 more have unresolved relevance. Client RPCs, cosmetic paths and some client-only classes have evidence against server execution, while absence of a static reference is weaker evidence. A runtime trace can prove that a function was exercised; a function not seen in one match may still be needed by another mode, item, vehicle or event. Do not treat the high-evidence subset or a single match trace as an exhaustive server contract.

## Two limits of static recovery: stripped server logic and packed code (2026-11-10)

Both come from the same fact: we are decompiling the **client** executable, and the dedicated server is a different build. Some server behavior is absent from the client build; other code needs a later runtime capture and additional control-flow analysis.

### 1. Stripped server logic

Epic compiles server-only code out of the shipping client. What is left is the function skeleton (the Unreal exec thunk, the RPC validate, the parameter reads) with the real work replaced by a tiny shared stub.

| Stub | Bytes | Behaviour | Seen |
|---|---|---|---|
| `0x140680300` | `xor eax,eax; ret` | returns null / 0 / false | 104 captured functions call it |
| `0x1406801c0` | `ret 0` | does nothing | e.g. `TossSpecificItem`, base-class overrides |
| `0x1406801e0` | `xor al,al; ret` | returns false | e.g. `CanRespawnFromDBNO` |
| `0x1406801d0` | `mov al,1; ret` | returns true | shared RPC validate for most `Server*` RPCs |

We confirmed `0x140680300` is genuinely three bytes in the runtime dump, not a dump artifact. So in the client build the spawn call inside `AFortAthenaSupplyDrop::SpawnPickupFromItemEntry` and inside `ServerCreateBuildingAndSpawnDeco` does nothing, and `ServerCreateBuildingActor`, `TossSpecificItem`, `ServerCraftSchematic`, `ServerAddSimulatedXp` and `ServerSubmitGameplayVote` have no visible effect.

What it means for us: **the decompile gives the shape of these functions but not the behaviour.** The real behaviour (spawn the pickup, place the building, toss the item, grant XP) has to be written from game semantics, the data tables and what the original client shows, not recovered. Workers mark these `STRIPPED` in their evidence notes; at least four are tagged so far, and the inventory has not been swept for the rest (functions whose body bottoms out in one of the stubs above). Those bodies count as "proposed" in the numbers above, but a proposed stripped body is a placeholder, not a recovery.

### 2. Protected second code section

The client has a second `.text` section at `0x148d2c000`–`0x149e4d600`. An earlier snapshot taken about 33 seconds after launch still contained unreadable bytes at `0x1495a4a24` and `0x14998573a`. A later original-client Wine capture at about 61 seconds contains valid instructions at both addresses. A subsequent read of the entire section matched that capture byte for byte. Neither skydiving nor a supply-drop event was needed for this change; this observation does not prove that every protected routine has been recovered.

| Entry | Recovered evidence | Remaining work |
|---|---|---|
| Skydiving dispatch `0x140c31764` → `0x1495a4a24` | The dispatcher calculates a change flag and calls vtable offset `0x1228`. The identified Athena pawn implementation updates local skydiving flags and conditionally broadcasts `OnBeginSkydivingEvent`. | Confirm the runtime object’s virtual target and recover the remaining helper and movement effects. A no-op replacement is not supported by this evidence. |
| Supply-drop chain `0x14191d000` → `0x14998573a` | The register-saving gateway can rewrite return addresses. The direct path and both analyzed module-scan outcomes lead to `0x1419237d0` under captured pointer values; it conditionally removes a `SpecialActorID` from an Athena game-state registry on authority. Emulation of all three paths preserved the receiver; the matching-module case used a fabricated loader entry and stubbed lock calls. | Confirm an actual supply-drop invocation in a live match and account for runtime pointer changes and real lock behavior. |
| Ranged-weapon virtual entry `0x1426e31e0` → `0x14941fa9a` | One recovered branch updates `OverheatValue` and conditionally broadcasts `OnOverheatValueChanged`. | Recover the earlier branches and helper effects; the exact virtual function name and server execution are unverified. |
| Weapon virtual entry `0x1426bba70` → `0x1496f7856` | The traced routine performs a multi-hit line trace or sphere sweep, deduplicates weak references and counts pawn and building hits. Its weak-reference comparator matched 12 emulator cases. | Recover remaining filter and result-processing helpers and the exact signature; server execution is unverified. |
| Athena-vehicle virtual entry `0x141911bf0` → `0x148f08e15` | The protected path processes collision data and can dispatch `OnCollisionHitEffects` per contact, then tail-calls a body closely matching `AActor::DispatchPhysicsCollisionHit` with hit notification and delegate calls. | Recover the protected helper effects; server execution is unverified. |
| Player-state virtual entry `0x1421202f0` → `0x149166fb7` | One path transforms 16-bit values, passes a buffer through a virtual call and sets a player-state flag. The transformation matched 240 emulator cases with selected calls stubbed. | Identify the buffer and remaining helper effects; execution context and server use are unverified. |
| Player-controller virtual entry `0x14210dfd0` → `0x149286312` | The visible entry updates a global, calls protected code and returns a random-number comparison. The tentative `OnRep_PlayerState` label is not supported by this body. | Determine the protected helper’s purpose and actual runtime dispatch; server use is unverified. |

A broader static scan also found protected destinations referenced by virtual-table slots on ranged-weapon, player-state, player-controller, vehicle and weapon classes. The slot associations are evidence of gameplay-class connections; the exact function names, complete behavior and dedicated-server use have not yet been established.

These routines use scattered blocks and stack-based control-flow transfers, so an ordinary linear disassembly can mistake dispatches for function returns. The later image recovers machine code, not an original dedicated-server implementation or proof of match functionality. Earlier drafts incorrectly treated these calls as no-ops. The updated supply-drop lift is still a low-confidence proposal and is not an integrated, match-verified server implementation.
