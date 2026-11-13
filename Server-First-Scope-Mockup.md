# Vanilla client on the reconstructed server: status and roadmap

**Current focus of the project.** The long-term goal is still to reconstruct the whole 12.60 client and server. That was taking too long, so the working target is now narrower: the **original, unmodified 12.60 client** (run under Wine) signs in to our backend, uses the lobby, matchmakes, joins our UE dedicated server and plays a Battle Royale match. The client brings its own UI, rendering, audio and content. We build the backend services and the authoritative game server.

This page is the canonical maintained status and work plan, updated 2026-11-13. Repository system cards and probe reports contain the supporting evidence.

## Current checkpoint

**Validation cadence:** accumulate related source fixes, retain cheap generation/reflection guards, then use one combined build and affected gameplay pass. The batch through [55efe3a4](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/commit/55efe3a4) passed generation (5,706 snippets, zero rejections), the server build (`20261113-175151-server.log`, 160.27 seconds), and staging of all 649 Apollo roots and 331 building-class packages. `20261113-combined-gameplay-batch-1` then exercised the original client with normal storm timing: high airborne descent, user-confirmed manual glider/skydive switching and landing, and storm progression through phases two and three. Building regressed to red previews; the pawn later disappeared while the controller remained connected. Selected-piece placement and two-client animation/bus parity remain unaccepted. The second client reached matchmaking after bus departure and never joined; the next paired diagnostic should hold warmup for two players while retaining Solo.

The next source batch includes [ff98fd35](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/commit/ff98fd35), which preserves the world pickup remainder when inventory accepts only part of a stack. Source review found no count-conservation defect; this change is build/runtime pending. The current diagnostic `20261113-building-pawn-cause-1` confirms an additional building rejection: the original client validates transformed candidate (97792, 41472, 1920) against grid bounds (-70400, -70400, -7680)..(57600, 57600, 15360), rejects it as outside the bounds, and returns result 4. Its GameState references a server-spawned default world manager (10 × 10 × 60), while the same persistent level contains the authored `FortWorldManager_REAL_ONE` (55 × 50 × 78, tile edge 25, vertical offset -20, authored TileManager reference). Those dimensions are not replicated, so the repair must reuse the stable map actor rather than resize the spawned server instance. The reuse change [ea43d17b](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/commit/ea43d17b) passed source review and is in the next combined build; gameplay acceptance remains pending. Missing foundation level selection and uninitialized world-manager records remain source-backed leads for scenery disappearing on approach; they are not an accepted runtime diagnosis. Pawn-loss tracing has so far recorded only the expected warmup-pawn destruction at bus entry, not the reported ground disappearance.

The last manual runtime checkpoint used [fd6e689c](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/commit/fd6e689c). The full affected engine/server build passed (`20261113-154130-server.log`). Runtime checksum traces identified the exact `CharacterMesh0` mismatch: stock SceneComponent packs `bShouldSnapLocationWhenAttached` in the byte containing `bVisible`, while the original places `bHiddenInGame` before the attachment flags and both snap flags in the following byte. Restoring the original declaration packing makes the ordered property accumulators and inherited pooled-mesh checksum match the client exactly (`2167072280`). This fixes the demonstrated metadata difference without adding a checksum exemption; the restarted original client joined at 20:52:23 UTC and remained connected through the retained 20:56:47 log without another checksum failure. Two-client equipment/glider acceptance remains pending.

Equipment [13d611ef](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/commit/13d611ef) initializes weapon data/GUID before deferred spawning finishes, performs a recovered server attachment/overlay/event subset, and immediately sends the successful owner equip RPC. Its first affected run failed before join on missing `GetIdleVFXComponent`; [222cc56d](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/commit/222cc56d) restores the idle/swing VFX readers and removes that failure. The following run reached server-side joins but disconnected both clients on the component checksum mismatch above. These runs do not establish owner RPC delivery, pickaxe pose, or glider parity. Full original OnEquip/OnUnEquip effects and VFX registration producers remain open.

Backend [8b841117](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/commit/8b841117) uses authenticated-session response history to map client command revisions to safe profile-delta baselines, retaining snapshots for uncertain or stale baselines. It also implements the observed empty `SetHardcoreModifier` mode-switch request; non-empty modifier update semantics are inferred from reflection and remain wire-unverified. The broader backend selection passed 103 tests and focused post-integration revision/modifier tests pass. The manually controlled Solo client was restarted with these changes in `20261113-manual-play-2`; the client logged a successful +1,000 purchase and the backend accepted `SetHardcoreModifier` with HTTP 200. The user confirms that visible wallet refresh is still broken; it must not be called fixed. The session was subsequently stopped at the user's request; do not restart it without a new request.

The preceding `20261113-phase-curves-two-profile-1` run verifies [6355c0ea](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/commit/6355c0ea): restored constructor sentinels allow the configured 80-second warmup, and all twelve game-state curve defaults load, including the 10,000 cm parachute deployment distance. Both original clients later enter custom movement mode 3 (parachute), then walk; glider appearance and complete authoritative airborne physics remain unverified. Paired aircraft samples show identical flight starts and timestamps but approximately 0.43 seconds of elapsed-time disagreement at the end of the active 40-second flight. During a later parachute sample window, observer pawns are roughly 9–10 metres below their owning clients. Bus and movement parity remain open.

Three paired equipment snapshots show matching current/attached weapons, mesh parent, socket and identity relative transform on both clients; concurrent screenshots still show different pickaxe poses. This narrows the investigation toward animation/socket pose and event timing without establishing a cause. The run uses the Squad playlist; both clients report team/squad zero and null team objects, which does not establish valid teammate membership. The one-way overhead label is not proof that every player should receive a nameplate. Saved graphics settings and selected renderer/streaming log values match; the reported tree difference remains unresolved.

Backend location discovery quests are granted and trusted event persistence passes its API test ([d8ffedd7](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/commit/d8ffedd7)); native POI visit detection and event delivery are still missing. The original player-name codec has 19 passing PlayerState/archive checks, but full original-client nameplate lifecycle remains open. The earlier `20261113-rpc-trace-name-two-profile-1` run is invalid (Entry map from the since-fixed launcher); use the subsequent Apollo runs for runtime evidence.

In `20261113-apollo-complete-two-profile-1`, two registered clients joined, stayed connected beyond the earlier missing-package failure, skydived and landed. All 649 Apollo map roots and their hard-import closure were staged; distinct CID001/CID002 selections reached authoritative parts binding and rendered distinct characters. This does not prove arbitrary cosmetics, client-side landing animation, teams or complete match play. Registered startup, heartbeat, admission and profile transport are integrated; result emission, awards and return to lobby remain unverified. Gameplay tag dictionary parity was observed (`011ff934`, 17,696 nodes); the earlier cue/remote ASC serialization failures did not recur in the two-client tag run. Movement and bus timing, remote pickaxe pose, POI discovery and network warnings remain open. The user has offloaded remote pickaxe research to Fable; do not duplicate that research with agents.

New source [3ab87572](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/commit/3ab87572) restores recovered SkyTube steering caches and air-control parameter defaults. [884bf0dc](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/commit/884bf0dc) restores controllerless pawn aim rotation from packed remote view data and its vehicle-interface predicate. Promotion accepted 5,699 snippets without rejection, and the affected server build passed (`20261113-160734-server.log`, 162.80 seconds). These changes have not had fresh gameplay acceptance and do not establish a pickaxe-pose or airborne-physics fix.

