# Reconstruction screenshots

The latest captures show the reconstructed Unreal Engine project as it currently runs. Rough rendering and missing world detail are visible.

## Apollo after a local server join — November 5, 2026

![Current reconstruction: Apollo terrain after joining a local server](https://raw.githubusercontent.com/DistilledSlop/fortnite-12.60-reconstruction/main/docs/screenshots/2026-11-05/apollo-network-current.png)

The freshly built Linux client joined the reconstructed dedicated server and rendered this Apollo terrain view using software Vulkan. The landscape, sky and distant water are visible; terrain materials and world objects remain unfinished. This is a current checkpoint, not an after-image of a completed original-material restoration or evidence of native streaming parity. [Capture details](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/docs/screenshots/2026-11-05/apollo-network-current.provenance.json).

## Fresh aerial views — November 5, 2026

These standalone views use the same freshly built reconstructed client as the server-join ground view, but were captured from different camera positions in a separate session. They are not older or before-material-fix images. The capture reports 61 converted terrain meshes. White tiles, shiny terrain, sparse objects and missing streaming packages remain; these images do not establish original material or streaming parity. [Capture details](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/docs/screenshots/2026-11-05/apollo-aerial-current.provenance.json).

![Current angled aerial view of reconstructed Apollo](https://raw.githubusercontent.com/DistilledSlop/fortnite-12.60-reconstruction/main/docs/screenshots/2026-11-05/apollo-aerial-current.png)

![Current overhead view of reconstructed Apollo](https://raw.githubusercontent.com/DistilledSlop/fortnite-12.60-reconstruction/main/docs/screenshots/2026-11-05/apollo-overhead-current.png)

<details>
<summary>Earlier captures for comparison</summary>

Fresh captures from the reconstructed Unreal Engine project. Rough rendering is shown as it currently appears.

## Root layout — November 5, 2026

![Reconstructed Root layout with partially rendered notification panels](https://raw.githubusercontent.com/DistilledSlop/fortnite-12.60-reconstruction/main/docs/screenshots/2026-11-05/root-layout.png)

The fresh Linux client renders notification panels, text, icons and the voice-channel panel from the original cooked UI assets through reconstructed project code. The panels overlap, input labels remain unresolved and most of the viewport is black. This diagnostic attachment does not establish a working lobby or username sign-in flow.

Captured November 5, 2026 UTC at 1280×720 using software Vulkan. Client built from source revision `6d0f22d80d86c788a1df18cf2c5c4130505d83ac`; the client build passed. [Capture provenance](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/docs/screenshots/2026-11-05/provenance.json).

## Apollo terrain preview — November 5, 2026

Fresh standalone captures from the same reconstructed client build. The runtime spawned all 61 staged terrain meshes. These shots show the terrain preview; buildings, vegetation and gameplay are missing, with visible white patches, seams and incomplete materials. They do not establish native landscape streaming parity. Both client and dedicated-server builds passed; these captures are standalone, not a network join test.

![Ground-level terrain and sky](https://raw.githubusercontent.com/DistilledSlop/fortnite-12.60-reconstruction/main/docs/screenshots/2026-11-05/world-initial.png)

Ground-level view of the terrain and sky.

![Elevated view of reconstructed terrain](https://raw.githubusercontent.com/DistilledSlop/fortnite-12.60-reconstruction/main/docs/screenshots/2026-11-05/world-opposite.png)

Elevated view showing hills, coastline and unfinished terrain materials.

![Overhead terrain view showing material gaps](https://raw.githubusercontent.com/DistilledSlop/fortnite-12.60-reconstruction/main/docs/screenshots/2026-11-05/world-overview.png)

Overhead view showing river shapes, terrain detail and the remaining white material patches.

## Username sign-in widget — November 5, 2026

![Reconstructed username sign-in widget with restored original Epic logo material](https://raw.githubusercontent.com/DistilledSlop/fortnite-12.60-reconstruction/main/docs/screenshots/2026-11-05/sign-in.png)

The cooked SignInWidget now attaches and renders after restoring the original Epic logo texture material and its seven Slate shaders. This fresh capture shows the username-only field. Button text and emergency-notice layout remain unfinished; the background is black. This diagnostic attachment does not demonstrate account submission or a lobby transition.

Client build from source revision `e0ad5c03352e137a8b9b4bfa6f25bca984dd704b` passed. The earlier material-loading crash is resolved for this captured widget; see the shared [capture provenance](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/blob/main/docs/screenshots/2026-11-05/provenance.json).

The old October Apollo captures and images in `porting/generated/shots` are excluded from this gallery. See [Project status](Project-Status) for implementation estimates and runtime acceptance milestones.

</details>
