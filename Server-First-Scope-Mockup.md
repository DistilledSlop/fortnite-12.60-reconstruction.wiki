# Server-first scope (mock-up)

**Server function progress (2026-11-10): 1,006 of 1,373 required server functions have a ported or proposed body (73.3%).**

| Server native functions in scope | Count | Share |
|---|---:|---:|
| Scope: 571 already ported + 802 being recovered | 1,373 | 100% |
| Ported before this work (evidence-based required floor) | 571 | 41.6% |
| Proposed source bodies in this recovery (435 of 802) | 435 | 31.7% |
| **Ported or proposed** | **1,006** | **73.3%** |
| Built, run or verified against a client | 0 of the proposed | n/a |

This counts only the server functions we are doing: the evidence-based required floor (proven, strong, likely), minus 308 functions cut as probably not battle royale. The 3,057 unresolved functions beyond the floor are out of scope by decision. Proposed bodies are written source with evidence, not built or run. The component-weighted dashboard figures further down measure something else (whole-component effort) and move slowly because native bodies are about 10% of that weight.

**Status: test mock-up, not the official dashboard. Last updated 2026-11-10.** This is a second view of the progress model for a different goal: run the **unmodified original 12.60 client** against our **reconstructed backend and dedicated server**, and play Fortnite end to end. The existing dashboard keeps its definition of 100% (the whole client rebuilt as a UE project); nothing here changes it.

The treemap below is the dashboard's own treemap, drawn by the same renderer (`porting/progress/server_first/render_server_first.py`, regenerated 2026-11-10), with every component the original client already provides removed. Nothing was added or reweighted. One tile is scored differently: the native-function tile counts only the server functions being recovered (571 ported plus 802 in scope, with proposed bodies counted as done and labelled unbuilt), instead of all 14,391 reflected functions. That lifts the gameplay group from 19.2% to 29.1% and the server-first total from 33.7% to 38.0%.

![Server-first treemap](server-first-treemap-v4.svg)

## What this requires

The original client already renders, plays audio, runs the UI and animates cosmetics. What it needs from us is everything on the other side of the wire:

1. **A way to run it** against our hosts: Wine, EAC removal, launch security.
2. **Every backend service it calls**: version check, sign-in, profile and locker, V-Bucks and catalog, party and XMPP, matchmaking, stats.
3. **The game protocol**, byte-compatible with the original client (`net.*`).
4. **A dedicated server that is the game**: authoritative Athena gameplay, plus the Apollo world data it plays in.

## How much less than the full client

| | Effort weight | Share | Done today |
|---|---:|---:|---:|
| Whole dashboard (136 components) | 2,019 | 100% | 31.1% |
| **Server-first scope (77 components)** | **1,470** | **73%** | **38.0%** |
| Removed: provided by the original client | 549 | 27% | 24.0% |

The saving is about **27% of the effort weight**. The dedicated server carries all authoritative gameplay, the largest block in the model.

## What stays, by category

| Category | Weight | Done | Kept |
|---|---:|---:|---|
| Platform and Linux runtime | 40 | 0% | Wine launch, EAC removal, launch security |
| Asset pipeline | 218 | 76% | Pak index/extraction, map headers, package coverage, static meshes, skeletal meshes, landscape, Blueprint load, reflection recovery (server needs data and collision, not materials) |
| Maps and world | 158 | 14% | Maps entering play, terrain, background, streamed levels, POIs |
| Gameplay classes | 645 | 29.1% | All `gameplay.*` except engine-system integration and replay/spectating |
| Network protocol | 194 | 27% | All `net.*` |
| Backend services | 215 | 60% | All `backend.*` |

## What was removed

| Category | Weight | Removed components |
|---|---:|---|
| UI | 199 | Frontend menus, HUD, CommonUI/UMG, material pipeline, FortniteUI classes |
| Visuals | 100 | Lighting, post-process, VFX, world materials |
| Audio | 75 | Sound classes, playback, cues and music, voice |
| Platform | 60 | Rendering, settings, accessibility, localization |
| Assets | 55 | Cinematics, cosmetic animation, animation sequences, plugins, frontend bundle |
| Maps | 32 | Sky, other worlds |
| Gameplay | 28 | Engine-system integration, replay/spectating |

## Which native functions a server needs

The dashboard's native-function leaf counts 14,391 reflected functions. Each one was classified by evidence rather than by name (method and scripts: [`porting/server_scope`](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/tree/main/porting/server_scope), commit `0d6263df`).

