# Architecture and recovery pipeline

```mermaid
flowchart LR
  P[Supplied 12.60 packages] --> I[Local index and extraction]
  I --> R[Reflection evidence]
  R --> G[Generated native classes]
  O[Original client analysis] --> B[Recovered behavior snippets]
  B --> G
  I --> A[Asset conversion]
  G --> U[UE 4.25 Linux client and dedicated server]
  A --> U
  L[Local backend services] <--> U
```

This diagram describes the reconstruction workflow, not proof that every path works end to end. Reflection-derived classes and offline checksum checks address structural compatibility; behavior snippets re-express recovered code. Asset conversion and cooked-package compatibility are separate workstreams. The original Windows binary under Wine serves as an analysis oracle.

The Python backend provides local stand-ins for account, profile, party and other services. The dedicated game server is a separate UE target. The supplied client, engine checkout, extracted assets and keys are local inputs and are not stored in the repository.

[Repository overview](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/README.md#how-it-is-built) · [Native build harness](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/tree/main/porting/native) · [Asset pipeline](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/tree/main/porting/asset_pipeline) · [Backend](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/tree/main/porting/server)