The manual session still exposed invalid building previews, missing storm timer, pickaxe pose and collision problems. It also inherited the test argument `-FortniteSafeZoneTimeScale=0.08`, accelerating the storm 12.5 times; ordinary manual sessions must use normal timing. Retained phase metrics show actual match RTT of 113 ms during warmup and 402 ms during aircraft, both with 0% sampled packet loss; client render hitches reached about 729 ms and the renderer was llvmpipe. Ground-phase RTT/backlog is unmeasured. Separately, failed historical public region probes report `9999` with zero samples. The original bad-network indicator evaluates match ping/loss independently and holds warnings after threshold crossings. [53635541](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/commit/53635541) adds an opt-in local measured QoS responder and a narrow cloud hotfix (`FN_LOCAL_QOS_PORT=22222` in the original-client runner). Six UDP/backend integration tests and three existing cloud-storage tests pass; defaults remain disabled. Actual original-client packet and hotfix acceptance is unverified. Neither QoS success nor warning removal would establish that building, loading, collision or replication is fixed.


## User-reported issues still open

Current as of 2026-11-13. This checklist covers the user's reported problems, including issues with partial fixes that still need direct original-client acceptance. Every box stays unchecked until the stated behavior is demonstrated. The manual session is stopped. **Open** means the problem has not been resolved; **recheck** means a relevant change or successful partial test exists, but the reported case has not been accepted.

- [ ] **Connection stability — open/recheck.** Both clients must remain connected without the reported kicks/lost-connection failures. The exact `CharacterMesh0` checksum difference was corrected and the later manual client joined without recurrence; fresh two-client acceptance is still required.
- [ ] **Actual match lag and yellow/red network warning — open.** Diagnose and reduce the observed match latency/hitches, with measurements during ground play and building. Retained phase RTT was 113 ms in warmup and 402 ms in aircraft; the in-match indicator checks match ping/loss independently of region probes.
- [ ] **Owner/observer position and animation desync — open.** The other player must occupy the same location and show the correct movement/animation from both viewpoints; earlier measured vertical disagreement remains unresolved. The aim reader and complete original packed view/acceleration producer lifecycle are integrated; [8f37b4a4](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/commit/8f37b4a4) passed generation, policy checks and the affected server build (`20261113-172103-server.log`, 123.74 seconds). Fresh two-client acceptance remains pending.
- [ ] **Bus position differs by client/join order — open.** Verify the same flight position at a shared time on both clients, including reversed join order. Shared start timestamps alone did not eliminate the observed offset. The new authority timing/delegate helper is integrated, but the compatibility driver still runs at 20 Hz and this does not establish a repair of the client-to-client offset.
- [ ] **Spawn-island countdown → battle-bus transition — open.** Show the intended waiting/countdown UI on spawn island and transition both clients onto the bus at the intended time. Existing warmup/aircraft code and prior phase observations do not establish this complete flow.
- [ ] **Bus speed and departure/drop timing — open.** Verify intended gameplay timing with ordinary launch settings; the user's report of a sped-up or mistimed bus has not been accepted as fixed.
- [x] **Manual glider deployment and landing — user-confirmed.** In the combined gameplay run the user deployed manually, switched between gliding and skydiving, and landed successfully. A brief A-pose during transitions and observer presentation remain separate open issues.
- [x] **Aircraft exit/fall transition — demonstrated in the combined run.** [734c34a6](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/commit/734c34a6) places the pawn before the first equipment RPC can open its channel. Unlike the previous origin/near-ground first sample, the retained client sample is at Z=51,646.875 cm, skydiving with the glider closed; the screenshot shows descent over the island before deployment and landing. Further owner/observer movement parity remains open.
- [ ] **Storm pacing — open/recheck.** Remove accelerated test timing from ordinary manual launches and verify original phase durations. The last manual session mistakenly used `-FortniteSafeZoneTimeScale=0.08` (12.5× acceleration).
- [ ] **Storm/zone countdown HUD — partial progress, final acceptance open.** The combined normal-timing run progressed beyond the former zero-time pause and playlist stop: phase one began at 23:01:01 UTC, phase two at 23:08:38, and phase three by 23:13:43. This verifies continued server phase progression after [91737f22](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/commit/91737f22) and [dd5deed4](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/commit/dd5deed4); complete countdown presentation across phases still needs direct acceptance.
- [ ] **Remote pickaxe pose — open.** Fix the incorrect remote grip/near-vertical pose. Validate both owners and observers, both join orders, and pickaxe → building tool → pickaxe. The owner placement is now user-confirmed working after [49354093](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/commit/49354093). In `20261113-socket-wallet-accept-1`, the root socket equals the pawn's `RightHand` socket, including building-tool → pickaxe, and the weapon is visibly held in hand. The older remote grip/near-vertical report remains open until two-client acceptance.
- [ ] **Valid ground preview and placement — regressed.** The latest combined run showed red previews and no placement request, before the later pawn loss. The earlier successful wall placement below remains historical evidence, not current acceptance. [ccfa081e](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/commit/ccfa081e) restores original per-instance cap/layout defaults. In `20261113-legacy-wallet-building-retry-1`, the original client receives cap `-1` with both replicated permission flags enabled, shows a blue valid wall preview at t175, and successfully creates `PBWA_W1_Solid` at (256, 0, -2688), consuming wood 500 → 490. The completed wall renders with 150/150 health. This verifies the reported universal rejection case; every building type and collision case is not implied.
- [ ] **Selected building piece creates a wall — open, built but placement acceptance blocked.** The user reports stairs and every other piece create walls. The old handler ignored the requested `BuildingClassHandle` and chose the server-held wall tool. [6457a14f](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/commit/6457a14f) resolves the requested handle using the original base-level class filter (133 classes, rather than the unfiltered 331), rejects incomplete/invalid mappings, and uses the selected class resource type. The combined build passed, but red previews prevented four-piece/material acceptance; higher upgrade and authoritative structural validation remain incomplete.
- [ ] **Pawn disappearance and lost gameplay input — open.** After walking on the ground, the user lost the visible avatar and input, leaving the building blueprint floating. At approximately 23:02:34 UTC the server controller became `Inactive` with no pawn while remaining connected. Destruction cause is unproven; do not classify this as a renderer freeze or assume a KillZ death without a trace.
- [ ] **Walking and glide-transition animation — open.** The user reports broken walking animation and a brief A-pose when transitioning between skydiving and the glider. Client slowdown is a hypothesis, not a demonstrated cause.
- [ ] **Collision/ground interaction — open.** The user clarifies that high-detail scenery never appears and objects disappear as approached. Demonstrate consistent terrain/building collision on server, owner and observer; root-package staging does not establish foundation detail-level selection or loading.
- [ ] **World/POI loading differs between clients — open/recheck.** All 649 Apollo map roots were staged and an earlier missing-level kick did not recur, but the user's remaining missing/not-loading world content still needs acceptance on both clients.
- [ ] **POI discovery and names (`???`) — open.** Entering a POI must perform the expected discovery transition and reveal the correct world-map/minimap name. Backend quest persistence alone does not supply the missing native visit/discovery flow. The native replicated-component default is restored in the pending batch; initial-query readiness, entries and visit production remain incomplete.
- [ ] **POI minimap discovery colors — open.** Apply the intended discovery/visited coloring on each client's minimap at the correct time.
- [ ] **Different tree appearance/quality between clients — open.** Explain and resolve the reported visual difference. Matching saved graphics settings and selected renderer/streaming values did not settle it.
- [ ] **White overhead marker / `LocalPlayer` tag — open.** Establish the intended teammate/nameplate visibility and make it consistent for the actual mode and team membership. The earlier Squad test did not establish valid teammate objects; a one-way marker is not accepted as correct behavior.
- [x] **V-Bucks purchase balance refresh — verified on the failing saved-account copy.** [d53edd14](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/commit/d53edd14) repairs a missing legacy `EpicPC` wallet platform without altering balances. In `20261113-legacy-wallet-building-retry-1`, the original client displayed 14,000 on login and 15,000 in the lobby after buying and claiming 1,000, without restarting. The redacted response trace matches those totals. This test used a copy of the affected persisted account; the repair runs when the original account next loads. Arbitrary out-of-band grants were not retested.
- [ ] **Previously stuck queue — recheck.** Keep the user's requested Solo configuration and verify cancel/requeue and recovery after a mode switch. The later Solo session joined; the exact previously stuck path has not been replayed. Squad support is not implied by this item.

