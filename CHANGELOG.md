# Raddar Changelog

This archive contains every available release from **1.4.1** through **1.5.1**.

## 1.5.1

- Adds a per-player recursive least-squares velocity model.
- Learns persistence, braking, and turning from normal observed movement.
- Feeds short-term learned corrections into the particle ensemble.
- Reduces model trust as forecast age increases.
- Raises uncertainty when training data is sparse or recent error is high.

## 1.5.0

- Adds a 24-particle adaptive prediction ensemble.
- Adds Gaussian observation weighting and systematic resampling.
- Adds stationary, moving, and airborne motion states.
- Adds visible uncertainty rings, hypothesis points, and `+/-` labels.
- Staggers and bounds expensive terrain prediction work.

## 1.4.4

- Uses server-synced remote-player positions instead of interpolated visual positions.
- Corrects the one-block coordinate lag seen while players move.
- Keeps visual nameplates anchored to interpolated entity positions.
- Adds bold boxes and camera-centered player-only tracers.
- Preserves live radar, alerts, blacklist, trails, and off-screen indicators.
- Final previous-generation release before the ensemble upgrades.

## 1.4.3

- Continues the server-synced coordinate correction work.
- Keeps live coordinates aligned with the newest server-received player position.
- Preserves nameplates, radar, prediction, alerts, blacklist, trails, and indicators.

## 1.4.2

- Adds entity-backed player nameplates.
- Shows player health and ping on nameplates.
- Exposes nameplate controls in F6.
- Preserves customizable HUD, radar, prediction, alerts, blacklist, trails, and indicators.

## 1.4.1

- Adds customizable HUD scale and position.
- Adds panel, radar, and combined HUD shapes.
- Adds a circular north-up radar with live and estimated blips.
- Adds last-seen positions and terrain-aware movement estimates.
- Adds recapture alerts and sound.
- Adds persistent teammate blacklist.
- Adds movement trails and off-screen directional indicators.
- Adds F6 settings and persistent feature toggles.

## Archived files

All release JARs are in `releases/`. Source archives are included for 1.4.4, 1.5.0, and 1.5.1. SHA-256 hashes are in `releases/CHECKSUMS.sha256`.
