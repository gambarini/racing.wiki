# Physics Tuning and Telemetry

You can't tune what you can't see. Telemetry is built **in M1, before** serious tuning.

## In-game debug overlay
- Per wheel: load (Fz), slip ratio, slip angle, Fx/Fy vectors drawn at contact, surface id + blend weights, suspension travel, wheel RPM.
- Chassis: speed, yaw rate, lateral g, longitudinal g, CoM marker.
- Powertrain: RPM, torque, gear, clutch, diff lock state.
- Toggle with F1; live parameter editing via an in-game inspector panel.

## Recording
- Ring buffer of all channels at physics rate; dump to CSV on demand (F2) or on lap completion.
- Trailing `vert_g` column (#104): world-vertical acceleration / g (0 cruising, -1 free fall; negative on crests, positive in compressions). Smooth over about 8 rows (67 ms) before thresholding.
- `tools/telemetry/` Python notebooks/scripts to plot channels and compare laps (e.g. friction circle plot, slip vs force scatter).

## Tuning workflow
1. Define the target behaviour in words ("RWD classic should rotate on lift-off at 80 km/h in gravel sweeper").
2. Reproduce on the Proving Ground with a scripted test (fixed inputs).
3. Change one parameter at a time; record; compare plots.
4. Save tuned values to the car/surface Resource; note what changed in the PR.

## Automated physics tests
Scripted input sequences run headless and assert outcomes (stop distance, 0–100 time, circle radius at given speed, no jitter at rest). Regression-protects the feel.

## Playtest checklist
Per build: surface identification test, 10-lap improvement test, handbrake hairpin, jump landing stability, car-to-car contact sanity.