| Tier | Functions | Share | Already ported | Basis |
|---|---:|---:|---:|---|
| **Required** | 1,301 | 9.0% | 461 (35%) | Called from Blueprint bytecode the server loads (932), `Server` RPCs the client can send (312), or called directly by those (57) |
| **Likely** | 380 | 2.6% | 110 | Declared authority-only (312) or multicast (68) on a class the server instantiates |
| **Not required** | 5,073 | 35.3% | 1,144 | Client-only by engine contract: UMG widgets, HUD, local-player subsystems, settings, cheat manager (3,931); `Client` RPCs (167); `BlueprintCosmetic` (130); client RepNotifies (845) |
| **Probably not required** | 2,096 | 14.6% | 201 | Plain callable functions that no Blueprint in the game calls (1,064), or only Blueprints the server never loads call (1,032), with no native caller and no vtable or data pointer |
| **Undetermined** | 5,541 | 38.5% | 2,484 | Referenced somewhere, or an event or delegate handler, with no evidence either way |

**The verdict for every function.** Each of the 14,391 functions now has a required or not-required verdict with a confidence level, in `functions.jsonl` (commit `3b77263b`):

| Verdict | Functions | Share | Ported | Remaining to port | Confidence |
|---|---:|---:|---:|---:|---|
| **Required** | 7,222 | 50.2% | 3,055 | 4,167 | proven 1,244, strong 57, likely 380, unresolved 5,541 |
| **Not required** | 7,169 | 49.8% | 1,345 | n/a | proven 4,228, strong 845, probable 2,096 |

The 5,541 unresolved functions are counted as required, because nothing shows a server can do without them and a wrongly dropped function breaks a match while a wrongly kept one only costs effort. So 7,222 is a ceiling. The floor is the 1,681 proven, strong and likely functions, of which 572 are ported. Against about 9,900 functions still unported in the whole project, the server-first goal needs between roughly 1,100 and 4,200 more bodies. Runtime logging can only move functions from the unresolved group to not required.

How firm each tier is:

- **Not required** is contractual. A dedicated server has no viewport, local player or Slate, so these classes are never created, and a `Client` RPC body runs on the client.
- **Required** is hard evidence: a Blueprint the server loads calls the function, or the client can send the RPC. Blueprint imports over-approximate (a call may sit on a client-only branch), so a few of the 932 may be dead on the server.
- **Probably not required** is weaker. The compiler may have inlined a native call, which leaves no reference. Events and delegate handlers are never placed here, because `ProcessEvent` reaches them by name. A function with no reference at all is far more likely dead than needed, but it is not proof.
- **Undetermined** is what static analysis cannot close. Most dispatch in this binary is virtual or goes through `ProcessEvent`, and a direct-call graph of the runtime image added only 57 functions. A check that counted callers of each class's `StaticClass()` was tried and rejected, because about a third of known-live classes looked unreferenced.

What this says:

- Of the 14,391 functions, **1,681 (11.7%) are required or likely**, **5,073 (35.3%) are provably not**, and another 2,096 (14.6%) are probably not.
- The server-first need is therefore **between 12% and 50%** of the native surface if the probably-not group holds, and up to 65% if it does not. My earlier 35–55% estimate came from class-name keywords and is superseded.
- 1,144 of the bodies already ported sit in the provably-not-required group, and a further 201 in the probably-not group. Only 461 of the 1,301 required functions are done.
- Pruning effects, sound, HUD and UI packages from the content closure changes the required count by about 35 functions.

**Evidence base.** Content closure from the Athena game mode, state, controller, pawn, Apollo map and solo/duo/squad playlists (29,026 packages after pruning), engine ancestry from the UE 4.25 source, UFunction flags from the recovered reflection, every cooked package's import table (452,598 packages), a direct-call graph of the runtime image (860,000 edges), and pointer references to function bodies in the data sections.

**What can and cannot be settled.** A required function can be proven (something that runs on the server calls it). A function is only ever proven not required by the engine contract, and for the rest the best possible evidence is absence. That holds for runtime logging too: a log of one played match shows which functions ran, so it proves more functions required and leaves every function that did not run as "not seen", never as "not needed" (a match without a vehicle or a trap never calls their functions). So the 5,541 unresolved functions will stay a bounded estimate whichever method is used. Runtime logging with the original client would turn some into required and give a measured floor, and the content and call evidence above gives the ceiling.

**Runtime attempt (2026-11-09).** I ran the original executable under Wine with a map as its first argument, hoping to make it host a match that could be traced. It ignored the map. The command line is filtered (the log shows it as `-/Game/Athena/Apollo/Maps/Apollo_Terrain?listen`, with a dash added), and the client always browses `/Game/Maps/Frontend` and runs `FortGameModeFrontEnd`. Shipping builds compile out console commands, so there is no built-in way to make it travel to Apollo as a host. Doing it would need code injected into the running process to call the engine's travel function, and then a way to start a match without matchmaking. The alternative is the join path through our own server, which is blocked on `net.original_join`. Neither exists yet, so the runtime log has not been captured.

## Native recovery progress (updated 2026-11-10)

Numerator and denominator for the server-first native-function work, counted from the recovery inventory in `porting/server_scope/local_model` (commit `a54d676e` onward). "Proposed" means a written source body with evidence; none of these bodies has been built or run, so they are **not** counted as ported or verified.

