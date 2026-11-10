# Server-first scope (mock-up)

**Status: test mock-up, not the official dashboard.** It proposes a second view of the progress model for a different goal: run the **unmodified original 12.60 client** against our **reconstructed backend and dedicated server**, and play Fortnite end to end. The existing dashboard keeps its definition of 100% (the whole client rebuilt as a UE project); nothing here changes it. Numbers for existing leaves come from the dashboard at `5f196772` (29.6% overall). Leaves marked *proposed* are new, unmeasured and start at 0% unless stated.

![Server-first treemap](server-first-treemap.svg)

## What this requires

The original client already renders, plays audio, runs the UI and animates cosmetics. If it runs, none of that has to be rebuilt. What it needs from us is everything on the other side of the wire:

1. **A way to run it** against our hosts (Wine, EAC removal, TLS/hosts redirect, launcher entitlement gate).
2. **Every backend service it calls**, answering the way the real ones did well enough that the client does not stop.
3. **The game protocol**, byte-compatible with the original client (net CL, magic header, AES/Oodle handlers, encryption token, replicated class layout, serializers, relevancy).
4. **A dedicated server that is the game**: all authoritative Athena gameplay, plus a headless world (collision, placements, loot, volumes) to play it in.

## How much less than the full client

| | Effort weight | Share of total | Done today |
|---|---:|---:|---:|
| Whole dashboard | 2,019 | 100% | 29.6% |
| **Server-first scope** | **1,437** | **71%** | **27.6%** |
| Not needed (original client provides it) | 549 | 27% | 24.0% |
| Discounted from partly needed groups | 33 | 2% | n/a |

The saving is about **29% of the effort weight**, not a majority. The reason is the dedicated server: it carries all authoritative gameplay (weapons, building, inventory, storm, bus, abilities, AI), which is the largest block in the model. The client-only work that falls away is rendering, UI, audio, visuals, localization, cinematics and cosmetic animation.

## Scope by group

| Group | Weight | Done | Contains |
|---|---:|---:|---|
| Client harness | 50 | 10% | Wine launch, EAC removal, launch security, redirect harness (*proposed*) |
| Boot, account and stats | 64 | 53% | Version check, lightswitch, OAuth/account, stats, cloud storage, local tests |
| Profile, locker and economy | 75 | 37% | Game profile, progression, catalog; locker, V-Bucks and shop (*proposed*) |
| Party, presence and lobby | 68 | 26% | Party/XMPP, session beacons; lobby state (*proposed*) |
| Matchmaking and server fleet | 50 | 43% | Ticket and session routes; per-match server allocation (*proposed*) |
| Wire protocol and replication | 194 | 27% | All `net.*` leaves, including `net.original_join` (0%) |
| Server gameplay authority | 674 | 18% | `gameplay.*` classes and behaviour; loot tables, win flow, emote replication (*proposed*) |
| Headless server world | 263 | 43% | Pak/asset closure, collision-grade terrain and meshes, streamed levels, POIs (discounted 40–60% for render-only work) |

## Features you listed, mapped to what serves them

| Feature | Client does | We must provide | Group |
|---|---|---|---|
| Boot and sign-in | Launcher flow, UI | Version, lightswitch, OAuth, account, keychain | Harness, Boot |
| Locker, wraps | Preview and equip UI | Athena profile items, loadouts, equip commands (`EquipBattleRoyaleCustomization`) | Profile |
| V-Bucks, item shop | Shop UI | Catalog, storefront, purchase and balance commands | Profile |
| Emotes (lobby) | Playback | Owned-emote data and loadout slots | Profile |
| Party and lobby | UI, presence display | Party service, XMPP, ready check, playlist state | Party |
| Launch and matchmaking | Queue UI | Ticket, queue, ready check, session assignment, session join (currently 404) | Matchmaking |
| Join the match | Netcode client | Dedicated server, wire parity, encryption key | Fleet, Wire |
| Playing | Rendering, audio | Pawn, weapons, building, loot, storm, bus, abilities, in-match emotes | Gameplay, World |
| Winning | Victory screen | Win condition, elimination, stats and rewards, return to lobby | Gameplay, Boot |
| Multiplayer | Prediction | Replication graph, relevancy, 100-player scale | Wire |

## Proposed acceptance milestones

1. **S1 Boot:** the original client signs in and reaches the lobby on our backend. Diagnostic patches already do this; the unpatched path is open.
2. **S2 Locker and economy:** equip skins, wraps and emotes and buy from the shop, with state persisted across restarts.
3. **S3 Party and matchmaking:** queue, ready check and session assignment, then a successful session join (the join request returns 404 today).
4. **S4 Join our server:** the original client connects to our dedicated server over the real protocol and spawns (`net.original_join`, 0% today).
5. **S5 Play:** bus, drop, loot, build, fight, storm, eliminations.
6. **S6 Win:** victory, stats, return to lobby, with a multi-client match.

## Caveats

- Weights for proposed leaves are estimates written for this mock-up, not engineer-weeks from the model.
- Existing leaves reuse their current weight and percent; partly needed groups use a fixed discount (terrain 60%, background 50%, POIs 70%, static meshes 40%, skeletal meshes 40%, package coverage 50%).
- Many `gameplay.*` percentages are class-structure parity; their `.implementation` leaves are 0%, which is why the server gameplay group is the weakest.
- Percent done is not a playable-completion measure. S1 has partial diagnostic evidence only.
- Generated by a script outside the repository; it would move into `porting/progress/` if this view is adopted.
