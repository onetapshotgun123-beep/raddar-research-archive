# Raddar Research Notes

## Goal

Build a client-only multiplayer radar that distinguishes exact client-known coordinates from uncertain estimates, while remaining compatible with normal Fabric servers and Paper servers without server-side modifications.

## Sources reviewed

- [Randar explanation](https://github.com/spawnmason/randar-explanation)
- [NoCom explanation](https://github.com/nerdsinspace/nocom-explanation)
- [NoComment master](https://github.com/nerdsinspace/nocomment-master)

The NoCom material describes a historical 2018–2021 operation against an older Paper version. Its worker-bot protocol and full implementation were not released. Raddar does not reproduce that operation or its exploit infrastructure.

## Client-only data model

### What the client knows

- The tab list provides online player identities and profile information.
- A player entity provides position, movement, health, and other client-visible state while the server transmits that entity.
- `Entity.getTrackedPosition().getPos()` provides the newest server-received position.
- `Entity.getEntityPos()` is the interpolated visual position and can lag behind the tracked position.

### What the client does not know

- The tab list does not contain coordinates.
- A client mod cannot force Paper or another server to transmit players beyond its configured tracking range.
- Once a player entity disappears, later movement is unobserved unless the server sends that player again.

Paper’s player entity-tracking range commonly defaults to 128 blocks. Raising it is a server-side configuration choice and is not performed by Raddar.

## Features developed

### Exact tracking and presentation

- Read server-synced remote-player positions.
- Display feet Y coordinates with decimal precision.
- Show live players in the HUD and radar.
- Render bold boxes and camera-centered player-only tracers.
- Add entity-backed nameplates with health and latency.

### Lost-player handling

- Preserve the last observed position and timestamp.
- Predict horizontal movement from recent velocity.
- Simulate gravity, swimming, terrain collision, and loaded-chunk limits.
- Show estimated position, confidence, motion state, and uncertainty.
- Alert when a missing player is recaptured.

### Customization and safety controls

- Configurable HUD scale, position, shape, radar size, range, opacity, labels, and sweep.
- Movement trails and off-screen indicators.
- Proximity, always-on, and muted alerts.
- Persistent teammate blacklist.
- F6 settings screen, F7 HUD toggle, and F8 overlay toggle.

## Prediction evolution

### 1.4.4: deterministic terrain-aware predictor

The previous generation used smoothed velocity, gravity, water behavior, terrain raycasts, and a 32-block prediction cap. It established the basic last-seen and recapture workflow.

### 1.5.0: adaptive particle ensemble

The next generation added 24 position/velocity particles per player, Gaussian observation weighting, systematic resampling, adaptive process noise, and stationary/moving/airborne states. Expensive terrain prediction was staggered and bounded to avoid frame spikes.

### 1.5.1: online-learned velocity model

Version 1.5.1 added a small recursive least-squares model per player. It learns velocity persistence, braking, and turning from normal observed updates, then feeds short-term corrections into the particle ensemble. Model trust decreases with forecast age, and uncertainty increases when training data is sparse or recent error is high.

### 1.6.0: loaded-terrain route layer

The current generation adds a bounded A* route search over chunks already loaded by the client. It finds walkable alternatives around walls, fences, stairs, slabs, bridges, and short drops. Only hand-openable doors and fence gates that are already open are traversable; the mod never changes their state. Surface heights are preserved, diagonal and vertical transitions are clearance-checked, searches have hard node/sample budgets, and cached routes are revalidated. Horizontal prediction travel excludes the length of vertical jump/drop segments. Particles are blended toward the route while retaining spread and confidence penalties, and extrapolation stops at the validated endpoint. Route lines appear in the world and radar. If the target is unloaded or no safe route is found, Raddar keeps the previous terrain-aware estimate and raises uncertainty.

### Optional Xaero integration

Xaero's World Map has no stable public API for explored terrain, dimensions, or external rendering. Raddar does not access its private terrain state, mutate private fields, or inject Mixins. Instead, version 1.6.0 uses Xaero Minimap's third-party waypoint manager, which can also supply waypoints to World Map. The bridge publishes at most 64 non-blacklisted live or estimated targets, updates them once per second only when needed, and clears them on disable, world exit, or context changes. It uses client-thread-only reflection, version-checks Minimap 26.2 or newer, and disables itself cleanly if an API mismatch occurs. The reflection chain and startup integration were tested with Minimap 26.6.2 and World Map 1.47.2 on Minecraft 1.21.11. This API has no published stability guarantee, so future Xaero versions may require a bridge update.

## NoCom ideas considered

### Transferable high-level ideas

- Separate frequent tracking from slower background prediction.
- Use bounded work, priority, deduplication, and cancellation.
- Represent uncertainty with multiple hypotheses.
- Weight observations and resample prediction particles.
- Use motion-state hysteresis for stationary, moving, and airborne behavior.
- Avoid overconfident point estimates when evidence is weak.

### Deliberately excluded

- Remote loaded-chunk oracles.
- Backprojection and recovery grids.
- Scanners, slurpers, packet staggering, and catch-up grids.
- Worker-bot dispatch or server-wide data collection.
- Remote block or sign extraction.
- Detection evasion or unauthorized data association.

## Accuracy limits

No client-only predictor can guarantee a missing player’s future position. Sudden turns, combat knockback, teleports, vehicles, unloaded terrain, and long gaps can all invalidate an estimate. The displayed confidence is a heuristic, and the `+/-` radius is an approximate spread rather than a guaranteed error bound.

## Validation performed

- Gradle compilation and remapped JAR generation.
- Minecraft client startup smoke tests.
- Archive integrity and metadata checks.
- Synthetic constant, turning, and stop/start movement tests for the online model.
- Route geometry smoke tests for length, nearest points, tangents, endpoint clamping, and fractional heights.
- Horizontal-distance route tests confirming that vertical transitions do not consume travel distance.
- Xaero-enabled startup test with Minimap 26.6.2 and World Map 1.47.2; the bridge connected without a Raddar exception.
- SHA-256 checksums for archived releases.
