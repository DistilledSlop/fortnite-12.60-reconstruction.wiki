# Frontend and account flow

The frontend work reconstructs the original UI and account flow in the Unreal project using the supplied 12.60 client as evidence. Recovered classes, source candidates and diagnostic probes have different evidentiary weight: a source implementation is not automatically compiled or exercised, and a constructed widget alone does not prove usable UI. The [backend guide](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/9880716d/porting/server/README.md) records the current account integration and its boundaries.

## Local username path

The handwritten `ULocalAccountSubsystem` requests the local username grant and loads the authenticated full Athena profile. It publishes account, token and validated profile snapshot together; failure preserves the prior selection. Source adaptations to `UFortSignInWidget` label the first input USERNAME, hide password and forgotten-password controls, and submit on click or Enter. The login-interactions panel selects the credentials child and hides Back, bypassing provider-selection screens for this local flow. The default service origin is `http://127.0.0.1:8080`; `-LocalBackend=http://127.0.0.1:PORT` selects another origin.

These changes are documented as build pending, and the selected snapshot is not yet wired into the game's online login or MCP profile manager. There is no implemented lobby transition or verified rebuilt-client login-to-lobby flow. The original frontend loading path is blocked by cooked-material compatibility. The account snapshot helper creates an owned `FUserOnlineAccount` for a future identity provider but does not change login status or broadcast completion. See [local account details](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/9880716d/porting/server/README.md) and [Backend and local services](Backend-and-local-services).

Original-client static analysis traces sign-in through a native delegate, the credentials handler and `UOnlineAccountCommon::AutoLogin`; those traces do not demonstrate successful local initialization. The local widget adaptation bypasses that original credential dispatch. See the [account callback evidence](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/9880716d/porting/behavior/account_state_callback_runtime/evidence.json).

## Root widget and input work

The director and manager are responsible for selecting, creating and attaching the player's root layout; the [director root candidate](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/9880716d/porting/frontend/director_player_root_runtime/README.md) records recovered selection and creation behavior and identifies incomplete manager lifecycle and callback dependencies. It explicitly does not claim normal startup, compilation or runtime verification. The frontend tree also contains bounded CommonUI activation, button, input and action-routing investigations; consult their individual receipts before treating a candidate as connected behavior.

The opt-in [Root widget instance probe](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/9880716d/porting/frontend/root_widget_instance_probe/README.md) waits for a real startup world, local player and controller, then loads the original Root class and brackets `CreateWidget`. Its verifier distinguishes creation from passing validation and checks ordered phases, Blueprint errors and missing imports. Given a built stage, matching build receipt, and runtime material arguments from a successful Root load receipt, its documented entry point is:

```sh
python3 porting/frontend/root_widget_instance_probe/runner.py --build-results BUILD/results.json --binary STAGE/FortniteLinux --cwd STAGE_ROOT --runtime-args material-runtime-args.json --out FRESH_OUTPUT --timeout 240
```

`--attach` additionally observes viewport attachment across engine frames and removal. Even a successful attachment does not demonstrate original pixels, input routing or authentic startup. Material recovery and actual root loading remain connected problems; see [Assets and materials](Assets-and-materials).