### User-confirmed working and clarified behavior

The user supplied these corrections on 2026-11-13; they supersede the earlier “recheck” status for the reported behavior.

- [x] **Other-player names:** the garbled name is confirmed fixed.
- [x] **Locker-selected character:** the selected character has been working.
- [x] **Glider deployment and landing:** automatic deployment, manual deployment, repeated glider/skydive switching and landing are user-confirmed. Brief transition A-pose and observer animation remain open.
- [x] **Owner pickaxe placement:** the user confirms it works after the original hand-socket default was restored. Remote-player grip remains open above.

### Measured diagnostic results

- [x] **9999 ms region ping — measured local probes verified.** In `20261113-normal-phase-pose-1`, the original client accepted the local QoS configuration and logged `Datacenter[LOCAL] Avg: 0 Num: 5; Adjusted: 1`: five measured loopback samples, rounded to milliseconds. The runner now enables this local responder by default. This does not resolve actual match latency or the yellow/red network warning.

**Lighthouse:** the earlier finding was that its rotation appeared to be cosmetic material animation. It is removed from the confirmed gameplay/synchronization bug list. Its exact clock/phase contract remains unproven; different visual phases alone do not establish a server-sync defect.

The observed empty `SetHardcoreModifier` request now succeeds (HTTP 200 in the later manual session), so that specific error is not listed as still broken. Non-empty modifier operations remain broader unverified functionality. Likewise, the exact component checksum correction is established; the unchecked connection item above concerns overall session stability and the outstanding two-client regression check. An earlier unspecified “error on client 1” cannot be identified more narrowly from the retained user text; it is not evidence that every later fix addresses that error.

## Progress gates

A gate counts only when the vanilla client does it in a recorded run. Results from our rebuilt client do not count. For gates the client has not reached yet, the State column also says how far the preparation is: whether the needed behaviour has been read out of the client and designed, and whether it is implemented.

| Gate | What it means | State | Evidence |
|---|---|---|---|
| G0 | Client boots under Wine, signs in, reaches the BR lobby | **Passed**, using two temporary in-memory patches (TLS check off, AppES exit suppressed) | [ORIGINAL_CLIENT.md](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/notes/ORIGINAL_CLIENT.md) |
| G1 | Lobby works: locker, item shop, Battle Pass, V-Bucks | **Mostly passed** (see backend table) | locker and purchase probe notes in `porting/` |
| G2 | Play: ticket, queue, session, key, join; client sends UDP to our server | **Passed** on a plaintext loopback websocket; the TLS websocket fails | [MATCHMAKING_PROBE.md](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/notes/MATCHMAKING_PROBE.md) |
| G3 | UDP connection handshake completes | **Passed 2026-11-11** (vanilla client, runs 1 to 6). The challenge, ack and connection creation already worked with the float patch; the restart loop came from the client's Oodle packet bit, now handled by an engine stand-in plus an in-memory cvar patch (diagnostic). | same, and [wire findings](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/A-wire-findings.md) |
| G4 | Control channel: Hello, Challenge, Login, Welcome | **Passed 2026-11-11.** Hello (network version 683914758 matches), encryption token answered, AES packets decrypt, Login received, `Welcomed by server (Level: /Game/Maps/FortniteEmptyDedicated, Game: /Script/FortniteGame.FortGameModeAthena)` in the client log. Two stock checks bypassed for the original client (unique id type, Null-subsystem registration) until the original `PreLogin`/`Login` are ported. | [A-wire-findings.md](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/A-wire-findings.md) |
| G5 | Client loads the map and joins; no checksum or object-path errors | **Passed 2026-11-12 for checksums.** Welcomed, loaded `/Game/Maps/FortniteEmptyDedicated`, `ReceivedJoin`, client holds a `FortPlayerControllerAthena`, 0 `NetChecksumMismatch`. The four class checksums now equal the client's (controller 944441294, pawn 2681584166, game state 2463825438, player state 3459852286). Cause was our generator output: `NotReplicated` struct members counted, bitfield bytes packed together, plain `UClass*` arrays emitted as `TSubclassOf`. **Still open:** one `SerializeNewActor failed to find/spawn actor` (channel 5, actor not yet identified). | [MATCHMAKING_PROBE.md](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/notes/MATCHMAKING_PROBE.md) (2026-11-12 section), [D2-match-flow.md](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/D2-match-flow.md) |
| G6 | Client stays in the world 5 minutes with a pawn it can control | **Passed on the real map (2026-11-13).** The client joined our server on `Apollo_Terrain` (all 87 sublevels loaded), stayed connected for the whole 356 s test (closed only when the run was stopped), the pawn stands on the spawn island and moved about 2,400 units under scripted input, and the player character renders. Earlier (runs 26/27) the same was shown on the empty map without ground. Caveats: the view is dark (no server-driven lighting) and a client segfault in the software GPU driver kills about every third client launch. Analysis done: test mode identified (`?RequiredPlayers=1?PauseWarmup` holds the client on the warmup island); spawn inventory and the 31 default abilities listed | [G6_CONTROLLER_PROBE_FIX.md](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/G6_CONTROLLER_PROBE_FIX.md), [MATCHMAKING_PROBE.md](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/notes/MATCHMAKING_PROBE.md), [D2-match-flow.md](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/D2-match-flow.md), [C-world-classes-and-abilities.md](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/C-world-classes-and-abilities.md) |
| G7 | Warmup, bus, jump, glide, land, storm | **Partial.** Warmup, aircraft, forced exit, landing and storm phases/damage observed; both client jump inputs reached the handler. The user confirmed automatic glider deployment works. Manual deployment, complete owner/observer animation parity and death flow need direct verification. | [Match flow](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/D2-match-flow.md) |
| G8 | Pickaxe, harvest, build, loot, combat, elimination and victory | **Open.** Selected pieces have been exercised, but the complete loop is unverified. | [Combat](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/G8-combat-plan.md), [loot](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/G8-loot-plan.md) |
| G9 | Match ends, client returns to lobby, results saved | **Open.** Death/end code and backend result support exist; the complete round trip is unverified. | [Match end](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/G9-match-end-plan.md) |
| G10 | Several vanilla clients in one match, including party and teams | **Open.** Two registered clients joined, stayed connected and landed in the full-map two-profile run with distinct character bindings; party/team gameplay and full match completion are unverified. | `generated/runs/20261113-apollo-complete-two-profile-1/` (local evidence) |
| G11 | No temporary patches; TLS websocket works | **Practical ProjectChrono launcher path available.** Selected-CA trust and rejection of a different untrusted certificate are recorded. The historical unchanged-binary, zero-patch criterion remains open; diagnostic gameplay runs do not prove that criterion. | [G11-removing-client-patches.md](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/G11-removing-client-patches.md) |

