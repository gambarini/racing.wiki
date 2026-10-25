# Surfaces

Pillar 2: *the surface is the track*. Each wheel independently samples the surface it is touching, and the tire model uses that surface's parameters.

## How a wheel knows its surface
1. **Physics material / collision layer per mesh** (coarse: "this road mesh is gravel").
2. **Splat/surface map texture** sampled at the contact UV (fine: patches of mud on a gravel road, grass verges). Blend weights → blended parameters.
3. **Runtime state layer** (later): wetness, rut depth, "cleaned racing line" map updated as cars drive.

Parameters are blended per wheel from the weights, so a wheel half on tarmac and half on grass gets an in-between result — no hard pops.

## Parameter table (starting values — tuning data, expect large changes)
| Surface | Peak μ | Sliding μ | Peak slip (rel.) | Rolling resistance | Deformation drag | Visual/audio |
|---|---|---|---|---|---|---|
| Tarmac (dry) | 1.00 | 0.80 | 1.0× | low | none | tire squeal, black marks |
| Tarmac (wet) | 0.70 | 0.55 | 1.0× | low | none | spray, hiss |
| Hard-packed dirt | 0.75 | 0.65 | 1.6× | medium | low | dust, crunch |
| Loose gravel | 0.65 | 0.60 | 2.0× | medium | medium | stone roost, rattling |
| Grass | 0.50 | 0.40 | 1.6× | medium | low | green spray, slippery |
| Mud | 0.45 | 0.40 | 2.5× | high | high (speed²) | thick spray, suction, wheels clog |
| Deep mud / water splash | 0.35 | 0.30 | 2.5× | very high | very high | big splash, slows hard |
| Snow (later) | 0.35 | 0.30 | 2.0× | medium | medium | soft crunch |

**Reading the table:** loose surfaces have *lower but flatter* grip (sliding μ close to peak μ) and a *later* peak — sliding is efficient and controllable. Tarmac has a sharp peak and a big drop after breakaway — slides cost time.

## Deformable / soft surface effects
- **Sinkage:** on mud the wheel's effective contact sits slightly lower (visual) and adds drag proportional to load and speed.
- **Ruts (stretch goal, M5+):** a heightmap-ish rut layer stamped by wheels; ruts guide wheels (lateral force toward rut centre) and grow over a race.
- **Racing line cleaning (stretch):** gravel line gains grip over laps as loose stones are cleared, off-line gets looser.
- **Mud on car:** cosmetic dirt accumulation on car body shader.

## Feedback channels per surface
Each surface defines: tire audio loop set, impact sounds, particle effect (dust/mud/stones/water), tire mark decal, rumble profile, camera shake profile. This is what makes surfaces *feelable* (see Vision success criteria).

## Data format
Surfaces are Godot `Resource` files (`SurfaceDefinition.tres`) holding physics params + references to VFX/SFX. Designers edit them in the inspector; physics reads them at runtime.

## M1 data convention (design gate for #12)
`SurfaceDefinition` stores **multipliers relative to dry tarmac**, applied to the car's reference tire: mu_peak x `peak_mu_scale`, mu_slide x `slide_mu_scale`, kappa/alpha peak x `peak_slip_scale`. Tarmac is 1/1/1, gravel 0.65/0.75/2.0, mud 0.45/0.50/2.5 (slide scale = table sliding mu / 0.80). Rolling resistance Crr (F = Crr Fz): tarmac 0.012, gravel 0.035, mud 0.08. Deformation drag (F = k Fz v^2): gravel 0.00004, mud 0.0002. A wheel reads the id from collider metadata `surface_id`, then group `surface_<id>`, else tarmac. Blending is #19.

