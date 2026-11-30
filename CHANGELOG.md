# Previous-Generation Changelog

This archive focuses on **Raddar 1.4.4**, the final generation before the particle-ensemble and online-learning prediction upgrades.

## 1.4.4

- Uses server-synced remote-player positions instead of interpolated visual positions.
- Corrects the one-block coordinate lag seen while players move.
- Keeps visual nameplates anchored to interpolated entity positions.
- Preserves live boxes, tracers, radar, alerts, blacklist, trails, and off-screen indicators.
- Ships as a remapped Fabric JAR for Minecraft 1.21.11.

## Earlier 1.4.x milestones

- Added customizable HUD scale and position.
- Added panel, radar, and combined HUD shapes.
- Added a circular north-up radar with live and estimated blips.
- Added last-seen positions and terrain-aware movement estimates.
- Added recapture alerts and sound.
- Added persistent teammate blacklist.
- Added movement trails and off-screen directional indicators.
- Added entity-backed nameplates with health and ping.
- Replaced glowing highlights with bold boxes.
- Increased box and tracer visibility.
- Added camera-centered player-only tracers.
- Added F6 settings and persistent feature toggles.
- Fixed terrain-raycast crashes near Y 127.4–127.5.

## Archived files

- `releases/raddar-1.4.4.jar`
- `releases/raddar-1.4.4-sources.jar`
- `releases/CHECKSUMS.sha256`