G6 now enables gameplay tests. A built implementation or a partial scenario does not pass a gate.

### Historical G6 controller probe investigation

The client's readiness check runs inside the original executable, so the only way to see which condition fails is to read the controller object from the running client's memory. The probe for that (`porting/tools/pc_probe.py`) found 0 controllers in runs 6 to 9.

- **Cause:** this client has no RTTI, so vtables sit back to back. The helper that located table starts walked into neighbouring tables. Every address the probe used was 8 bytes too high or 0x268 too low, so no object could match.
- **Fix:** table starts are now taken from constructor `lea` references. All 16 player-controller tables share one per-tick driver (`0x1423bc750`) at slot `+0x1570`, which gives a single test for every controller class.
- **New finding:** that driver has two conditions before the readiness check even runs (an object at `+0x220`, and a flag bit at `+0x658`). The earlier notes missed them, and they explain why the check's log lines never appeared.
- **Validation plan:** prove the probe on the lobby controller first, in the same run, before trusting a match scan.
- **Historical state at the time of that investigation:** static analysis only. Later G6 runs passed as shown above; this probe note does not describe a current blocker.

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
| V-Bucks | Local purchase and visible balance refresh verified | The failing legacy account lacked the `EpicPC` currency platform. After repair, its saved-state copy visibly updated 14,000 → 15,000 following a 1,000 purchase/claim, without restart. **Local test currency only.** No payment provider or real-money path; receipt and billing calls remain stubs. |
| Battle Pass purchase, level purchase, reward grants | Verified | Rewards come from the season schedule in the game data |
| Battle Pass progression from play: XP, challenges, style tokens | Implemented in part | Tested trusted result/XP/reward API, all 100 weekly missions with free-account schedule entitlement, all nine Maya quests plus the final bundle token and durable completion repair, 60 Location Domination chain stages with inferred counter policy, 21 Deadpool definitions with dated scheduling/chains, and Agent Peely tokens. Authenticated quest events have durable retries; 62 cooked daily quests now have locally governed grants/rerolls and atomic XP/token rewards. Native gameplay emission, historical rotation policy and bundle completion rewards remain incomplete. Historical quest calendar starts require explicit configuration. |
| Gifting | Deferred by request; client flow blocked | Atomic local debit/grant, recipient checks and gift boxes have tests. Original client requires 2FA; local accounts have no MFA enrollment, so send/receive UI remains unverified. |
| Cloud storage | Implemented | No hotfix files supplied by default |
| News and lobby content, event calendar, keychain | Partial | Local news/CMS snapshot and images can be served. Historical news/calendar parity is incomplete; keychain remains a placeholder. |
| Friends, presence, blocklist | Implemented; partly client-verified | Durable friends/requests/blocks/settings. Original client accepts/removes a friend and displays a live incoming request. Private nicknames persist; original client nickname save, restart readback and deletion are verified. Nonempty recent UI was verified with seeded zero-XP diagnostic results. One original client displayed a scripted peer online. Two original clients now display each other online; remaining social flows are unverified and suggestions are empty. |
| Parties over HTTP | Implemented; partly client-verified | Original create returns 200; nested root and member-meta updates return 204. Captain join approvals/rejections and flat member notification DTOs are implemented and tested. Leaving preserves online presence; succession emits a promotion notification. Disconnect/reconnect notifications now follow the recovered client readers and have backend tests. Two original clients now exchange a successfully decoded invitation, displayed with ACCEPT/REJECT controls. ACCEPT currently fails in QueryPartyJoinabilityById after party GET 200, before a join POST. Member-only metadata writes no longer silently advance the party revision. Joining, reconnect UI verification and voice conferences remain open; party state is process-local. |
| XMPP (presence, party messages, push notifications) | Implemented; partly client-verified | Authentication/binding/session/presence and live friend request delivery observed with diagnostic TLS bypass. One original client received a scripted peer whisper and sent an exact reply. Original Party- room naming and composite nicknames are now implemented and backend-tested; two original clients now complete presence and display each other online; reconnect and their chat/party flows remain unverified. |
| Matchmaking: ticket, queue websocket, session, key, join | Verified | Plaintext loopback websocket only |
| Game-server-facing API (server registration, heartbeat, results, server-side profile commands) | Implemented | HTTP/WebSocket tests cover registration, lease, admission, loadouts, durable result retries and XP/stats. Native registration, admission and profile transport are integrated, and two registered clients joined. Native result emission and the complete match round trip remain unverified; each registration represents one match. |
| Stats, leaderboards, tournaments, Creative discovery, Save the World | Partial | StatsV2 counters and native batch-query contracts from trusted results are implemented; original batch requests return 200 on both clients. Nonempty Career UI results need verification. Leaderboards, tournaments, Creative discovery and Save the World remain outside the current BR backend scope. |
| Voice chat, QoS pings | Missing | The client reaches the lobby and queue without them |
| Party and lobby beacons | Missing | Not needed for a solo join so far: the client went from the join call straight to the game port |

Details: [backend README](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server/README.md) and [endpoint evidence](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server/EVIDENCE.md).

### Game server (UE 4.25 project)

| Item | State |
|---|---|
| Linux dedicated server builds | Yes. Build/stage `20261113-140804-server.log` includes the player-name codec and passed 19 runtime class/archive checks. The older 3,058-body checkpoint covers only its historical source snapshot. |
| Native classes generated from the client's reflection data | 4,617 classes. On the wire, the four core Athena classes (controller, pawn, game state, player state) match the vanilla client. The offline model (`class_checksum.py`) still disagrees for `FortGameStateAthena`, so trust the client's value; other classes are unchecked at runtime |
| Network setup for the vanilla client (packet magic header, AES handler, version override, session key, Oodle off) | Working against the vanilla client through Welcome and Join (Oodle off by an in-memory cvar patch, plus two stock checks bypassed; see G4) |
| Our rebuilt Linux client joining our server (empty map, Apollo terrain, Athena pawn) | Yes, headless |
| Gameplay and real island | The real Apollo map, match phases, inventory and other gameplay slices run; completeness and original-server parity remain unverified. See the gates and interaction coverage below. |

## Why the old function counts were misleading

Earlier versions of this page measured the server as "1,110 native functions remaining" (later 830, then 802). That number should not be used as a plan or as a percentage. What we found:

1. **It only counts Blueprint-visible functions.** The inventory has 14,391 reflected functions. The server's real control flow is in plain C++ virtual functions that are not in that list. A trace of one join found **59 such functions on the five core Athena classes** that the engine called (pre-login, login, post-login, game init, match start, pawn spawn, possession and others). Those bodies were not in the 1,110; their present implementation status must be checked individually. The Athena game mode has only 9 functions in the whole "high-evidence" set.
2. **Most "ported" entries are wrappers.** Of 5,684 entries marked ported, 3,808 are argument-unpacking thunks and 626 are member fields. They are needed, but they are not game behaviour.
3. **Some server logic is not in the client at all** (see "Stripped server logic" below). A port of such a function is an empty shell.
4. **Drafts are not code.** About 610 draft bodies exist for the high-evidence set. They are uncompiled proposals, many marked low-confidence or partial. At that snapshot they had not been built or run; assess each current body independently.
5. **Static relevance is a guess.** 5,541 functions have unresolved relevance. Only a trace of a real match shows what is needed.
6. **A function is not a unit of effort.** A one-line getter and the 1,300-line storm-phase function each count as one.