| Scope | Functions | What it is |
|---|---:|---|
| Required ceiling | 7,222 | Every function with verdict required, unresolved ones included (3,055 already ported, 4,167 not) |
| Required floor | 1,681 | Proven, strong and likely only |
| Unported floor (first target) | 1,110 | The floor functions that were not ported (784 proven, 270 likely, 56 strong) |
| **Current target** | **802** | The 1,110 minus 308 functions cut as probably not battle royale (Creative, Minigame, Mission, Quest, MiniMap, FX, Media, Analytics, MeshNetwork, Outpost, plot and island functions) |
| **Proposed so far** | **435 of 802 (54%)** | Chunks 00 to 28 of 53 (stopped there on 2026-11-10); two Haiku workers at a time, each chunk reviewed and recorded before the next |
| Built or run | 0 | Nothing has been compiled or executed against a client |

The 3,057 unresolved functions beyond the floor are out of scope for this target by decision. Static analysis cannot settle them; only a runtime log of a played match can.

Findings from the recovery work so far:

- **Server logic is stripped from the client binary in places.** `0x140680300` is a real three-byte `xor eax,eax; ret` (104 captured functions call it), and the spawn calls in `SpawnPickupFromItemEntry` and `ServerCreateBuildingAndSpawnDeco` go through it. `ServerCreateBuildingActor`'s implementation does nothing, and `ServerAddSimulatedXp` and `ServerPlaySquadQuickChatMessage` have no effect either. Where a body ends in such a stub, the server behavior has to be rebuilt from game semantics and pak data, not recovered. Evidence notes mark these STRIPPED or STUB.
- **Most RPC validates are one shared stub.** `0x1406801d0` always returns true; real validates are the exception (about 3 of every 15).
- **Parameter order.** Exec thunks read parameters in the reverse of the inventory's index order for most functions (multicast RPCs are the exception).
- **Confidence is uneven.** Thunks and small getters are mostly high confidence. Large helpers (hundreds of lines) were often read only one or two levels deep, so about a third of the proposals are low or medium confidence. A follow-up list in the repository README records each one.
- **Match flow is not finished.** `JumpToSafeZonePhase`, `SafeZoneInsideChecks` (the storm damage and camping timer), `OnGamePhaseStepChanged` and the end-of-match functions in `AFortGameModeAthena` were hand-decoded for structure only, and their full bodies are still open.

## Two limits of static recovery: stripped server logic and packed code (2026-11-10)

Both come from the same fact: we are decompiling the **client** executable, and the dedicated server is a different build. Some of what a server needs is not in the client at all, or is in the client but unreadable.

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

### 2. Packed second code section

The runtime dump has a **second `.text` section** at `0x148d2c000` to `0x149e4d600` (about 17.9 MB, after `.reloc`). Code there does not decode: the first bytes of `0x1495a4a24` disassemble as `PUSH RDI; OR.LOCK [RSI+0x3202e1dd],ECX; RETF`, which is garbage. The bytes are encrypted, virtualised or not yet unpacked at the moment the dump was taken.

Across the 1,098 captured exec thunks only three functions call into it, but two matter for battle royale:

| Caller | Chain into the packed section | BR role |
|---|---|---|
| `AFortAthenaSupplyDrop::OnLootSpawned` | `0x14191d000` to `0x14998573a` to `0x14923284d` | what a supply drop contains and spawns |
| `AFortPlayerPawn::BeginSkydiving` | `FUN_1495a4a24` | bus drop and skydive start |
| `0x140c31764` | into `0x1495a4a24` | reached from `OnBeginParachuteMovement` |

Our bodies for these treat the packed call as a no-op and are marked PACKED, low confidence. Three functions is small, but these are on the critical path of a match (drop from the bus, loot from supply drops).

Ways to close it, in order of effort: (1) take a second runtime dump after the client has executed a skydive and a supply-drop loot spawn under Wine, when the section may be decrypted in memory; (2) rebuild the behaviour from game semantics (BeginSkydiving sets the movement mode and parachute state, which the surrounding unpacked code already shows); (3) treat the original dedicated-server binary as unavailable and record any remaining gaps as work, not as blockers.

## Caveats

- Backend rows are the dashboard's existing `backend.*` leaves. Locker, wraps, emotes, V-Bucks and the shop live inside `backend.game_profile` and `backend.public_catalog`; the dashboard does not break them out yet, so this view cannot show their progress separately.
- Terrain, mesh and animation tiles are kept at full weight although a headless server needs only collision and hitboxes. A real server-first model would discount them.
- Many `gameplay.*` percentages are class-structure parity; their `.implementation` leaves are 0%.
- Six backend behavior leaves were re-estimated on 2026-11-10 (account 50%, profile and locker 55%, catalog 45%, progression 40%, matchmaking 55%, party and XMPP 10%) from recorded original-client probes. They are manual estimates, not measurements.
- Percent done is not a playable-completion measure.
- The view comes from a script outside the repository; it would move into `porting/progress/` if adopted.
