# ProjectChrono

ProjectChrono is a lightweight launcher for the original Fortnite 12.60 client (CL 13477524) and the reconstructed local backend (`ProjectChrono.exe` on Windows, and a matching native Linux Qt 6 build `ProjectChrono` that runs it inside a Wine or Proton prefix). Its interface brings game files, account settings, Linux runtime selection and local server configuration into one window.

**Status: secure local login and two-client social flows work in Wine probes, and native Linux launch with Proton (`GE-Proton11-12`) logs into the local backend cleanly.** ProjectChrono reaches the original client’s frontend, authenticates a local account and connects its TLS WebSocket/XMPP session. Verified client UI flows include friend acceptance and online presence, party invitation and acceptance with captain confirmation, promotion, ready-state updates, whisper and party chat, and kicking. Brutus’s faction mission can also be accepted and switched through the original client. Native Windows, remaining social edge cases, voice transport and full match gameplay still need end-to-end validation. The historical G11 gate requiring no in-memory patches remains open; this is the user-authorized patched local mode.

![ProjectChrono launcher showing its settings and Play button](https://raw.githubusercontent.com/wiki/DistilledSlop/fortnite-12.60-reconstruction/assets/projectchrono/launcher.png)

*The Windows ProjectChrono interface, captured under Wine on Linux.*

![ProjectChrono native Linux launcher with Wine and Proton runtime selection](https://raw.githubusercontent.com/wiki/DistilledSlop/fortnite-12.60-reconstruction/assets/projectchrono/launcher-linux.png)

*The native Linux Qt 6 build (`ProjectChrono`), showing the `LINUX RUNTIME` card for Wine and Proton prefixes.*

## Build and set up

1. With MinGW-w64 (and optionally `qt6-base-dev` for the native Linux build) installed on Linux, run `bash porting/local_client/build.sh` from the repository root. The output is in `porting/generated/local-client-tools/`.
2. Put `ProjectChrono.exe`, `FortniteLocalHelper.dll` and `local-server.ini` (plus `ProjectChrono` for native Linux) beside the installation's `FortniteGame` directory, or browse to the full shipping executable in the launcher. On Linux, select Wine or Proton and the target prefix in the `LINUX RUNTIME` card.
3. Supply the backend's **public** CA certificate as `server-ca.pem`. Keep the server's private key private. The backend must already be running on TLS port 443 with certificates valid for the original service hostnames; the launcher does not start it.
4. Select the backend IPv4 address and local account, then choose **Play**. Play saves the settings and launches the client. Use **Open log** for helper setup diagnostics.

![ProjectChrono validation message in the launcher](https://raw.githubusercontent.com/wiki/DistilledSlop/fortnite-12.60-reconstruction/assets/projectchrono/validation.png)

*Missing-file validation in the launcher. Play becomes available again after the error.*

## How local mode works

Before starting the client, ProjectChrono validates the public CA and adds it to the current Windows user's Trusted Root Certification Authorities store. This trust-store change persists for that account, so use only a CA controlled by your backend. Certificate chain, hostname and public-key pin checks remain enabled. An isolated test using an untrusted server certificate with the same hostnames was rejected with SSL certificate errors and no login.

The launcher starts the shipping executable directly without an EAC or BattlEye wrapper and loads a helper into the child process. The helper redirects supported service lookups and adjusts the six known domain pins in process memory; the original executable on disk is unchanged. This is an explicitly patched local mode. It also includes an AppES exit diagnostic, which does not establish successful entitlement verification. The helper waits for this launch’s unique session token and frontend marker in the normal client log before applying AppES. This prevents old logs from triggering the patch during protected startup. Setup requires the default client log location; custom log locations are not yet supported. Unsupported executable layouts are rejected.

The launcher reports helper readiness separately from whether the game process is running. Neither a running process nor helper readiness proves a successful login. See the [source and README](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/tree/main/porting/local_client) for build details and current limitations.


## Rendered lobby

![ProjectChrono launches the original Fortnite client into a fully rendered lobby](https://raw.githubusercontent.com/wiki/DistilledSlop/fortnite-12.60-reconstruction/assets/projectchrono/lobby.png)

*The original client after secure local login through ProjectChrono, rendered with DXVK under Wine. The character, lobby background and daily challenge are visible. This capture verifies lobby rendering; full match validation remains separate.*

![Original Season 2 Battle Pass room rendered under DXVK](https://raw.githubusercontent.com/wiki/DistilledSlop/fortnite-12.60-reconstruction/assets/projectchrono/battle-pass.png)

*The Season 2 Battle Pass room opens with its agents and challenge table. Brutus’s mission activation and switching are verified below; the other agents and reward presentation still need original-client validation.*

## Faction missions

![Brutus's Ghost mission shows In Progress after switching from Shadow in the original client](https://raw.githubusercontent.com/wiki/DistilledSlop/fortnite-12.60-reconstruction/assets/projectchrono/faction.png)

*Brutus’s final Ghost mission after switching from Shadow through the original client. Both native requests returned HTTP 200 and the selected mission displayed IN PROGRESS. This probe used an eligible test profile; gameplay-earned completion and reward presentation remain unverified.*

## Build your Maya

![The original client confirms Maya’s permanent hairstyle upgrade](https://raw.githubusercontent.com/wiki/DistilledSlop/fortnite-12.60-reconstruction/assets/projectchrono/maya-hairstyle.png)

*Maya’s hairstyle upgrade completed through the original game UI and now shows UPGRADE FINALIZED.*

![Maya’s custom scarf color is finalized in the original client](https://raw.githubusercontent.com/wiki/DistilledSlop/fortnite-12.60-reconstruction/assets/projectchrono/maya-scarf.png)

*The custom color picker also saves and finalizes the scarf. Both upgrades and preview saving returned HTTP 200. The lobby displayed the chosen appearance again after restarting both the backend and client. These captures use an eligible test profile; earning the keys through native gameplay remains unverified. Backend [commit 9e04cda4](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/commit/9e04cda4) passed 370 tests.*

## Two-client verification

![Two original clients share a party through the local backend](https://raw.githubusercontent.com/wiki/DistilledSlop/fortnite-12.60-reconstruction/assets/projectchrono/party.png)

*The original client shows the second player in its party after a native invitation, acceptance and captain confirmation. These tests use Wine’s builtin graphics for fast UI checks, so the 3D lobby background is black.*

![The original client receives a whisper and a party message](https://raw.githubusercontent.com/wiki/DistilledSlop/fortnite-12.60-reconstruction/assets/projectchrono/chat.png)

*The receiving client shows the new leader, their ready state, a whisper and a party chat message. Backend [commit 1572fd35](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/commit/1572fd35) also passed 313 backend tests. Full backend and match validation remains pending.*
