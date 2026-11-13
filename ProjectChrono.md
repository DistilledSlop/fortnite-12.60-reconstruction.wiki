# ProjectChrono

ProjectChrono is a lightweight Windows launcher for the original Fortnite 12.60 client (CL 13477524) and the reconstructed local backend. Its modern interface brings game files, account settings and local server configuration into one window.

**Status: G11 remains open.** The original client reaches helper readiness and has made successful HTTPS telemetry requests, but currently crashes during startup before account login. Login, friends, parties, lobby and WebSocket flows have not been validated end to end. Native Windows end-to-end testing is still pending.

![ProjectChrono launcher showing its settings and Play button](https://raw.githubusercontent.com/wiki/DistilledSlop/fortnite-12.60-reconstruction/assets/projectchrono/launcher.png)

*The actual ProjectChrono interface, captured under Wine on Linux.*

## Build and set up

1. With MinGW-w64 installed on Linux, run `bash porting/local_client/build.sh` from the repository root. The output is in `porting/generated/local-client-tools/`.
2. Put `ProjectChrono.exe`, `FortniteLocalHelper.dll` and `local-server.ini` beside the installation's `FortniteGame` directory, or browse to the full shipping executable in the launcher.
3. Supply the backend's **public** CA certificate as `server-ca.pem`. Keep the server's private key private. The backend must already be running on TLS port 443 with certificates valid for the original service hostnames; the launcher does not start it.
4. Select the backend IPv4 address and local account, then choose **Play**. Play saves the settings and launches the client. Use **Open log** for helper setup diagnostics.

![ProjectChrono validation message in the launcher](https://raw.githubusercontent.com/wiki/DistilledSlop/fortnite-12.60-reconstruction/assets/projectchrono/validation.png)

*Missing-file validation in the launcher. Play becomes available again after the error.*

## How local mode works

Before starting the client, ProjectChrono validates the public CA and adds it to the current Windows user's Trusted Root Certification Authorities store. This trust-store change persists for that account, so use only a CA controlled by your backend. Certificate chain, hostname and public-key pin checks remain enabled.

The launcher starts the shipping executable directly without an EAC or BattlEye wrapper and loads a helper into the child process. The helper redirects supported service lookups and adjusts the six known domain pins in process memory; the original executable on disk is unchanged. This is an explicitly patched local mode. It also includes an AppES exit diagnostic, which does not establish successful entitlement verification. Unsupported executable layouts are rejected.

The launcher reports helper readiness separately from whether the game process is running. Neither a running process nor helper readiness proves a successful login. See the [source and README](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/tree/main/porting/local_client) for build details and current limitations.