The static numbers, for reference only (snapshot of `porting/server_scope/functions.jsonl`):

| Static class | Functions | With a body in the manifest | Without |
|---|---:|---:|---:|
| Proven, strong or likely needed by a server | 1,681 | 571 | 1,110 |
| Unresolved (treated as possibly needed) | 5,541 | 2,484 | 3,057 |
| Judged not needed (client-only, cosmetic, UI) | 7,169 | 1,345 | 5,824 |

Progress is now measured by the gates above, by the system list below, and, as tracing coverage improves, by a runtime ledger of what the server was actually asked to do.

## Three kinds of remaining work

### 1. Recoverable from the client executable

The code is in the client and can be decompiled. This covers everything that runs on both sides, and a large part of the game mode that Epic did not strip.

**This bucket is bigger than we thought.** A scan on 2026-11-11 found 2,536 functions that carry their own `Class::Function` name in a log message, which lets us identify server code that has no Blueprint name. Among them, on the Athena game mode alone: playlist setup, team picking, player-start choice, warmup, bus phase, storm phase start, end-game phase, last-man-standing win check, victory and loss grants. Also found: putting players in the bus, the dedicated-server session setup (playlist from the command line, matchmaking bucket ids), the bot manager, chest loot spawning and building placement. See [the findings file](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/D-server-code-in-client-findings.md).

### 2. Recoverable from the game data

Blueprint logic and tables in the paks: the Athena game mode, game state, controller and pawn Blueprints; abilities and gameplay effects; playlists; storm timings; loot tables; weapon and building stats; the placement of chests, floor loot and vehicles in the map. Nothing to reverse here. The work is making our server load and run these assets, whose loading and execution must be validated for each system.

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

The 24 are: equip item, drop item, combine stacks, pick up (three variants), begin/apply/end edit, repair, material selection, jump from the bus, set in-aircraft, revive, suicide, add/remove map marker, long-use start/end, zipline state, and a few that can stay empty. Each has a written design that names the real helper functions it calls. Some real bodies contain only guards or have missing server-only branches: building placement in particular must be recreated as described in the R4 card. Re-check the actual override and callees before calling a body complete.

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

## Treemap (effort model, not a progress bar)

![Server-first treemap](server-first-treemap-v4.svg)

The treemap is a rough weighted view of the older effort model with client-only work removed. Its native-functions tile still uses the static 1,681 set described above, so read it as an estimate. It does not show whether the vanilla client can connect or whether any feature works. Switch it to the runtime ledger only when B3 coverage supports that use. Regenerate with `python3 -I porting/progress/server_first/refresh_wiki.py /path/to/wiki`.

## Runtime evidence and interaction coverage

The declaration inventory covers 908 RPCs and 1,961 replicated fields in the recovered metadata domain; these are declarations, not behavioral exhaustiveness. For each flow record action and preconditions, incoming request or trigger, authority checks and writes, per-recipient replication/RPCs, client consumer and visible result. Separate recovery, implementation, observation and parity. Unknown is unverified; an unobserved RPC is not automatically missing or unnecessary.

| Flow | Evidence and remaining checks |
|---|---|
| Join and replication | Two joins and continued play in the full-map two-profile run. Initial actor/property sequence, rejected requests, missing references, late join and reconnect remain open. |
| Locker and spawn | CID001/CID002 bound and rendered in that run. Verify variants, respawn, reversed join order and per-recipient field receipt. |
| Names | Codec, setter and caches integrated and 19 runtime checks passed. Verify original-client remote labels and recover cover-name/cache branches. |
| Aircraft and movement | Both client jump inputs reached the handler; forced exit and landing occurred. Compare paired bus clocks/positions, recover custom airborne physics and dependent hooks, authoritative velocity and correction; measure owner/observer error. Client-position acceptance alone is not movement parity. |
| Equipment | Original lifecycle recovered with sources in [equip-attachment-lifecycle.md](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_scope/equip-attachment-lifecycle.md) (research only, no parity claim). Owner: `CurrentWeapon` skips the owner, who runs the full equip body from `ClientInternalEquipWeapon`; that body refuses a weapon whose `Owner` is another actor. Other clients: `OnRep_CurrentWeapon` runs only the attachment notify (pawn `+0xc48`), which alone attaches the weapon to the pawn mesh (snap to socket including scale), links the weapon anim overlay, sets visibility and fires the Blueprint events, and does not rerun for an unchanged weapon. The original server also runs that notify, so its weapon root is attached and can replicate as a second attachment source. `WeaponData` is initial-only and may finish loading asynchronously on clients. Open: the owner's switch request chain, ranged-weapon overrides, server handling of destroyed weapons, weapon relevancy, and the measured arrival order per observer and join order. The cause of the reported remote pickaxe pose is not established. |
| POI and streaming | 649 roots staged and earlier kick did not recur. Authority POI manager/update, per-player discovery transitions, quest persistence and actual map/minimap labels remain open. |
| Lighthouse timing | Material animation observed; clock/phase source remains unknown. Compare at a common time before asserting a sync defect. |
| Connection and departure | Earlier missing-package kick had a staging cause; quieter run still reported high RTT and render hitches. Investigate warning trigger, tick delays, timeouts, loss/reordering, cleanup and reconnect; rendering cost is not a proven explanation. |

Also establish contracts and scenario evidence for inventory grants, pickups, drops and full-bar swaps; ability activation/rejection; fire, hits, health, shield and cues; harvest; building/edit/repair; storm and elimination; DBNO, spectating and respawn; teams and parties; winner/results delivery, durable backend updates and lobby return. Exercise owner and observer, reversed join order, initial state and later mutations, delayed asset/NetGUID resolution, relevancy and streaming transitions, late joins, repeated and invalid requests, delayed/lost messages and disconnect/reconnect as applicable. Record undefined cases rather than inventing behavior. Original-client compatibility and fidelity to unavailable original-server logic are separate claims.

The opt-in `-FortniteNetworkTrace=<absolute file>` or `FN_NETWORK_TRACE=1` recorder and `runtime_report.py` cover selected server receive/send stages: `invoked` is before `ProcessEvent`, `queued` and `submitted` are local handoffs. None proves successful behavior, acknowledgement, client receipt or application. Replicated properties, generic native calls, Blueprint-only behavior and backend exchanges are outside its coverage. B1 and B3 remain incomplete.

## Work packages

Each package is bounded to its named task; agree file ownership before starting, and only one worker owns native integration/build at a time. Cards in [server_systems](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/tree/main/porting/server_systems) contain findings and designs; inspect the relevant card rather than repeating analysis. Prioritize the open interaction checks above and G8/G9/G10; the historical sequencing below describes scope, not a claim that all earlier work is outstanding.

### A — wire and world entry

A1 handshake (G3), A2 control channel/Welcome (G4), A3 map load and Join (G5), A4 five-minute controllable pawn (G6): recorded results are in the gate table. Retain regressions and unresolved G5 actor spawn issue; see [wire findings](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/A-wire-findings.md), [matchmaking probe](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/notes/MATCHMAKING_PROBE.md) and [match flow](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/D2-match-flow.md).

