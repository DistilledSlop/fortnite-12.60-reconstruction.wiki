# Fortnite Chapter 2 Season 2 → Unreal Engine Project

This project reconstructs Fortnite Chapter 2 Season 2 as an Unreal Engine project, with a dedicated server and local backend. The supplied 12.60 client (CL 13477524) is the behavioral reference; Linux is the current implementation target. The goal is login, lobby, matchmaking and a complete match with audio and visuals verified end to end.

**Status:** work in progress. All four runtime milestones remain open. The dashboard snapshot at `888d5a72` estimates overall effort at 29.1% and Maps and World at 13.9%; these are estimates, not playable completion. See [Project status](Project-Status).

![Effort-weighted progress treemap](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/raw/main/docs/progress.svg)

The treemap is the repository's tracked, generated progress visualization. Its current version may advance independently of the snapshot above. [Open dashboard source and data](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/tree/main/docs).

- **[Current focus: vanilla client on our server, status and roadmap](Server-First-Scope-Mockup)**
- [ProjectChrono launcher](ProjectChrono)
- [Setup and local workflow](Setup-and-Workflow)
- [Architecture and recovery pipeline](Architecture)
- [Recovered source and API index](Source-and-API-Index)
- [Project status and milestones](Project-Status)
- [Reconstruction screenshots](Visual-Progress)

The project repository contains new reconstruction code and documentation. Supplied game data, the engine checkout, extracted assets, build artifacts and keys remain outside Git.
- [Documentation](Documentation-Index) — project and source guides grouped by subsystem.