**Ruling (#12, PR #93):** values above are unchanged. Stop-distance ratios vs tarmac (20 m/s, same brake torque) are accepted at gravel 1.2..1.8x and mud 1.5..2.6x; measured 1.29x / 1.58x. Rolling resistance and deformation drag legitimately shorten low-grip stops (a low-grip surface also slows the car by itself), so the ratio is below the pure locked-wheel mu ratio (1.33 / 2.0). Coast-down 20->15 m/s: tarmac ~44 s, gravel ~11 s, mud ~4 s (reference). Body linear/angular damping is 0 on the car: all speed-dependent drag must come from explicit, documented forces (rolling resistance, deformation drag, later aero), never Godot's default damping.

## M2 blending and surface-map convention (design gate for #19)
- **Surface map:** per track, one or two RGBA8 splat images (4 surface ids per image, max 8 per track), world-aligned over the track bounds (`origin`, `size` metres stored on a `SurfaceMap` resource). Sampled bilinearly at the wheel contact point in XZ; weights are renormalised to sum 1. Where the map has no coverage, fall back to the collider `surface_id` (M1 rule), then tarmac. Map lookup order: map weights override collider metadata only inside map bounds.
- **Blend rule:** all scalar parameters (peak/slide/slip scales, Crr, deformation k) are weight-averaged linearly: P = sum(w_i P_i). No hard pops: blend weights are a monotone, linear ramp over a 0.5 m transition (no overshoot, no discontinuity). Continuity bound: per physics tick (120 Hz) the change in any blended parameter is at most |P_a - P_b| x (v x dt / 0.5 m) x 1.05, e.g. mu_peak scale step <= 0.35 x 0.5 x 1.05 = 0.184 for tarmac->gravel at 30 m/s. No temporal smoothing is added; the tire model's relaxation length (and the 0.5 m ramp, about 2 ticks at 30 m/s) filters the force step.
- **v1 surface set (ids):** tarmac, tarmac_wet, dirt, gravel, grass, mud, deep_mud. Multipliers (vs dry tarmac, slide scale = table sliding mu / 0.80): tarmac_wet 0.70/0.69/1.0, dirt 0.75/0.81/1.6, grass 0.50/0.50/1.6, deep_mud 0.35/0.375/2.5. Crr: wet 0.014, dirt 0.022, grass 0.030, deep_mud 0.14. Deformation k: dirt 0.00001, grass 0.00001, deep_mud 0.0005. Gravel and mud unchanged.
- **Telemetry:** each wheel reports its dominant surface id and blended weights.

**Ruling (#102, PR #111):** v1 values above are unchanged. The braking metric is the locked-wheel stop at 20 m/s (same brake torque, flat ground), so it depends on sliding mu plus surface drag. Measured: tarmac 21.8 m, dirt 26.3, gravel 28.0, tarmac_wet 31.3, deep_mud 34.2, mud 34.6, grass 40.1. Accepted ordering: tarmac < dirt < tarmac_wet < each of {deep_mud, mud, grass}, with no order asserted among those three (grass is longest: slippery, and little drag to help). The "deep mud stops shortest of the slow surfaces" expectation is dropped; deep mud's identity is instead drag: unbraked coast-down 20->15 m/s time must order deep_mud < mud < grass < dirt < tarmac_wet < tarmac. Revisit in M3 tuning if grass braking feels worse than mud in playtests.

**Ruling (#19, PR #115):** the original '<0.02 mu_peak per tick' target is unachievable at 120 Hz (0.25 m per tick at 30 m/s against a 0.5 m ramp; measured max 0.174, monotone linear). Accepted: option (a), ramp-implied bound above. Transition width stays 0.5 m, no extra smoothing. Revisit width (up to 1.0 m) in M3 if surface-edge crossings feel snappy in playtests.

## Open questions
- Should mud cause tires to clog (grip reduced until wheels spin it off)? Fun but complex — candidate for M5.
- Dynamic weather in v1?

## Rulings from builder-interpretation reviews (#164, #183)
- **Tarmac particles / marks (#128):** tarmac emits only on slip: rolling emission ~0 (0.05, bound 0.25) and full emission on lock-up (replaces ">= 2 wheels while rolling"). Particle counts read via `live_particle_estimate()`. Dirt vs mud screenshot crop-mean margin 8.6/255 vs threshold 8 is accepted as an `(estimate)`; the human screenshot review stays non-blocking.
- **Surface weight cache (#159):** "first physics tick <= 2x median" is gated as the cost of the first surface query after load (frame wall time is too noisy). In-place image edits still require `invalidate_cache()`. `Wheel.surface_weights` stays as a Dictionary view for tests.
