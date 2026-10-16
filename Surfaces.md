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

## Open questions
- Should mud cause tires to clog (grip reduced until wheels spin it off)? Fun but complex — candidate for M5.
- Dynamic weather in v1?
