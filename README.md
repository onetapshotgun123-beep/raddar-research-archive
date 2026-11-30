# Raddar Research Archive

Private research and previous-generation archive for **Raddar**, a client-side Fabric radar mod for Minecraft 1.21.11.

> **Private access:** this repository is private. Only the owner and explicitly invited collaborators can open it. Sharing the URL alone does not grant access.

## Contents

- [Research notes](RESEARCH.md)
- [Previous-generation changelog](CHANGELOG.md)
- [Raddar 1.4.4 binary](releases/raddar-1.4.4.jar)
- [Raddar 1.4.4 source archive](releases/raddar-1.4.4-sources.jar)
- [Release checksums](releases/CHECKSUMS.sha256)

## Previous generation: 1.4.4

Raddar 1.4.4 was the last generation before the adaptive particle and online-learning prediction upgrades. It includes:

- Online player listing from the normal Minecraft tab list.
- Exact client-known coordinates from server-synced player positions.
- Customizable HUD scale and position.
- Panel, circular radar, or combined HUD layouts.
- North-up radar with live and estimated player blips.
- Bold player boxes and camera-centered player-only tracers.
- Entity-backed nameplates with health and ping.
- Last-seen positions and terrain-aware movement estimates.
- Movement trails and off-screen directional indicators.
- Proximity, always-on, and muted alert rules.
- Persistent teammate blacklist.
- F6 settings, F7 HUD toggle, and F8 world-overlay toggle.

## Requirements

| Component | Version |
|---|---|
| Minecraft | 1.21.11 |
| Fabric Loader | 0.20.1 or newer |
| Fabric API | 0.141.6 or newer |
| Java | 21 or newer |

No Paper plugin or server modification is required. Paper’s entity-tracking range still limits which player positions the client receives.

## Install the archived generation

1. Install Fabric Loader for Minecraft 1.21.11.
2. Install the matching Fabric API version in the `mods` folder.
3. Place `raddar-1.4.4.jar` in the same `mods` folder.
4. Launch the game and join a server.

## Research boundary

Raddar only uses data the client normally receives. It does not add packet exploits, remote chunk probes, server scanning, slurping, or detection-evasion behavior. Lost-player predictions are estimates, not guaranteed coordinates.

## Current generation

The current generation is **1.5.1**, which adds an adaptive particle ensemble and a per-player online-learning velocity model. This repository intentionally archives the previous **1.4.4** generation.

## References

- [Randar explanation](https://github.com/spawnmason/randar-explanation)
- [NoCom explanation](https://github.com/nerdsinspace/nocom-explanation)
- [NoComment master](https://github.com/nerdsinspace/nocomment-master)
