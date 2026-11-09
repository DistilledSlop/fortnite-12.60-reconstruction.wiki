# Visual progress

Screenshots of the reconstructed Unreal Engine client as it currently runs. Rough rendering and missing detail are shown as captured; click a tile for full size. All images are 1280×720 software-Vulkan captures of the reconstructed client, never of the original game.

## Where it stands

| | |
|---|---|
| **Latest runtime (Nov 9, 2026)** | The Frontend map (`/Game/Maps/Frontend`) loads and `FortGameModeFrontEnd` runs to *InProgress*; the client runs hundreds of frames without crashing. The login screen and main menu are **not rendered yet**, the one new picture is the login screen below, created by a probe driver. The natural startup chain (UI director to root layout) and the main menu are still unfinished. |
| **Latest pictures** | Nov 9, 2026: login screen (first tile); Nov 5, 2026: the rest. |

![Implementation progress](https://raw.githubusercontent.com/DistilledSlop/fortnite-12.60-reconstruction/main/docs/progress.svg)

## Gallery

<table>
<tr><td width="33%" valign="top"><a href="https://raw.githubusercontent.com/DistilledSlop/fortnite-12.60-reconstruction/main/docs/screenshots/2026-11-09/login-screen-probe.png"><img src="https://raw.githubusercontent.com/DistilledSlop/fortnite-12.60-reconstruction/main/docs/screenshots/2026-11-09/login-screen-probe.png" width="100%" alt="Login screen"></a><br><b>Login screen</b><br><sub>Nov 9 · The real LoginScreen_C ("PRESS TO START") over the Frontend map; created by a probe driver, not yet by the natural startup chain.</sub></td><td></td><td></td></tr>
<tr><td width="33%" valign="top"><a href="https://raw.githubusercontent.com/DistilledSlop/fortnite-12.60-reconstruction/main/docs/screenshots/2026-11-05/sign-in.png"><img src="https://raw.githubusercontent.com/DistilledSlop/fortnite-12.60-reconstruction/main/docs/screenshots/2026-11-05/sign-in.png" width="100%" alt="Username sign-in widget"></a><br><b>Username sign-in widget</b><br><sub>Nov 5 · Cooked SignInWidget renders with the restored Epic logo material.</sub></td><td width="33%" valign="top"><a href="https://raw.githubusercontent.com/DistilledSlop/fortnite-12.60-reconstruction/main/docs/screenshots/2026-11-05/root-layout.png"><img src="https://raw.githubusercontent.com/DistilledSlop/fortnite-12.60-reconstruction/main/docs/screenshots/2026-11-05/root-layout.png" width="100%" alt="Root layout"></a><br><b>Root layout</b><br><sub>Nov 5 · Notification panels, text, icons and the voice-channel panel from the original UI assets.</sub></td><td width="33%" valign="top"><a href="https://raw.githubusercontent.com/DistilledSlop/fortnite-12.60-reconstruction/main/docs/screenshots/2026-11-05/world-initial.png"><img src="https://raw.githubusercontent.com/DistilledSlop/fortnite-12.60-reconstruction/main/docs/screenshots/2026-11-05/world-initial.png" width="100%" alt="Terrain: ground level"></a><br><b>Terrain: ground level</b><br><sub>Nov 5 · Terrain and sky from the standalone preview.</sub></td></tr>
<tr><td width="33%" valign="top"><a href="https://raw.githubusercontent.com/DistilledSlop/fortnite-12.60-reconstruction/main/docs/screenshots/2026-11-05/world-opposite.png"><img src="https://raw.githubusercontent.com/DistilledSlop/fortnite-12.60-reconstruction/main/docs/screenshots/2026-11-05/world-opposite.png" width="100%" alt="Terrain: elevated"></a><br><b>Terrain: elevated</b><br><sub>Nov 5 · Hills and coastline; unfinished materials visible.</sub></td><td width="33%" valign="top"><a href="https://raw.githubusercontent.com/DistilledSlop/fortnite-12.60-reconstruction/main/docs/screenshots/2026-11-05/world-overview.png"><img src="https://raw.githubusercontent.com/DistilledSlop/fortnite-12.60-reconstruction/main/docs/screenshots/2026-11-05/world-overview.png" width="100%" alt="Terrain: overhead"></a><br><b>Terrain: overhead</b><br><sub>Nov 5 · River shapes and remaining white material patches.</sub></td><td width="33%" valign="top"><a href="https://raw.githubusercontent.com/DistilledSlop/fortnite-12.60-reconstruction/main/docs/screenshots/2026-11-05/apollo-network-current.png"><img src="https://raw.githubusercontent.com/DistilledSlop/fortnite-12.60-reconstruction/main/docs/screenshots/2026-11-05/apollo-network-current.png" width="100%" alt="Apollo after a server join"></a><br><b>Apollo after a server join</b><br><sub>Nov 5 · Joined the reconstructed dedicated server (software Vulkan).</sub></td></tr>
<tr><td width="33%" valign="top"><a href="https://raw.githubusercontent.com/DistilledSlop/fortnite-12.60-reconstruction/main/docs/screenshots/2026-11-05/apollo-aerial-current.png"><img src="https://raw.githubusercontent.com/DistilledSlop/fortnite-12.60-reconstruction/main/docs/screenshots/2026-11-05/apollo-aerial-current.png" width="100%" alt="Apollo: angled aerial"></a><br><b>Apollo: angled aerial</b><br><sub>Nov 5 · Fresh capture from a separate session.</sub></td><td width="33%" valign="top"><a href="https://raw.githubusercontent.com/DistilledSlop/fortnite-12.60-reconstruction/main/docs/screenshots/2026-11-05/apollo-overhead-current.png"><img src="https://raw.githubusercontent.com/DistilledSlop/fortnite-12.60-reconstruction/main/docs/screenshots/2026-11-05/apollo-overhead-current.png" width="100%" alt="Apollo: overhead"></a><br><b>Apollo: overhead</b><br><sub>Nov 5 · Fresh capture from a separate session.</sub></td><td></td></tr>
</table>

## Milestones in pictures

1. **UI widgets** – sign-in widget and root layout render from the original cooked UI assets.
2. **Terrain** – Apollo terrain preview with all 61 staged meshes; materials still partly white.
3. **Networked world** – the client joins the reconstructed dedicated server and renders Apollo (ground and aerial views).
4. **Login screen** – the real login widget renders on the Frontend map (Nov 9, probe-created).
5. **Next** – natural startup chain, then the main menu.

Capture provenance for each image is in [docs/screenshots](https://github.com/DistilledSlop/fortnite-12.60-reconstruction/tree/main/docs/screenshots/2026-11-05). See [Project status](Project-Status) for implementation estimates and acceptance milestones.