A1 acceptance was an accepted connection followed by a correctly parsed non-handshake packet; A2 required server `NMT_Welcome` and client Welcome; A3 required Join and loading-screen drop or an exact rejection list; A4 required five minutes walking with HUD, screenshot and both logs. For regressions, capture handshake packets and inspect connection creation/close/connectionless cases; compare bit layout, float timestamp/HMAC input, `SecretId`, sequence, magic header, AES and Oodle against the binary and UE 4.25/4.26. Keep the handshake patch behind `UseFortniteHandshake()` and run `server/smoke_join.sh`. Log Hello version, endian and encryption-token length, never tokens; verify AES acknowledgement and decryption and identify 4.25/4.26 packet differences from the binary. Verify map and game-mode paths, expected Blueprint actors and static-path resolution; keep invented actors off original-client replication. Record checksum, NetGUID and class-resolution failures with client/server values. For connection/readiness regressions enumerate first-minute RPCs and the client-side HUD/loading flags, then fix disconnect reasons in order. These are regression instructions, not a claim that passed gates need reimplementation.

### B — runtime evidence

- **B1:** Extend opt-in tracing beyond the present RPC handoffs to received RPC identity/size/connection, native UFunction calls, skipped undeclared native import names and first use of generated stubs. A trace plus category report is the initial check; establish coverage and client outcomes separately.
- **B2:** Group client network, replication, Fortnite, ability, streaming and load warnings by category, timestamps and example without tokens or account IDs.
- **B3:** Merge traces into a function ledger with first gate and missing/stub/draft/built/verified state, joined to static inventory, manifest and drafts. Neither a ledger nor tracing alone demonstrates behavior.

B1's initial acceptance is JSON-lines tracing from a reconstructed-client join and category counts from `python3 -I porting/server_scope/runtime_report.py <trace>`; log first use of each stub and counts for native calls, not every call. Current selected RPC handoffs do not meet the full requirement. B2 groups `LogNet`, `LogNetPackageMap`, `LogRep`, `LogNetTraffic`, `LogFort*`, `LogAbilitySystem`, `LogStreaming` and `LogLoad` with first/last time and example. B3 owns `server_scope/runtime_required.jsonl` and its README; join `functions.jsonl`, `behavior/MANIFEST.json` and draft records. The ledger covers observed requirements only and is not an exhaustive list of unobserved behavior.

### C — world and data

- **C1:** Validate cooked Athena game mode, state, controller, pawn and playlist loading and default objects; investigate missing native superclass declarations and dependencies.
- **C2:** Audit required Apollo streamed levels, collision, starts, spawners and POIs and determine how streaming is driven. Full root staging is observed, not complete world behavior.
- **C3:** Check playlist class, data tables, safe-zone rows and timing/radius/damage, loot tables and row counts, player and team limits; retain generated evidence and a short summary. Consult C-world and D4 cards.

C1's acceptance is successful loading and default-object construction for `Athena_GameMode`, `Athena_GameState`, `Athena_PlayerController`, `PlayerPawn_Athena`, and `Playlist_DefaultSolo`. Probe hard dependencies and collect `Skipping import Function`, `Could not find class`, `Missing Dependency` and `RF_NeedLoad` errors. C2 records each of the original 87 streamed levels as loaded or failed with first error and server necessity yes/no/unknown, using `streamed_levels_inventory.md` and `map_compatibility.md`; identify whether world managers replicate streaming or it is client-driven. C3 writes its headless playlist report under `generated/gamedata/` and a short `gamedata_summary.md`.

### D — gameplay systems

D0 classified reflected natives; inspect C++-only and protected bodies per system, distinguishing a real effect from a guard or incidental stub call. Triage old drafts as complete, partial, stripped-shell or out of scope before relying on them. Every system starts with the card template below and ends with an original-client scenario.

| WP | Scope and key checks |
|---|---|
| D1 | Login, spawn, team, possession and profile cosmetics. |
| D2 | Game state, warmup, aircraft, safe-zone and end phases, replicated timers. |
| D3 | Bus path, jump, skydiving, glider and landing; protected path requires further recovery. |
| D4 | Inventory, fast arrays, quickbars, grant/equip/drop/stack/ammo. |
| D5 | Ability grants, attributes, activation, effects and cues. |
| D6 | Weapon validation, hits, projectiles, reload, ammo and damage. |
| D7 | Health, DBNO, death, kill feed, placement, spectate and victory. |
| D8 | Pickaxe hits, weak points and resource grants; Fable is handling remote pickaxe research. |
| D9 | Building placement, costs, support, edit, repair and destruction. |
| D10 | Loot tables, chest/floor/supply-drop rolls and pickup spawning. |
| D11 | Storm phases, shrink and damage. |
| D12 | Vehicles, water and ziplines; spawner and movement receive path need recreation. |
| D13 | Season 12 AI, henchmen, bosses, vaults and navigation/behavior assets. |
| D14 | Consumables, traps and throwables. |
| D15 | Teams, revive, reboot, markers and chat. |
| D16 | Match stats, XP, quests and backend results. |
| D17 | Replication graph, relevancy and dormancy for scale; not required for a first match. |

D0 records for each captured and engine-called body its address, stub or protected destination, whether that call is the main effect or incidental, and notes; classify the bodies needed for D1–D11 as R, D or X. Extend reflected coverage to C++-only code and protected paths, and re-run the guard-only rule. D-triage records each draft as complete (callees named and present), partial (missing helpers listed), stripped-shell or out of scope; do not silently promote draft bodies to runtime proof.

System leads: D1 has the 59 engine-called override addresses (their old names were shifted); D2 and D11 use the R1/R2/R5/R6 match and storm cards; D3 uses the R1 and protected skydiving work; D4/D5 use the C-world and D5 cards; D6/D7 use D6 and R3; D8–D10 use D4/D5/R4 and the G8 combat/loot cards; D12–D14 use D14-D16 vehicles/AI/quests; D15–D16 use the backend and G9 cards. Card numbering differs from WP numbering: follow the topic, not the number. After baseline login/phase/ability/inventory/storm/aircraft, validate loot, combat, elimination, harvesting, building, squads and results; schedule vehicles and AI after first playable match and scaling work later. The current observed gaps in the interaction coverage take priority over historical ordering.

### Integrated baselines and remaining diagnostics

- **K1 — original constructor defaults:** integrated and applied at startup. The original stores exposed missing replication defaults and sentinels, including `LastSafeZoneIndex = -1`, `MaxPlayerStructures = -1`, building permission flags and aircraft/end-game time sentinels. When changing the extraction or application, check property-width splitting, conditional stores, inherited CDO order and removal of superseded hand-written stand-ins; verify the application log and G6/G7 regressions. The historical instruction to wire K1 is complete, not a current task.
- **K2 — Blueprint pawn baseline:** the original Blueprint pawn path and dedicated-server animation-decode workaround are integrated. The native parent lacks the original animation Blueprint; the server skips unsupported cooked animation decoding, while clients render their own animation. Verify idle, run, pickaxe and remote-observer animation in the relevant scenarios; that remaining parity work does not reopen the completed integration baseline.
- **Building placement diagnostic:** if the client preview remains red, inspect client placement check `0x14236e470` (controller virtual `+0x1a20`): result 5 is structure cap (`0x141ea12b0`); 6 is class/controller predicate `+0x1968`, flag `+0x1a48`, or a disallowed location tag; 4 can mean missing client-side `StructuralSupportSystem` (`AFortGameStateZone+0xb60`), missing prerequisites/CDO, or an initialized structural grid rejecting the transformed candidate as out of bounds; capture the actual branch rather than infer it from result 4 alone; 3 is support/collision (`0x141c664b0` → `0x141c66f50`); 7–10 are layout requirements (`+0xe14..e16`). Compare the reported double-wide ghost to one wall's width. Validate `ServerCreateBuildingActor` against the class named by the client's `AllPlayerBuildableClasses` handle (built client-side by `0x141e92db0` / `0x141df9620`), not a held-tool stand-in. These are leads to verify, not evidence that placement works.

