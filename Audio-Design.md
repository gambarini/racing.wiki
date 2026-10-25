# Audio Design

Audio is the #1 channel for grip information (Pillar 4). Target: players can identify the surface with eyes closed.

## Engine
- **Granular or multi-layer RPM-crossfaded loops**, separate on-load and off-load sets, driven by RPM and throttle/load from the powertrain sim.
- Layers: intake, exhaust, transmission whine, turbo/blow-off (where applicable), rev limiter, backfire/pops on overrun.
- Godot: `AudioStreamPlayer3D` per layer, pitch + volume curves; evaluate `AudioStreamGenerator` for granular synthesis if loops aren't good enough.

## Tires & surfaces
Per surface (see [[Surfaces]]): rolling loop (speed-driven), slip loop (slip-driven: squeal on tarmac, scrabble on gravel), impact one-shots, stones hitting the underbody, mud slap.

Rules ([#21](https://github.com/gambarini/racing/issues/21), [PR #129](https://github.com/gambarini/racing/pull/129)):
- Tyre loops and rumble play only on the player car (`VehicleAudio.is_player`).
- Loops are created lazily, one per surface the car has actually seen.
- Surface crossfade stays under 6 dB per 50 ms (measured 5.50 dB).
- Rumble level on tarmac vs gravel differs by at least 30 %.
- Slip thresholds are untuned. The eyes-closed surface test and scene wiring are open in [#130](https://github.com/gambarini/racing/issues/130).

## Chassis
Suspension bottoming, body rattles on rough surfaces, collisions (scrape vs crunch by impulse), parts loose (with damage).

## Environment & race
Ambient per venue, crowd near spectator zones, other cars' engines (lower-cost LOD versions), start lights, race announcer stingers (later).

## Mixing
- Player car always dominant; opponents ducked.
- Audio LOD: distant cars use fewer layers.
- Bus layout: Master → Music, SFX (Player car, Opponents, World), UI.

## Open questions
- Record real cars vs licensed libraries vs synthesis?
- Co-driver/spotter voice ("car left!") useful in pack racing — later?

## Rulings from builder-interpretation reviews (#164)
- **Surface audio (#130):** the dominant surface is the one with the loudest roll loop. Grass is sampled 8 m off-road. The crossfade gate ignores levels <= -40 dB (inaudible). Lap comparison runs with and without `VehicleAudio` (audio must not change physics). Slip onset/full are tuned per surface from lap telemetry; grass is hold-only (no slip layer). Human eyes-closed check remains non-blocking, tracked as a human-check issue.
