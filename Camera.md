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

## Open questions
- Should the camera tilt with car roll (immersive) or stay level (readable)? Make it a setting, default slight tilt.