The named PlayerState ability-system component and attribute sets must match original default-subobject names and flags or replication may populate a second object while the client HUD reads its empty original. The equip path also needs `ClientInternalEquipWeapon` (`0x142a16c90`) alongside `CurrentWeapon`; the existing call does not establish remote attachment parity. Fortnite's extended gameplay-effect context differs from stock; the observed tag-dictionary fix avoided earlier cue serialization errors in the cited run, but does not prove all GAS paths. For server crashes use matching symbols and distinguish UE's `SIGTRAP` ensure from the actual crash; `-FortniteSpawnTestPawn` can reproduce pawn startup without a client.

### E — backend

E1 trusted websocket TLS; E2 registration, admission, heartbeat and result integration; E3 XMPP presence/party/push; E4 two-client party and possible beacons; E5 12.60 catalog/content/calendar/keychain; E6 progression and quest events; E7 gifting/friends/stats/leaderboards (gifting deferred by request); E8 launcher/AppES and G11; E9 cloud-storage hotfixes. The backend table above states the tested scope; see [backend remaining](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/E-backend-remaining.md) and [backend README](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server/README.md).

For E1, determine why libwebsockets rejects the local certificate, test trusted local CA or a diagnostic alternative and remove plaintext dependence only when demonstrated. E2 covers address/port/playlist/build registration, heartbeats, start/end state, key handoff and durable results; its full client-to-match-to-profile round trip is the acceptance. E3 needs TLS/auth/presence, party rooms and MCP push; E4 requires actual two-client party behavior and a beacon decision. E5 records price provenance, historical storefronts and calendar rather than treating inferred prices as fact. E6 connects native events and results to XP, levels, challenges and style tokens. E7 follows client-visible needs and the user's gifting deferral. E8 tests launcher/AppES and unchanged-client criterion separately from the supported launcher. E9 evaluates minimal cloud hotfixes including client configuration.

### F — project documentation

F1 label stale documents and maintain this page as canonical; F2 move scattered findings into probe/protocol reports; F3 switch treemap input to the runtime ledger only when its coverage supports it. Until then the native tile remains a static estimate.

## Research card index

Before implementation read the card named for the system. [Wire A](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/A-wire-findings.md) covers packet and control-channel decisions; [D server-code findings](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/D-server-code-in-client-findings.md) corrects the shifted engine-override names. [D2 match flow](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/D2-match-flow.md), [D3 session](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/D3-dedicated-session.md), [D4 data](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/D4-game-data.md), [D5 stripped RPCs](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/D5-stubbed-rpcs-and-recreation.md), [D6 elimination](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/D6-combat-and-elimination.md), [C world and abilities](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/C-world-classes-and-abilities.md), [vehicles/AI/quests](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/D14-D16-vehicles-ai-quests.md), [G11](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/G11-removing-client-patches.md), and [backend E](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/E-backend-remaining.md) supply the designs. [R1 warmup/aircraft](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/R1-warmup-and-aircraft-code.md), [R2 storm](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/R2-safe-zone-code.md), [R3 end game](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/R3-elimination-and-match-end-code.md), [R4 readiness/build/interact](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/R4-readiness-build-interact-code.md), [R5 playlist and phases](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/R5-playlist-setup-phase-handler-receipts.md), and [R6 playlist trigger/storm](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/R6-playlist-trigger-storm-table-storm-damage.md) refine phase order and runtime dependencies. In particular, phase values are Warmup 2, Aircraft 3, SafeZones 4, EndGame 5; R4 identifies building placement as only a surviving guard despite a nonempty body. Trust the later specific card over older summaries.

## System cards and recovery rules

Classify behavior as R (recover client code), D (load and execute pak data/Blueprints), or X (recreate stripped/protected server behavior or backend). For X answer: what client sends; what it must observe; local prediction; driving data; surviving validation, helpers and fragments; Blueprint events/delegates; resource/ammo/limits/cooldown invariants; and a specific vanilla-client test. Prefer the 12.60 executable, paks and live client evidence, then public UE 4.24–4.26 source; other-version headers are names only, and community material is a lead requiring verification. Check callees and server-only branches even when a body exists. The [D5 sweep](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server_systems/D5-stubbed-rpcs-and-recreation.md) and R4 card correct earlier building assumptions.

Save each concise card at `porting/server_systems/<Dn>-<name>.md`: gate; client-to-server RPC, args, timing, exec/implementation addresses, bucket and draft; server-to-client property or RPC, class, type, condition, handler and consumer; server-only functions, addresses, callers, bucket and state; assets/tables; Blueprint events; recreation answers; test action, expected screen and server log; open questions. Use reflection/native function dumps, replication conditions, captures, draft notes, sweep and `cue4inspect --function-report`.

## Worker rules and reporting

Work one bounded package with explicit file ownership. Label claims `observed` (run/log), `binary` (address), `data` (asset), `source` (file/line), `inferred` (basis), or `guess`; never present guesses as facts. If incomplete, report what was tried, observed and the next concrete step. Keep evidence logs, pcaps and screenshots in ignored `porting/generated/`; commit only code, docs and small JSON. Use the AES key only through `--key-file`; never print or commit it or search for other credentials. Bound searches and log reads. Check UDP with `ss -lun`, terminate by PID, wait for logged builds, stage specific Git paths, avoid directory-wide checkout and push fast-forward only. Treat downloaded archives and analysis projects as untrusted; run Python readers with `-I`.

```text
WP: <id>            Result: done | partial
What I changed: <paths>
What I observed: <facts with evidence labels and log paths>
Gate impact: <gate or none>
Follow-ups: <new tasks, one line each>
```

After a vanilla-client run, record a dated finding in the relevant probe, update this page's single gate table, and derive numbers from their source. Regenerate only the treemap with `python3 -I porting/progress/server_first/refresh_wiki.py /opt/fortnite/fortnite-12.60-wiki`. Workers do not commit; integration and review belong to the orchestrator. Current delegation: `gpt-6-luna` medium for small read-only tasks, `gpt-6.1-terra` medium/high for regular work, `gpt-6.1-sol` medium for very complex tasks, `fork_turns: "none"`.

## File map and commands

Repository: `/opt/fortnite/FortniteClient-12.60-CL-13477524`; paths below are under `porting/`. [Backend README](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server/README.md) and `server/EVIDENCE.md` describe routes and evidence; `server/backend.py`, profile, account, matchmaking and XMPP services implement them. `run_original_client.sh`, `tools/vanilla_play_run.sh` and `tools/second_client.sh` run clients; `generated/runs/` contains local evidence. `native/FortniteLinux.uproject`, `native/Source/FortniteGame/`, generator policies, `behavior/MANIFEST.json`, and `patches/ue425-*.patch` hold server code and engine changes. Engine source is `/opt/fortnite/UnrealEngine`; 4.26 at `/opt/fortnite/UnrealEngine4260` is reference only.

