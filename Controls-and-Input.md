# Controls and Input

## Devices (priority order)
1. **Gamepad** (Xbox/PlayStation layout) — primary design target.
2. **Keyboard** — must be playable; digital steering with smoothing.
3. **Steering wheel + pedals** — later milestone. ⚠️ **Risk:** Godot has no built-in force feedback for wheels. Needs a GDExtension (e.g. wrapping SDL haptics / DirectInput) — research spike before promising wheel support.

## Default gamepad mapping
| Action | Gamepad | Keyboard |
|---|---|---|
| Steer | Left stick X | A / D (or arrows) |
| Throttle | Right trigger | W / ↑ |
| Brake / reverse | Left trigger | S / ↓ |
| Handbrake | A / Cross | Space |
| Shift up / down | B / X (RB/LB alt) | E / Q |
| Camera cycle | Y / Triangle | C |
| Look back | Right stick click | V |
| Reset car | Back/Select (hold) | R (hold) |
| Pause | Start | Esc |

All bindings remappable.

## Steering filtering (gamepad/keyboard)
Analog sticks have ~25 mm of travel vs ~900° on a wheel; raw mapping is undriveable. Filters:
- **Speed-sensitive steering range and rate** (less lock at speed).
- **Optional counter-steer assistance** (limits steer toward the slip angle so catching a slide is achievable on a pad).
- **Deadzone + response curve** settings exposed to the player.
- Filters live in the input layer, documented in [Vehicle Physics Design → Assists](Vehicle-Physics-Design#assists).

## Rumble / haptics
Rumble channels: surface texture (low freq), wheel slip (high freq), impacts, engine at limiter. Per-surface profiles from [[Surfaces]].

## Open questions
- Adaptive triggers (DualSense) for ABS/TC feedback — nice-to-have.
