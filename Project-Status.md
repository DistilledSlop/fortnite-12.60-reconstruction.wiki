# Project status

The dashboard snapshot identified by `888d5a72` (2026-11-05) estimates 29.1% overall effort and 13.9% for Maps and World. These effort-weighted figures combine different evidence bases and are not a measure of playable completion. The four acceptance milestones are open:

1. Reach the main menu with feature parity to the 12.60 original.
2. Join a lobby on the reconstructed server.
3. Matchmake to the reconstructed UE dedicated server.
4. Play a full match with audio and visuals working.

Historical focused probes include a Linux client/server join on the Apollo persistent map and converted terrain tiles. Those tests do not establish original streamed-island fidelity or Fortnite gameplay. Source work on wind audio is integrated but its tick is not live; source changes alone are not runtime evidence. Builds and runtime checks are being batched; check the current repository evidence before treating any new source as validated.

The dashboard counts source snippets separately from actual function bodies. A count of 3,997 snippets must not be presented as 3,997 recovered bodies. Reflection checksum parity is an offline structural check, not proof of runtime behavior.

[Current dashboard and methodology](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/README.md#progress-dashboard) · [Progress model](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/tree/main/porting/progress) · [Map evidence](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/map_compatibility.md)

**Current focus (2026-11-11):** the near-term target is the original, unmodified client playing on the reconstructed backend and dedicated server; full client reconstruction remains the long-term goal. See [Vanilla client on our server: status and roadmap](Server-First-Scope-Mockup) for its gates, what is built, and what remains. That page is the source for the vanilla-client join status and the server-side numbers.