`generated/reflection/`, runtime image `generated/dump/FortniteClient-Win64-Shipping.runtime.exe`, `generated/protected-analysis-20261110/`, `replication_conditions.json`, `engine_trace/`, `server_scope/string_names.json`, `server_scope/local_model/`, `server_systems/` and [tools README](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/tools/README.md) support recovery. Extracted content is `/mnt/vibrato/fortnite-extracted-full/FortniteGame/Content`; playlists, Athena Blueprints, safe-zone, aircraft, items and balance data live there. `cue4inspect` inspects assets. Other-version SDK dumps under `/opt/fortnite` are naming references only. `master_plan.md`, `REMAINING_WORK.md` and old entitlement/direct-connect blocker notes are historical, not current status.

Build and stage with `porting/tools/build_server.sh --stage`; run vanilla scenarios with `porting/tools/vanilla_play_run.sh` and wait with `porting/tools/wait_run.sh`. Backend tests: `python3 -I porting/server/tests/test_services.py`. For dedicated-server debugging, use matching staged debug symbols and gdb `handle SIGTRAP nostop noprint`; the UE ensure trap is not itself the crash. Check `MatchFlow`, `Inventory`, `Building`, `Health`, `EndGame`, connection-close and client network/streaming warnings. `rd.py ADDR Class --exact`, `off.py`, `learefs.py`, `callers.py`, asset tools and the capture cache are useful bounded research tools. The original defaults are already applied; named default subobjects, Blueprint pawn class, server animation decode workaround, engine checksum compatibility and Fortnite GAS serialization remain important diagnostic lessons. Bind missing RPC overrides via `SetNativeFunc` until real bodies are integrated. Stage dependencies carefully and validate the staged server; current strict closure staging supersedes older blanket staging advice.

### Detailed paths and run checks

Backend implementation: `server/oauth_service.py`, `account_service.py`, `profile_service.py`, `profile_defaults.py`, `catalog.py`, `local_currency.py`, `season12_rewards.py`, `repair_season12.py`, `party_service.py`, `chat_service.py`, `frontend_stubs.py`, `content_service.py`, `cloudstorage_service.py`, `matchmaking.py`, `local_ws.py`, `probe_server.py`, `tests/test_*.py`, and `smoke_matchmaking.py`. `server_surface.md`, `MATCHMAKING_PROBE.md`, `direct_connect_results.md` and `original_client_net_protocol.md` record observations; some old blocker paragraphs are superseded. The original client runner starts the backend in a private network namespace; the old direct runner is largely superseded. Client diagnostic patches are `server/patch_curl_verify.py`, `patch_appes_diagnostic.py` and `patch_oodle_min_size.py`.

Native sources include `FortniteGame.cpp`, `Private/FortniteAthenaGameplay.cpp`, generated classes, `native/Config/DefaultEngine.ini`, `gen_native_classes.py`, `promote_native_classes.sh`, `generator_policies/`, `behavior/<Class>/<Fn>.inc`, engine patches and `server/smoke_join.sh`. Never hand-edit generated class output. `generated/wine-prefix/` holds the Wine prefix and loose Engine.ini. Reflection inputs include `native_funcs.json`, `class_checksums.json`, `generated/thunk-table/final3.json`, decompiles and class-vtables; `virtual_slots.py` and `behavior/vtable_lookup.py` resolve slots. The name index is `server_scope/string_names.json`; the local capture package is `/opt/fortnite/local-model-package/` and Ghidra is under `/opt/fortnite/ghidra-projects` and `/opt/fortnite/ghidra-install`. Content includes Athena playlists, composite game data, Blueprints, safe-zone/aircraft/supply-drop/item/balance data and `generated/DefaultEngine.ini`; encrypted-pak tools accept `--key-file`.

A reusable solo smoke run (run from repository root; replace the run directory after the runner prints it):

```bash
porting/tools/build_server.sh --stage
FN_RUN_LABEL=apollo-smoke FN_RENDERER=dxvk FN_LP_NUM_THREADS=4 \
FN_SERVER_MAP=/Game/Athena/Apollo/Maps/Apollo_Terrain \
FN_SERVER_URL_OPTS='?RequiredPlayers=1' \
FN_SERVER_ARGS='-FortniteSkipUnconvertedLegacyShaderMaps -FortniteTolerateNeedLoadDependencies -FortniteSkipEngineClassNetChecksum -FortniteWarmupSeconds=20 -FortniteSafeZoneTimeScale=0.1 -FortniteBlueprintPawn -FortniteNoServerAnimDecode' \
porting/tools/vanilla_play_run.sh 1800 &
porting/tools/wait_run.sh porting/generated/runs/<run-directory> 'landed|UNetConnection::Close' 900
```

Replace `<run-directory>` with the actual run directory before executing the wait command; inspect the launch arguments, map and result rather than treating the wait match as acceptance. Set `FN_ACTIONS` for the intended client inputs; add `FN_SECOND_CLIENT=1`, an isolated `FN_STATE_DIR` and two-player URL options for a two-client scenario.

The stage command logs to `generated/builds/`. The vanilla runner accepts `FN_RUN_LABEL`, `FN_RENDERER`, `FN_LP_NUM_THREADS`, `FN_SERVER_MAP`, `FN_SERVER_URL_OPTS`, `FN_SERVER_ARGS`, `FN_ACTIONS`, `FN_SECOND_CLIENT`, `FN_STATE_DIR`, and `FN_NETWORK_TRACE`; use the current runner documentation and inspect its exact resulting launch command and map before accepting a run. `?RequiredPlayers=1?PauseWarmup` holds warmup for testing; use two required players for a two-client scenario. `FN_SERVER_LOG_CMDS` controls extra logging. DXVK/lavapipe startup can take several minutes and may crash intermittently; wait for run completion, and use screenshots and both logs as appropriate. The original run guide's `xdotool` and `ffmpeg` capture can be used on the active X display; do not expose secrets in logs. Completed large logs/pcaps may be removed only after findings and required evidence are retained. Original constructor values were recovered with `tools/ctor_defaults.py`; verify default subobject names and `RF_DefaultSubObject`, Blueprint pawn animation, engine class checksums and gameplay-effect wire format before attributing visible failures to gameplay code. Preserve the distinction between a missing client asset, a replication failure and an unimplemented authority lifecycle.

Other research leftovers: inspect playlist copy `0x1419b47b0`; place setter `0x141a5a880`, `0x141962af0`, `0x1419fc560`, `0x141988940`, `0x1419a9580`, `0x1419ae490`, `0x1419797b0`, and plugin callbacks `0x1419a42b0` / `0x1419a4830`. Use `rd.py ADDR Class --exact` when the start is known, `off.py Class 0xOFF` for inherited property offsets, `learefs.py 0xADDR` for address references and the decompile cache under `/opt/fortnite/local-model-package/captures/`.

## Open decisions

Defaults: allow loose client config/hotfixes with the executable on disk unchanged; retain necessary diagnostics while pursuing the separate G11 criterion; pursue solo BR first, then squads, deferring Creative, Save the World and tournaments; pause bulk low-confidence draft generation until system triage and runtime evidence establish value. Research leftovers include the guard-only RPC sweep, playlist-to-GameState copy at `0x1419b47b0`, and unresolved helpers listed in the [immutable historical plan snapshot](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/f5e3cf77/porting/SERVER_FIRST_PLAN.md). The snapshot's older status and handoff are superseded by this page.
