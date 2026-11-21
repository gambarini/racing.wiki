# Vehicle Physics Design

The most important system in the game (Pillar 1). This page states **what the model simulates and why**; tuning workflow lives in [[Physics Tuning and Telemetry]].

## Goals
1. **Believable cause and effect:** lift-off oversteer, power oversteer on RWD, understeer on throttle in FWD, Scandinavian flick working because weight transfer is real.
2. **Controllable on a gamepad** with assists off for skilled players.
3. **Surface-driven:** the same input on gravel vs tarmac produces clearly different, predictable results.
4. **Deterministic and fixed-step** so replays, ghosts, AI training and (later) multiplayer are possible.
5. **Cheap enough** to run 12 full-fidelity cars at a high physics rate.

## Non-goals (v1)
Tire temperature/wear, aerodynamics beyond simple drag/downforce, engine thermal model, flexible chassis.

## Architecture overview
```
Input ─► Driver filters/assists ─► Controls (steer, throttle, brake, handbrake, clutch, gear)
                                         │
             ┌───────────────────────────┴───────────────────────┐
             ▼                                                   ▼
     Powertrain (engine → clutch → gearbox → diffs)      Steering geometry (Ackermann, rack)
             │ drive torque per wheel                            │ wheel steer angles
             ▼                                                   ▼
   Per-wheel: raycast/shapecast → contact point, normal, surface id
             │
             ▼
   Suspension (spring + damper + anti-roll bar) ─► normal load Fz
             │
             ▼
   Tire model (slip ratio, slip angle, Fz, surface params) ─► Fx, Fy (+ rolling resistance, Mz)
             │
             ▼
   Apply forces at contact points to chassis rigid body (Godot physics / Jolt)
```

Runs in `_physics_process` at a **fixed tick** (target 120–240 Hz, see [[Performance Budgets]]), with sub-stepping for the wheel/tire integration if needed. Rendering interpolates.

