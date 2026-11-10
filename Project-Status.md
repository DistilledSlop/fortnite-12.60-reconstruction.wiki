# Project status

The dashboard snapshot identified by `888d5a72` (2026-11-05) estimates 29.1% overall effort and 13.9% for Maps and World. These effort-weighted figures combine different evidence bases and are not a measure of playable completion. The four acceptance milestones are open:

1. Reach the main menu with feature parity to the 12.60 original.
2. Join a lobby on the reconstructed server.
3. Matchmake to the reconstructed UE dedicated server.
4. Play a full match with audio and visuals working.

Historical focused probes include a Linux client/server join on the Apollo persistent map and converted terrain tiles. Those tests do not establish original streamed-island fidelity or Fortnite gameplay. Source work on wind audio is integrated but its tick is not live; source changes alone are not runtime evidence. Builds and runtime checks are being batched; check the current repository evidence before treating any new source as validated.

The dashboard counts source snippets separately from actual function bodies. A count of 3,997 snippets must not be presented as 3,997 recovered bodies. Reflection checksum parity is an offline structural check, not proof of runtime behavior.

[Current dashboard and methodology](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/README.md#progress-dashboard) · [Progress model](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/tree/main/porting/progress) · [Map evidence](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/map_compatibility.md)

**Update 2026-11-10.** The original client now signs in against the local backend, reaches the locker, and completes matchmaking through ticket, websocket, session assignment, key fetch and the join request; it then sends UDP to the dedicated server, which rejects its 25-byte initial handshake, so no game-world join has happened. The AppES launcher check is worked around with an in-memory diagnostic patch, not solved. For the server-first native-function work, 1,006 of 1,373 required server functions are ported or proposed (73.3%: 571 ported earlier plus 435 proposed of the 802 now being recovered; the proposals are not built or run); see [Server-first scope](Server-First-Scope-Mockup#native-recovery-progress-updated-2026-11-10).
