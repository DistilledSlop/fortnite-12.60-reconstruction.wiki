# Server-first scope (mock-up)

**Status: test mock-up, not the official dashboard.** This is a second view of the progress model for a different goal: run the **unmodified original 12.60 client** against our **reconstructed backend and dedicated server**, and play Fortnite end to end. The existing dashboard keeps its definition of 100% (the whole client rebuilt as a UE project); nothing here changes it.

The treemap below is the dashboard's own treemap, drawn by the same renderer at commit `248d4be`, with every component the original client already provides removed. Nothing was added, reweighted or re-estimated: each remaining tile has the same weight, percent and unit squares as on the dashboard.

![Server-first treemap](server-first-treemap-v3.svg)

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
| **Server-first scope (77 components)** | **1,470** | **73%** | **33.7%** |
| Removed: provided by the original client | 549 | 27% | 24.0% |

The saving is about **27% of the effort weight**. The dedicated server carries all authoritative gameplay, the largest block in the model.

## What stays, by category

| Category | Weight | Done | Kept |
|---|---:|---:|---|
| Platform and Linux runtime | 40 | 0% | Wine launch, EAC removal, launch security |
| Asset pipeline | 218 | 76% | Pak index/extraction, map headers, package coverage, static meshes, skeletal meshes, landscape, Blueprint load, reflection recovery (server needs data and collision, not materials) |
| Maps and world | 158 | 14% | Maps entering play, terrain, background, streamed levels, POIs |
| Gameplay classes | 645 | 19% | All `gameplay.*` except engine-system integration and replay/spectating |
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

The dashboard's native-function leaf counts 14,391 reflected functions. Each one was classified by evidence rather than by name (method and scripts: [`porting/server_scope`](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/tree/main/porting/server_scope), commit `893614eb`).

| Tier | Functions | Share | Already ported | Basis |
|---|---:|---:|---:|---|
| **Required** | 1,301 | 9.0% | 461 (35%) | Called from Blueprint bytecode the server loads (932), `Server` RPCs the client can send (312), or called directly by those (57) |
| **Likely** | 380 | 2.6% | 110 | Declared authority-only (312) or multicast (68) on a class the server instantiates |
| **Not required** | 5,073 | 35.2% | 1,144 | Client-only by engine contract: UMG widgets, HUD, local-player subsystems, settings, cheat manager (3,931); `Client` RPCs (167); `BlueprintCosmetic` (130); client RepNotifies (845) |
| **Undetermined** | 7,637 | 53.1% | 2,685 | No evidence either way: 3,302 in classes server content instantiates, 4,335 in classes no server content references |

What this says:

- **Provably unneeded is about 35%**, and it is contractual, not a guess. Of the bodies already ported, 1,144 are in that group.
- **Provably needed is about 9%, plus 3% likely.** Only 461 of the 1,301 required functions are done.
- **53% cannot be decided statically.** Most dispatch in the binary is virtual or goes through `ProcessEvent`, and the direct-call graph adds only 57 functions. Classes no server content references may still be spawned from native code. Treat this group as unknown, not as unneeded.
- The server-first scope therefore sits between about 12% (required plus likely) and 65% (everything not provably client-only) of the native surface. My earlier 35–55% estimate came from class-name keywords and is superseded.

**Evidence base.** Content closure from the Athena game mode, state, controller, pawn, Apollo map and solo/duo/squad playlists (29,026 packages after pruning effects, sound, HUD and UI), engine ancestry from the UE 4.25 source, UFunction flags from the recovered reflection, and a direct-call graph of the runtime image (860,000 edges). Pruning changes the required count by about 30 functions.

**To settle the 53%:** log every UFunction the reconstructed server executes while the original client plays a match. That needs `net.original_join`, so the handshake fix is the gate for finishing this analysis.

## Caveats

- Backend rows are the dashboard's existing `backend.*` leaves. Locker, wraps, emotes, V-Bucks and the shop live inside `backend.game_profile` and `backend.public_catalog`; the dashboard does not break them out yet, so this view cannot show their progress separately.
- Terrain, mesh and animation tiles are kept at full weight although a headless server needs only collision and hitboxes. A real server-first model would discount them.
- Many `gameplay.*` percentages are class-structure parity; their `.implementation` leaves are 0%.
- Six backend behavior leaves were re-estimated on 2026-11-10 (account 50%, profile and locker 55%, catalog 45%, progression 40%, matchmaking 55%, party and XMPP 10%) from recorded original-client probes. They are manual estimates, not measurements.
- Percent done is not a playable-completion measure.
- The view comes from a script outside the repository; it would move into `porting/progress/` if adopted.