## Chassis
- Single rigid body. Mass, centre-of-mass position (low-ish, tunable), inertia tensor set explicitly (don't rely on collision shape auto-inertia).
- Collision shape: simplified convex hull(s) for car-to-car and car-to-world contact. Wheels are **not** physics colliders.

## Wheels & suspension
- **Contact:** shapecast (sphere or cylinder approximation) per wheel preferred over a single raycast, so wheels ride over rocks and ruts smoothly. Start with raycast in M1, upgrade if needed.
- **Spring:** linear spring with preload, bump stop at end of travel.
- **Damper:** separate bump/rebound coefficients, optionally fast/slow speed split.
- **Anti-roll bars:** front and rear, force proportional to left/right compression difference.
- **Wheel spin:** each wheel has its own angular velocity state integrated from drive torque, brake torque and tire Fx reaction. This is essential for wheelspin, lockups and a proper slip ratio.

## Tire model
Start simple and readable, then refine:

1. **M1 — Brush-like / simplified Pacejka curves** using combined slip:
   - Longitudinal slip ratio `κ = (ω·r − vx) / max(|vx|, ε)`
   - Slip angle `α = atan2(vy, |vx|)`
   - Normalised combined slip → peak force at a peak slip, then falloff to a sliding coefficient.
   - Friction circle/ellipse to combine Fx and Fy.
   - Load sensitivity: μ decreases slightly as Fz increases (makes weight transfer matter).
2. **M2 — Surface parameters** feed into the curve (see [[Surfaces]]): peak μ, sliding μ, peak slip, falloff shape, rolling resistance, "dig-in" drag on deformable surfaces.
3. **Low-speed handling:** slip quantities are ill-defined near 0 speed. Use a relaxation-length / spring-damper approach to avoid jitter at standstill and on starts.

> Loose surfaces have a **flatter, wider** grip curve with a later peak (more slip available, softer breakaway) than tarmac — this is what makes sliding on gravel feel controllable and is a core reason the game will feel "rally".

## Powertrain
- **Engine:** torque curve (RPM → Nm) from data, engine inertia, engine braking, rev limiter, idle.
- **Clutch:** simple slipping clutch model for starts and stalls (auto-clutch by default).
- **Gearbox:** ratios + final drive, automatic or manual (sequential paddle) shifting, shift time.
- **Differentials:** open, locked, limited-slip (viscous/clutch-pack approximation). AWD centre diff with torque split. Diffs are a big part of off-road feel.
- **Layouts:** FWD, RWD, AWD from data.

## Steering
- Ackermann geometry factor, max lock, steering rack ratio.
- Self-aligning torque derived from tire Mz (used for force feedback and steering-wheel feel).

## Aerodynamics
- Drag `Fd = ½ ρ Cd A v²`, simple downforce coefficient; enough for top speeds to be correct.

## Assists
All assists are optional, visible in the HUD when active, and implemented as **filters on driver input**, never as extra forces on the car (except stability assist, see below).
| Assist | Implementation |
|---|---|
| Steering filter (gamepad) | Speed-sensitive steering rate and range; counter-steer help that limits steer angle to useful slip angles |
| ABS | Modulates brake torque to keep slip ratio near peak |
| Traction control | Reduces throttle when driven-wheel slip exceeds target |
| Stability assist | Light yaw-damping brake intervention; off by default above "Normal" difficulty |
| Auto gearbox / auto clutch | On by default |

## Damage (v1)
- Cosmetic deformation and parts falling off (later), plus optional light mechanical effects (steering alignment pull, reduced power) — see Open questions.

## Determinism
- Fixed timestep, no frame-rate-dependent logic in vehicle code.
- Godot physics is not guaranteed bit-deterministic across machines; we aim for **same-machine reproducibility** (replays via input recording + state snapshots).

## Validation tests (must pass before M1 is "done")
- Car at rest on 10° slope stays still with handbrake, no jitter.
- Straight-line acceleration 0–100 km/h within ±10 % of the reference car's real figure.
- Steady-state circle test: understeer gradient sign matches drivetrain expectation.
- Lift-off in a fast corner induces controllable rotation.
- Handbrake turn works on gravel, is much harder on tarmac.

## M1 reference car (starting values)
Mass 1200 kg, wheelbase 2.5 m, track 1.5 m, CoM 0.45 m high and 50-55 % from front, wheel radius 0.32 m, wheel inertia 1.2 kg m^2, spring ~30 kN/m, travel 0.20 m, damper bump ~2.0 / rebound ~3.0 kNs/m. Reference tire: mu_peak 1.1, mu_slide 0.9, peak slip kappa 0.10 / alpha 8 deg. Steering filter default: full lock scaled to 0.35 at 150 km/h. These are test baselines (issues #8-#13), not final tuning.

## M1 reference powertrain and controls (design gate for #11, #82, #81, #83)
- Engine: torque rpm->Nm 1000->120, 2000->200, 3500->250, 4500->260, 6000->235, 7000->190; idle 1000, limiter 7200, inertia 0.15 kg m^2, closed-throttle torque -(20 + 0.006 rpm) Nm.
- Gears 3.60 / 2.20 / 1.55 / 1.20 / 1.00 / 0.82, reverse 3.50, final 4.10, shift time 0.25 s. Auto shift: up at lerp(3500, 6500, throttle) rpm, down at lerp(1800, 3000, throttle), min 0.5 s between shifts. Clutch capacity 450 Nm.
- Rear diff options: open, locked, LSD (preload 100 Nm, power lock ratio 0.4).
- Steering: max inner-wheel lock 34 deg, Ackermann factor 1.0 (outer 25.6 deg on the reference car). Brake torque at full pedal: 1600 Nm per front wheel, 1000 Nm per rear wheel.
- Validation targets: 0-100 km/h = 6.5 s +/-10 % (5.85..7.15 s); reference RWD car is a **mild understeerer** on tarmac, 1..4 deg/g; handbrake turn rotates >= 90 deg in 3 s on gravel and at most 0.6x that on tarmac with the same inputs. Lift-off oversteer is judged in the M1 playtest until it can be scripted.
- **Direction selection and steady-state baseline (#108):** R/N/1 are chosen only when stopped (|v| < 0.5 m/s). Brake held with no throttle for 0.3 s toggles forward <-> reverse (latched until the brake is released); no pedals for 0.5 s selects neutral (no drive torque); throttle > 0 re-selects 1st immediately. Never while moving. Measured on the real Vehicle, flat tarmac lane, 60 km/h held by a PI speed controller for 5 s: gear 3, throttle about 0.20, engine rpm 3140..3250, zero shifts (auto-shift band at that throttle: 2040..4100 rpm). Reverse at full throttle reaches about 10 m/s after 3 s. Check: `reverse_neutral_check.gd`.

## Validation rulings (#83, #112, #113)
- The #83 targets stay as written above; the model is tuned, not the gates. Understeer gradient K = linear fit of (steer - L/R) against lateral g over the circle points (8/12/16 m/s on a 30 m radius), gate 1..4 deg/g (target 1.5..3), including the low-g region.
- **#113 (understeer), done in PR #114:** tuned `com_from_front` 0.525 -> 0.50, anti-roll bars 10000/8000 -> 16000/5000 (front/rear), `load_sensitivity` 0.05 -> 0.075. K went 0.81 -> 1.136 deg/g, monotone, in band but with a thin margin over 1.0 (0.136). `com_from_front` must not go below 0.50 (the 50-55 % range above).
- **#112 (handbrake), staged plan; PR #114 merges without the gate:** #83 merges with the circle check as a hard gate and the handbrake check informational (prints KNOWN-FAIL #112, exit 0). Gate unchanged: gravel >= 90 deg in 3 s, tarmac <= 0.6x gravel, same inputs. Handbrake torque 500..1000 Nm cannot separate the surfaces (tarmac 153..166 deg) because surface scaling multiplies kappa_peak and alpha_peak equally, so the lateral share of a locked wheel is identical on every surface. Plan: (1) control runs without handbrake; (2) if the entry alone spins tarmac, re-tune the shared script once (steer 0.25..0.6, handbrake window start 0.2..0.5 s, end 0.9..1.5 s, speed 15..20 m/s); (3) only then add `TireParams.locked_lateral_keep` (default 0 = identity, range 0..0.6; per-wheel surface from #19). The gate becomes hard in `run_ci.sh` when #112 closes.

- **#112 design review (2026-10-18), supersedes the gate numbers above:** the 18 m/s / steer 0.6 / 3 s final-heading test measures an uncontrolled spin (no-handbrake tarmac control already 114 deg; 108-cell grid 142..186 deg), so it cannot discriminate surfaces. New gate: "handbrake tap" script, 14 m/s, steer +0.35 then counter-steered to 0 by 0.8 s, handbrake 0.3..0.7 s, heading at t = 2.0 s. Targets (estimate): gravel 70..110 deg, tarmac <= 45 deg and <= 0.6x gravel, no-handbrake control <= 30 deg on both, stable ordering under small input changes. Only if the symmetric tire model still cannot separate them: lower gravel mu_slide/mu_peak (0.70..0.80, estimate) via the surface table. Control failing means a weight-transfer bug, not a handbrake tuning problem. Stays in M1, medium priority.

## Open questions
- Jolt vs Godot Physics as backend → see [[ADR 001 Engine Choice]].
- Hot-loop language (decided in #17, see [[Performance Budgets]]): GDScript as-is fails the 0.10 ms/car-tick p99 line (measured p99 304-369 us loaded, 125 us on the QA rerun). Next: cheap GDScript fixes (#116), then if still over a native C++ GDExtension for the whole per-car tick (#117). C# is out. Still open: whether 240 Hz is reachable.
- Handbrake tap thresholds are estimates until measured (#112).
- Mechanical damage in v1 or later?

## Rulings from builder-interpretation reviews (#164, #183)
- **AWD `step()` misuse (#148):** push_error once, then fall back to the AWD split with front speeds = rear speeds. The test silences the error for the CI scan. This is a programmer-error guard, not a gameplay path.
- **Test conventions (#168):** ride height = body origin on the ground (checked at y = 0 on flat ground). Powertrain sync: gear 3, clutch locked, rpm = driveline rpm, only when `initial_speed > 0`.

## Zero-steer behaviour (issue #215, playtest #18 "the car turns by itself")

Verdict: **no defect found** in the input path or the sim. Guard: `project/tests/self_steer_check.gd` plus two GUT cases in `test_steering_filter.gd`.

| Scenario (steer input 0) | Result |
|---|---|
| Flat tarmac and flat gravel, 30/60/100 km/h, throttle on 2.5 s then off 2.5 s | max yaw rate 0.000 deg/s, max front steer 0.000 deg (limits 1.0 / 0.1) |
| Keyboard, full steer held 1 s then released, via `DriverInput` + `SteeringFilter` | steer back below 0.5 deg after 0.158 s (0 km/h), 0.158 s (30), 0.150 s (100); exactly 0 afterwards |
| Gamepad stick at or below 0.15, or returning to centre | exactly 0 steer, no latched residue (also a worn stick resting at 0.08) |
| Quarry road probes at 40 and 80 km/h, every 40 m of s, 1 s each, car placed on the centre line | steer angle 0.0000 deg on all 82 probes; 5 of 82 exceed 2 deg/s peak yaw |

Quarry probes above 2 deg/s (peak over 1 s; mean yaw in brackets): s=500 dirt 40 km/h 2.96 (0.27); s=700 gravel 40 km/h 2.25 (-0.16), the gravel zone start; s=1140 dirt 40 km/h 2.93 (-0.71) and 80 km/h 4.08 (1.26), the steepest probed slope (4.9 deg); s=1220 dirt 40 km/h 2.19 (0.06). Mean yaw is at most 1.3 deg/s everywhere, so these are bounce and camber yaw on rough dirt and gravel, not a steady pull and not steering. Attribution is by correlation (slope, surface, zone edge); the causes were not isolated one by one.

What this means for the playtest: the wheels never turn without input, so the felt "turning by itself" is most likely the Quarry's slope and surface yaw (small, above) and camera swing (#216). If it recurs, report device, speed and place; compare steer and yaw in the F1/F2 telemetry.

## Rulings from builder-interpretation review (#222, session 2026-11-21 (2))
- **Zero-steer probes (#215, PR #217):** confirmed. A continuous zero-steer drive leaves the curving Quarry road, so the check uses 1 s zero-steer probes with the car placed on the centre line every 40 m at 40 and 80 km/h. The keyboard-release test holds constant speed. Both are valid.
- **Coverage gap, brake (ruling):** the "no defect" verdict above holds **only for zero steer without brakes**. The original "steers by itself" report may have been the full-brake yaw-against-steer bug (#223, fixed). Extend `self_steer_check` and the steer-sign check to **brake = 1.0**: (a) zero steer, brake 1.0 from 40 and 80 km/h on flat tarmac and gravel, peak yaw rate under 1.0 deg/s (same limit as the unbraked case); (b) steer +/-0.3 with brake 1.0 and with brake 0, yaw rate sign equals steer sign (left steer gives left yaw) once speed is above 5 m/s. Tracked in a follow-up issue.
