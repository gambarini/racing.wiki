# Camera

The camera is part of the handling feel. A bad chase cam makes good physics feel bad.

## Views
| View | Milestone | Notes |
|---|---|---|
| Chase (near/far) | M1 | Default. Spring-damped follow on position, separate on rotation |
| Bonnet / hood | M2 | Locked to chassis, slight shake |
| Bumper | M2 | Low, fast, sells speed |
| Cockpit | Later | Needs interior models |
| Replay / TV cams | M4 | Trackside cameras placed along spline |

## Chase cam behaviour
- Follows **velocity direction blended with car heading**, so you see where you are going during a slide — critical for drifting/rally feel.
- Look-ahead into corners slightly.
- FOV widens subtly with speed.
- Camera shake from surface roughness and impacts (per-surface profile, can be disabled for comfort).
- Collision with terrain / walls avoided by pulling in.
- All parameters in a `CameraProfile` resource, tweakable live.

## M1 chase defaults (design gate for #14)
Near: 6.0 m behind (5.0 near profile), 2.2 m up (1.8), look height 1.2 m; critically damped follow at 5 Hz with velocity feed-forward (zero steady-state lag); yaw smoothing 0.25 s; heading/velocity blend 0.6 between 3 and 10 m/s (heading only when reversing); FOV 70 deg at rest to 85 deg at 60 m/s, 0.3 s smoothing. Far profile: 8.0 m, 2.8 m. Collision pull-in, shake, tilt and look-ahead are later.

## Open questions
- Should the camera tilt with car roll (immersive) or stay level (readable)? Make it a setting, default slight tilt.

## Rulings from builder-interpretation review (#222, session 2026-11-21 (2))
- **Chase-cam yaw-rate cap (#216, PR #220):** the 220 deg/s cap applies **always**, not only above a car yaw rate of 60 deg/s. Confirmed: it is a readability cap, simpler and has no discontinuity at the 60 deg/s threshold. Realign within 10 deg, 0.38 s after spin end, stays as built.
- **"Controls reversed" proxy (#216):** the proxy (nose-to-camera angle beyond 90 deg after spin end) measured on a scripted Node3D spin is accepted for the camera logic only. It does **not** show the player feel on the physics car. Ruling: re-check on the physics car with a spin made under braking now that #223 has landed (nose-to-camera angle beyond 90 deg lasting no more than 0.5 s (estimate) after spin end). The owner's front/back cue verdict (better after the spin) stands; the inverted-feel verdict waits for that re-check. Tracked in a follow-up issue.
