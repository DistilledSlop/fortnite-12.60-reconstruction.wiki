# Vanilla client on the reconstructed server: status and roadmap

**Current focus of the project.** The long-term goal is still to reconstruct the whole 12.60 client and server. That was taking too long, so the working target is now narrower: the **original, unmodified 12.60 client** (run under Wine) signs in to our backend, uses the lobby, matchmakes, joins our UE dedicated server and plays a Battle Royale match. The client brings its own UI, rendering, audio and content. We build the backend services and the authoritative game server.

This page is the status of that target, updated 2026-11-13. The task list that workers follow is [`porting/SERVER_FIRST_PLAN.md`](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/SERVER_FIRST_PLAN.md) in the repository.

## Where we are in one paragraph

The vanilla client signs in, reaches the lobby, edits the locker, buys from a local shop, buys the Battle Pass, presses Play, goes through the queue and sends its first network packets to our game server. It now completes the network handshake, is welcomed by our server, loads the map, joins and **stays connected without checksum errors** (vanilla run `20261112-play-run-1`, about 129 s until the runner's deadline). It does not yet get a pawn: the screen stays on "LOADING..." and the server loops `ClientRetryClientRestart`, so it has never played in a match on our server. On the game-server side, the UE project builds, the four core Athena class checksums match the client on the wire, and our own rebuilt client can join it, but almost no original gameplay logic is running.

## Progress gates

A gate counts only when the vanilla client does it in a recorded run. Results from our rebuilt client do not count. For gates the client has not reached yet, the State column also says how far the preparation is: whether the needed behaviour has been read out of the client and designed, and whether it is implemented.

| Gate | What it means | State | Evidence |
|---|---|---|---|
| G0 | Client boots under Wine, signs in, reaches the BR lobby | **Passed**, using two temporary in-memory patches (TLS check off, AppES exit suppressed) | [ORIGINAL_CLIENT.md](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/ORIGINAL_CLIENT.md) |
| G1 | Lobby works: locker, item shop, Battle Pass, V-Bucks | **Mostly passed** (see backend table) | locker and purchase probe notes in `porting/` |
| G2 | Play: ticket, queue, session, key, join; client sends UDP to our server | **Passed** on a plaintext loopback websocket; the TLS websocket fails | [MATCHMAKING_PROBE.md](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/MATCHMAKING_PROBE.md) |
| G3 | UDP connection handshake completes | **Passed 2026-11-11** (vanilla client, runs 1 to 6). The challenge, ack and connection creation already worked with the float patch; the restart loop came from the client's Oodle packet bit, now handled by an engine stand-in plus an in-memory cvar patch (diagnostic). | same, and [wire findings](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/A-wire-findings.md) |
| G4 | Control channel: Hello, Challenge, Login, Welcome | **Passed 2026-11-11.** Hello (network version 683914758 matches), encryption token answered, AES packets decrypt, Login received, `Welcomed by server (Level: /Game/Maps/FortniteEmptyDedicated, Game: /Script/FortniteGame.FortGameModeAthena)` in the client log. Two stock checks bypassed for the original client (unique id type, Null-subsystem registration) until the original `PreLogin`/`Login` are ported. | [A-wire-findings.md](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/A-wire-findings.md) |
| G5 | Client loads the map and joins; no checksum or object-path errors | **Passed 2026-11-12 for checksums.** Welcomed, loaded `/Game/Maps/FortniteEmptyDedicated`, `ReceivedJoin`, client holds a `FortPlayerControllerAthena`, 0 `NetChecksumMismatch`. The four class checksums now equal the client's (controller 944441294, pawn 2681584166, game state 2463825438, player state 3459852286). Cause was our generator output: `NotReplicated` struct members counted, bitfield bytes packed together, plain `UClass*` arrays emitted as `TSubclassOf`. **Still open:** one `SerializeNewActor failed to find/spawn actor` (channel 5, actor not yet identified). | [MATCHMAKING_PROBE.md](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/MATCHMAKING_PROBE.md) (2026-11-12 section), [D2-match-flow.md](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/D2-match-flow.md) |
| G6 | Client stays in the world 5 minutes with a pawn it can control | **Passed on the real map (2026-11-13).** The client joined our server on `Apollo_Terrain` (all 87 sublevels loaded), stayed connected for the whole 356 s test (closed only when the run was stopped), the pawn stands on the spawn island and moved about 2,400 units under scripted input, and the player character renders. Earlier (runs 26/27) the same was shown on the empty map without ground. Caveats: the view is dark (no server-driven lighting) and a client segfault in the software GPU driver kills about every third client launch. Analysis done: test mode identified (`?RequiredPlayers=1?PauseWarmup` holds the client on the warmup island); spawn inventory and the 31 default abilities listed | [G6_CONTROLLER_PROBE_FIX.md](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/G6_CONTROLLER_PROBE_FIX.md), [MATCHMAKING_PROBE.md](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/MATCHMAKING_PROBE.md), [D2-match-flow.md](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/D2-match-flow.md), [C-world-classes-and-abilities.md](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/C-world-classes-and-abilities.md) |
| G7 | Match flow: warmup, bus, jump, glide, land, storm | **Mostly passed (2026-11-13).** Warmup, bus, forced skydive and landing on the island; storm circles from the map data advance (phases 1 to 4 in a sped-up test) with "STORM EYE SHRINKING" on the HUD; storm damage lowers health on the HUD to 0. Open: jumping from the bus by the player's own input, and death at 0 HP (wired, not run yet). | [SERVER_FIRST_PLAN.md §11](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/SERVER_FIRST_PLAN.md) |
| G8 | Core loop: pickaxe, harvest, build, loot, shoot, damage, elimination, win | **Partly run (2026-11-13).** Pickaxe and building tool are held in the hand, the build preview appears, health and shield show on the HUD. Open: the build preview stays red (placement refused), harvesting, shooting, damage, loot, elimination, victory. Plans: [combat](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/G8-combat-plan.md), [loot](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/G8-loot-plan.md). | [SERVER_FIRST_PLAN.md §11](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/SERVER_FIRST_PLAN.md) |
| G9 | Match ends, client returns to lobby, results saved | Not run yet. **Partly implemented:** a death sequence and a solo winner path exist in the server code (to be merged into one); the backend already stores results and progression. Plan: [G9-match-end-plan.md](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/G9-match-end-plan.md). | [G9-match-end-plan.md](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/G9-match-end-plan.md) |
| G10 | Several vanilla clients in one match (party, teams) | **Not passed.** Local friends, XMPP and party services exist. One original client accepts/removes friends and receives live request notifications; two original clients now display each other online; party acceptance, chat and match behavior remain unverified. **Match side (2026-11-13):** a tool now starts a second original client in the same test run (`tools/second_client.sh`); matchmaking already sends both to our server; not run yet. | [SERVER_FIRST_PLAN.md §11](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/SERVER_FIRST_PLAN.md) |
| G11 | No temporary patches; TLS websocket works | **Open.** Isolated diagnostic bypasses reach WSS authentication, binding, session and presence. Secure local trust and compiled certificate pins remain unresolved; a fresh CA enrolled in the private Windows ROOT store passed observed OpenSSL preverification, but the additional client manager check rejected it. Pins versus a verification delegate remain unresolved. The patches remain necessary for the diagnostic runs. | [G11-removing-client-patches.md](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/G11-removing-client-patches.md) |

G3 to G6 are the critical path. Gameplay cannot be tested with the vanilla client before G6, so gameplay source written before then is unverified.

### G6: the controller probe and its fix

The client's readiness check runs inside the original executable, so the only way to see which condition fails is to read the controller object from the running client's memory. The probe for that (`porting/tools/pc_probe.py`) found 0 controllers in runs 6 to 9.

- **Cause:** this client has no RTTI, so vtables sit back to back. The helper that located table starts walked into neighbouring tables. Every address the probe used was 8 bytes too high or 0x268 too low, so no object could match.
- **Fix:** table starts are now taken from constructor `lea` references. All 16 player-controller tables share one per-tick driver (`0x1423bc750`) at slot `+0x1570`, which gives a single test for every controller class.
- **New finding:** that driver has two conditions before the readiness check even runs (an object at `+0x220`, and a flag bit at `+0x658`). The earlier notes missed them, and they explain why the check's log lines never appeared.
- **Validation plan:** prove the probe on the lobby controller first, in the same run, before trusting a match scan.
- **State:** static analysis only. Not yet run against a live client.

Full write-up: [G6_CONTROLLER_PROBE_FIX.md](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/G6_CONTROLLER_PROBE_FIX.md).

## What is already built

### Backend services (Python, local)

"Verified" means the vanilla client used it successfully in a recorded run. "Implemented" means code and tests exist but the client has not exercised it. "Stub" is a fixed or guessed answer.

| Area | State | Notes |
|---|---|---|
| Sign-in (OAuth token, exchange code, account lookup) | Verified | Local accounts chosen by username. No password, no entitlement check |
| Startup calls (version check, lightswitch, enabled features, telemetry sink) | Verified | Some values are guessed |
| Profiles (`QueryProfile` for athena, common_core and others) | Verified | |
| Locker: equip, presets, rename, banner, favourites, styles, wraps and "apply to all" | Verified for the tested cases | The banner grids and a saved pink-heart selection are now client-verified. Starter ownership is a local policy; restart restoration and other outstanding preset/style cases remain open |
| Item shop and purchases | Verified for tested offers | Fixed May 20, 2020 release-day catalog with archived items/prices. Separate offer cards render; Lace purchase, bundled Stitches, equip and style save work. Automatic historical daily rotations are not implemented. |
| V-Bucks | Verified | **Local test currency only.** There is no payment provider and no real-money path; receipt and billing calls are stubs |
| Battle Pass purchase, level purchase, reward grants | Verified | Rewards come from the season schedule in the game data |
| Battle Pass progression from play: XP, challenges, style tokens | Implemented in part | Tested trusted result/XP/reward API, all 100 weekly missions with free-account schedule entitlement, all nine Maya quests plus the final bundle token and durable completion repair, 60 Location Domination chain stages with inferred counter policy, 21 Deadpool definitions with dated scheduling/chains, and Agent Peely tokens. Authenticated quest events have durable retries; 62 cooked daily quests now have locally governed grants/rerolls and atomic XP/token rewards. Native gameplay emission, historical rotation policy and bundle completion rewards remain incomplete. Historical quest calendar starts require explicit configuration. |
| Gifting | Deferred by request; client flow blocked | Atomic local debit/grant, recipient checks and gift boxes have tests. Original client requires 2FA; local accounts have no MFA enrollment, so send/receive UI remains unverified. |
| Cloud storage | Implemented | No hotfix files supplied by default |
| News and lobby content, event calendar, keychain | Partial | Local news/CMS snapshot and images can be served. Historical news/calendar parity is incomplete; keychain remains a placeholder. |
| Friends, presence, blocklist | Implemented; partly client-verified | Durable friends/requests/blocks/settings. Original client accepts/removes a friend and displays a live incoming request. Private nicknames persist; original client nickname save, restart readback and deletion are verified. Nonempty recent UI was verified with seeded zero-XP diagnostic results. One original client displayed a scripted peer online. Two original clients now display each other online; remaining social flows are unverified and suggestions are empty. |
| Parties over HTTP | Implemented; partly client-verified | Original create returns 200; nested root and member-meta updates return 204. Captain join approvals/rejections and flat member notification DTOs are implemented and tested. Leaving preserves online presence; succession emits a promotion notification. Disconnect/reconnect notifications now follow the recovered client readers and have backend tests. Two original clients now exchange a successfully decoded invitation, displayed with ACCEPT/REJECT controls. ACCEPT currently fails in QueryPartyJoinabilityById after party GET 200, before a join POST. Member-only metadata writes no longer silently advance the party revision. Joining, reconnect UI verification and voice conferences remain open; party state is process-local. |
| XMPP (presence, party messages, push notifications) | Implemented; partly client-verified | Authentication/binding/session/presence and live friend request delivery observed with diagnostic TLS bypass. One original client received a scripted peer whisper and sent an exact reply. Original Party- room naming and composite nicknames are now implemented and backend-tested; two original clients now complete presence and display each other online; reconnect and their chat/party flows remain unverified. |
| Matchmaking: ticket, queue websocket, session, key, join | Verified | Plaintext loopback websocket only |
| Game-server-facing API (server registration, heartbeat, results, server-side profile commands) | Implemented | HTTP/WebSocket tests cover registration, lease, admission, loadouts, durable result retries and XP/stats. Native server integration and complete match round-trip remain pending; each registration represents one match. |
| Stats, leaderboards, tournaments, Creative discovery, Save the World | Partial | StatsV2 counters and native batch-query contracts from trusted results are implemented; original batch requests return 200 on both clients. Nonempty Career UI results need verification. Leaderboards, tournaments, Creative discovery and Save the World remain outside the current BR backend scope. |
| Voice chat, QoS pings | Missing | The client reaches the lobby and queue without them |
| Party and lobby beacons | Missing | Not needed for a solo join so far: the client went from the join call straight to the game port |

Details: [backend README](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server/README.md) and [endpoint evidence](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server/EVIDENCE.md).

### Game server (UE 4.25 project)

| Item | State |
|---|---|
| Linux dedicated server builds | Yes. Last full recorded build and test checkpoint covered 3,058 recovered bodies; later source is not covered by it |
| Native classes generated from the client's reflection data | 4,617 classes. On the wire, the four core Athena classes (controller, pawn, game state, player state) match the vanilla client. The offline model (`class_checksum.py`) still disagrees for `FortGameStateAthena`, so trust the client's value; other classes are unchecked at runtime |
| Network setup for the vanilla client (packet magic header, AES handler, version override, session key, Oodle off) | Working against the vanilla client through Welcome and Join (Oodle off by an in-memory cvar patch, plus two stock checks bypassed; see G4) |
| Our rebuilt Linux client joining our server (empty map, Apollo terrain, Athena pawn) | Yes, headless |
| Original game-mode logic: login rules, spawning, match phases, bus, storm, inventory, weapons, building, loot, eliminations | **None running.** The game mode is a short hand-written stand-in that spawns a pawn |
| Server loading the real island map with its sub-levels and Blueprints | No |

## Why the old function counts were misleading

Earlier versions of this page measured the server as "1,110 native functions remaining" (later 830, then 802). That number should not be used as a plan or as a percentage. What we found:

1. **It only counts Blueprint-visible functions.** The inventory has 14,391 reflected functions. The server's real control flow is in plain C++ virtual functions that are not in that list. A trace of one join found **59 such functions on the five core Athena classes** that the engine called (pre-login, login, post-login, game init, match start, pawn spawn, possession and others). None is ported and none was in the 1,110. The Athena game mode has only 9 functions in the whole "high-evidence" set.
2. **Most "ported" entries are wrappers.** Of 5,684 entries marked ported, 3,808 are argument-unpacking thunks and 626 are member fields. They are needed, but they are not game behaviour.
3. **Some server logic is not in the client at all** (see "Stripped server logic" below). A port of such a function is an empty shell.
4. **Drafts are not code.** About 610 draft bodies exist for the high-evidence set. They are uncompiled proposals, many marked low-confidence or partial. None has been built or run.
5. **Static relevance is a guess.** 5,541 functions have unresolved relevance. Only a trace of a real match shows what is needed.
6. **A function is not a unit of effort.** A one-line getter and the 1,300-line storm-phase function each count as one.

The static numbers, for reference only (snapshot of `porting/server_scope/functions.jsonl`):

| Static class | Functions | With a body in the manifest | Without |
|---|---:|---:|---:|
| Proven, strong or likely needed by a server | 1,681 | 571 | 1,110 |
| Unresolved (treated as possibly needed) | 5,541 | 2,484 | 3,057 |
| Judged not needed (client-only, cosmetic, UI) | 7,169 | 1,345 | 5,824 |

Progress is now measured by the gates above, by the system list below, and (once the client is in the world) by a runtime ledger of what the server was actually asked to do.

## Three kinds of remaining work

### 1. Recoverable from the client executable

The code is in the client and can be decompiled. This covers everything that runs on both sides, and a large part of the game mode that Epic did not strip.

**This bucket is bigger than we thought.** A scan on 2026-11-11 found 2,536 functions that carry their own `Class::Function` name in a log message, which lets us identify server code that has no Blueprint name. Among them, on the Athena game mode alone: playlist setup, team picking, player-start choice, warmup, bus phase, storm phase start, end-game phase, last-man-standing win check, victory and loss grants. Also found: putting players in the bus, the dedicated-server session setup (playlist from the command line, matchmaking bucket ids), the bot manager, chest loot spawning and building placement. See [the findings file](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/D-server-code-in-client-findings.md).

### 2. Recoverable from the game data

Blueprint logic and tables in the paks: the Athena game mode, game state, controller and pawn Blueprints; abilities and gameplay effects; playlists; storm timings; loot tables; weapon and building stats; the placement of chests, floor loot and vehicles in the map. Nothing to reverse here. The work is making our server load and run these assets, which it cannot do yet.

### 3. Must be re-created

- **Stripped server logic** and **protected code** in the client (both described below).
- **All backend behaviour.** Epic's services were never in the client; we only see the requests.

For each re-created behaviour we answer the same questions before writing code:

1. What does the client send (which request or RPC, with which arguments)?
2. What must the client see afterwards (replicated values, spawned objects, RPCs back)? The client-side handlers are in the executable and show exactly what it reads.
3. What does the client predict locally, so the server result must agree?
4. Which data tables and Blueprint defaults drive it?
5. Which fragments survive in the client (validation, parameter structs, helpers, log messages)?
6. Which Blueprint events is the server expected to fire?
7. What are the rules (resource counts, ammo, limits, cooldowns)?
8. How do we test it with the vanilla client?

Where we look, most trusted first: the 12.60 executable; the 12.60 paks; a live run with the vanilla client (what it sends, logs and shows); public Unreal Engine 4.24 to 4.26 source for engine systems; header dumps of other Fortnite versions for names only; public community documentation of the era's API and recorded 12.x gameplay as leads to verify.

## Game systems the server needs

None of these is verified with the vanilla client. "Source" says what exists today.

| System | Server must do | Mainly | Source today |
|---|---|---|---|
| Login and spawn | Accept the player, set up player state and team, pick and spawn the pawn, apply cosmetics | Recoverable (code) | 59 overrides located (about 6,600 decompiled lines, no stripped cores), none ported; the names recorded for them were shifted and are being corrected |
| Match state and phases | Warmup countdown, match start, phase changes, match end | Code + data | **Read in full.** Warmup, aircraft, safe-zone and end-game functions are real code in the client; sequence, conditions and test options written down (card D2). Not ported yet |
| Bus, jump, glide | Aircraft path, drop zone, jump requests, skydiving, glider, landing | Code + protected | Aircraft event bodies located; skydiving path partly recovered |
| Inventory and quickbar | Item lists, slots, starting items, equip, drop, ammo | Code + re-create | Equip, drop, combine and pick-up requests are empty in the client; a design for each is written (card D5). Helpers they call are real |
| Abilities | Grant abilities and attributes (health, shield), run effects and cues | Data + code + public engine source | Drafts for the ability library |
| Weapons and damage | Fire checks, hits, projectiles, reload, damage | Code + protected | Drafts; two protected trace routines partly recovered |
| Health, knock-down, elimination, spectate, win | Apply damage, down state, death, kill feed, placement, winner | Code + re-create | Alive-player removal, win check and end game are real. The server death sequence is missing from the client and is designed (card D6) |
| Harvesting | Pickaxe damage to world objects, resource grants | Code + re-create | Some drafts |
| Building and editing | Place pieces, costs, structural support, edit, repair | Code + re-create | Placement is real. Edit (begin, apply, end) and repair requests are empty and designed (card D5) |
| Loot | Floor loot, chests, ammo boxes, supply drops, llamas, pickup spawning | Code + data | Chest loot spawn located. Both loot tables are complete in the game data (175 tier rows, 1,361 package rows, with weights); rolling rule written (card D4) |
| Storm | Phases from data, shrinking, damage | Code + data | All storm numbers read from the game data: 10 phases, radii, wait and shrink times, damage (card D4). Phase start function read |
| Vehicles, water, ziplines | Boats, helicopter, swimming, seats | Code + re-create | Enter, exit, seats and controls are real. The vehicle spawner and the server's receive path for vehicle movement are empty; design written ([card](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/D14-D16-vehicles-ai-quests.md)). Planned after the first full match |
| Season 12 AI | Henchmen, bosses, vaults, keycards | Code + data | Bot controller, bot manager and spawners are real code. The cost is navigation data and behaviour-tree assets on the server ([card](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/D14-D16-vehicles-ai-quests.md)). Planned last |
| Consumables, traps | Use, effect, placement | Data + code | |
| Teams and squad features | Revive, reboot, pings, team chat | Code | Some drafts |
| Match results, XP, quests | Stats, XP, quest progress, report to backend | Code + re-create | XP grant has a real body. Result reporting to the backend and placement screens designed (cards D6, E) |
| Replication graph | Performance for 100 players | Public engine source | Not needed for a first match |

## Limits of recovering from the client

We decompile the **client**. Epic's dedicated server was a different build.

### Stripped server logic

Epic compiles server-only code out of the shipping client. What remains is the function shell (argument reading, RPC validation) with the real work replaced by a tiny shared stub.

| Stub | Bytes | Behaviour | Seen |
|---|---|---|---|
| `0x140680300` | `xor eax,eax; ret` | returns null / 0 / false | 104 captured functions call it |
| `0x1406801c0` | `ret 0` | does nothing | e.g. `TossSpecificItem` |
| `0x1406801e0` | `xor al,al; ret` | returns false | e.g. `CanRespawnFromDBNO` |
| `0x1406801d0` | `mov al,1; ret` | returns true | shared validate for most `Server*` RPCs |

**Measured on 2026-11-11** (every reflected native function, body behind its script thunk checked byte by byte, including overrides in subclasses):

| Scope | Total | Real body | Empty in the client |
|---|---|---|---|
| All reflected native functions | 11,407 | 10,836 | **314** (about 3%) |
| `Server*` requests (client → server RPCs) | 359 | 259 | **98** |
| …of those, needed for Battle Royale | | | **24** |

The 24 are: equip item, drop item, combine stacks, pick up (three variants), begin/apply/end edit, repair, material selection, jump from the bus, set in-aircraft, revive, suicide, add/remove map marker, long-use start/end, zipline state, and a few that can stay empty. Each has a written design that names the real helper functions it calls. Earlier versions of this page listed building placement, chest loot and the XP grant as stripped; all three have real bodies.

Two limits remain. The sweep covers reflected functions only; server code with no script binding is checked system by system (that is how the missing server death sequence was found: the function that removes a player from the alive list exists, but nothing on the death path calls it). And a real body can still have a server-only branch removed, so each is read before it is trusted.

Details: [`D5-stubbed-rpcs-and-recreation.md`](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/D5-stubbed-rpcs-and-recreation.md).

### Protected second code section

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

## What we learned on 2026-11-13

Most problems after G6 had one of a few causes. They are listed with their fixes in [section 11 of the plan](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/SERVER_FIRST_PLAN.md):

- **Missing constructor defaults.** Our generated classes do not set the default values the original C++ constructors set (for example "this actor replicates", "no structure limit = -1", "last storm phase = none"). The client keeps the original values, so the two sides disagree: weapons did not appear, the storm stopped after its first phase, building was refused. A new tool reads the original constructors in the client executable and recovers these values: 6,440 values for 1,657 classes. The next step applies them all at server start instead of fixing them one by one.
- **Objects the client expects by name.** Health showed 1 because the server created the health attributes under different names than the client expects. They now use the original names and the HUD shows 100.
- **Blueprint versus native classes.** The character stood in a reference pose because the server spawned the plain C++ pawn, which has no animation blueprint, instead of the original `PlayerPawn_Athena` Blueprint. The Blueprint pawn crashed the server because our engine cannot decode Fortnite's compressed animations; the server now skips that decoding (it does not need the poses). Being tested.
- **Engine and gameplay-ability wire formats.** The client's engine differs from stock UE 4.25 in places. The server now skips the class checks for engine classes and writes Fortnite's extended gameplay-effect data, which fixed a disconnect and a replication error.

Detailed plans written the same day for less experienced implementers: [combat](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/G8-combat-plan.md), [loot](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/G8-loot-plan.md), [match end and results](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/G9-match-end-plan.md).

## Treemap (effort model, not a progress bar)

![Server-first treemap](server-first-treemap-v4.svg)

The treemap is a rough weighted view of the older effort model with client-only work removed. Its native-functions tile still uses the static 1,681 set described above, so read it as an estimate. It does not show whether the vanilla client can connect or whether any feature works. It will be switched to the runtime ledger once the client is in the world. Regenerate with `python3 -I porting/progress/server_first/refresh_wiki.py /path/to/wiki`.

## What happens next

1. G6 is passed and G7 mostly. Next: apply the recovered constructor defaults at server start, confirm the Blueprint pawn animates, fix building placement, then combat, loot, match end and two clients, in the order of [section 11.3 of the plan](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/SERVER_FIRST_PLAN.md).
2. Add server-side tracing so each run records which functions and RPCs the client really needs.
3. In parallel: make the server load the Athena Blueprints and the island map; sort the 610 drafts into complete, partial and empty-shell. (The sweep for empty functions is done.)
4. Then the gameplay systems, in this order: login and spawn, match phases, abilities, inventory, storm, bus, loot, weapons, elimination, harvesting, building, squads, results.
5. Backend alongside: TLS websocket, game-server API, XMPP and parties, real catalog and content, progression.

The analysis for match flow, session setup, game data, the empty requests, combat and elimination, and the remaining backend work is written up as design cards in [`porting/server_systems/`](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/tree/main/porting/server_systems); implementation works from those.

Each step is a bounded work package with inputs, steps and a done-check in [`porting/SERVER_FIRST_PLAN.md`](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/SERVER_FIRST_PLAN.md).
