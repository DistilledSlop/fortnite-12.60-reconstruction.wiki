# Backend and local services

The project reconstructs Fortnite Chapter 2 Season 2 as an Unreal Engine project; the supplied 12.60 Windows client is a reference used in the current development environment. The Python backend is a local stand-in for service calls, separate from the native UE dedicated server. It is not the original production service or a complete gameplay server. See the [backend guide](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/porting/server/README.md) and [observed client service surface](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/9880716d/porting/server_surface.md).

## Run and inspect

From the repository root, with Python 3:

```sh
python3 -I porting/server/probe_server.py --stub --port 8080
python3 -I porting/server/backend.py --routes
python3 -I porting/server/backend.py --commands
python3 -m unittest discover -s porting/server/tests -p 'test_*.py'
python3 -I porting/server/smoke_matchmaking.py
```

The first command serves the local dispatcher. Optional `--state-dir DIR` stores local state; `--cloudstorage-dir DIR` supplies system files. The route and MCP command listings include evidence labels; use the [endpoint evidence table](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/9880716d/porting/server/EVIDENCE.md) to distinguish observed behavior from guesses. The test suite exercises HTTP routes, while the matchmaking smoke test covers a service sequence; neither establishes gameplay parity.

`backend.py` dispatches to OAuth, accounts, profiles, parties, content, cloud storage and matchmaking services. MCP profile commands are revisioned and run atomically. Friends, requests, blocks and private nicknames persist locally; the XMPP service carries presence, whispers, party chat and service notifications. Parties remain process-local and voice conferences are unimplemented. The Python services remain separate from the UE game-session implementation. A native client/server probe reached UE login and join on `FortniteEmptyDedicated`, a narrower result than full Fortnite networking or gameplay. [Service inventory and probe results](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/9880716d/porting/server_surface.md).

## Local identity and requests

The local service selects an account by username without a password, entitlement check or anti-cheat. `POST /account/api/oauth/token` accepts form fields `grant_type=local_username` and `username=<name>`; the exchange-code transport also accepts `grant_type=exchange_code` with `exchange_code=local-username:<name>`. Names are trimmed, must be 1–64 printable characters, and are matched case-insensitively. The same name selects the same local identity; separate names have separate profiles and cloud files. Persistence across service restarts requires configured state storage. This is local identity selection, not identity verification. [Account implementation](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/9880716d/porting/server/account_service.py), [OAuth implementation](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/9880716d/porting/server/oauth_service.py).

The original-client analysis harness can select an identity with `porting/run_original_client.sh --username "Name"`; the original executable may still stop at its launcher entitlement gate. A captured mock-service sequence includes client credentials, version check, exchange-code login, account lookup, `tryPlayOnPlatform`, lightswitch, profile `QueryProfile` and keychain. These observations do not establish a complete startup sequence or a successful rebuilt-client login. The handwritten frontend account integration and its limitations are described in [Frontend and account flow](Frontend-and-account-flow).

## Current lobby and progression work

The local backend implements all 100 Season 12 weekly missions, their XP and bundle-token rewards, and source-backed schedule entitlement for free accounts at `ClientQuestLogin`. Date gates require an explicitly configured season anchor. The nine Maya quests also award their final bundle token; login repairs older completed profiles with a durable receipt. Location Domination adds 60 cooked stages in 20 chains with XP, successor grants and feat/bundle tokens; login repairs missing successors without replaying rewards. Its separate stage/reward and terminal-chain/UI counters are an explicit local inference. Season 12 login now also grants the cooked free `AthenaRewardGraph:S12_HeroSelections` entitlement, using recovered client defaults as explicit local initial state and preserving existing graph attributes and the separate paid purchase token. Permanent Maya customization, faction selections and other seasonal quest families remain unfinished. Trusted quest events must already satisfy the cooked gameplay conditions; native gameplay emission is still required.

Party reconnect restores a disconnected membership without duplicating the roster, using the recovered `MEMBER_CONNECTED` notification. Explicit disconnect now identifies the previous connection and time through `MEMBER_DISCONNECTED`. Two original clients now reached their lobbies simultaneously and displayed each other online. Native invite metadata and ping fields now follow the recovered serializers/readers. A new invitation returned 204, the receiver decoded PING and InitialInvite, and its original lobby displayed the invitation with ACCEPT/REJECT controls. ACCEPT then failed in QueryPartyJoinabilityById after GET 200, before any join POST. Member metadata updates now use their own revision domain to avoid silently invalidating party writes; this local policy retains stale-write protection. G1 remains mostly passed, G10 remains not passed, and G11 remains open. Gifting is deferred by request.

Validation on 2026-11-12: the combined Python backend suite passed 283 tests, covering these changes along with the retained service regressions. Original-client UI verification remains separately tracked in the server-first scope.

The original client populated both banner grids, saved StandardBanner15 / DefaultColor20 (200), and displayed the pink heart in its lobby. The backend now grants 31 standard icons and 44 default colors as a local starter policy and repairs missing common-core items; full client/backend restart preserved the selected banner. Original entitlement parity remains unverified. Original preset creation and switching also returned CopyCosmeticLoadout 200; preset deletion is still unverified. MarkNewQuestNotificationSent also returned 200 and the earlier error modal was absent.

StatsV2 batch queries now use the recovered root-array response and requested owner/stat/date filters over committed match results. Both original clients submitted the batch query successfully (200); displaying nonempty Career results still requires client verification.
