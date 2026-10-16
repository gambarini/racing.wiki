# Cars and Progression

## Car classes (launch target)
| Class | Drivetrain | Feel | Example archetype |
|---|---|---|---|
| Hatch | FWD, ~150–200 hp | Forgiving, learn weight transfer & lift-off | 90s hot hatch |
| Classic | RWD, ~200–250 hp | Power oversteer, the "sideways" class | 70s/80s rally coupe |
| Group 4x4 | AWD, ~300–400 hp | Fast, grippy, predictable | 2000s rally car |
| Supercar RX | AWD, ~600 hp | Brutal launches, very fast | Modern rallycross |

Vertical slice ships **one car** (likely the RWD classic: most expressive) plus one AWD to prove the drivetrain range.

All cars are **fictional** designs inspired by eras (avoids licensing).

## Car data
Each car is a `VehicleDefinition` resource: mass, CoM, inertia, wheelbase/track, suspension per axle, tire parameters, engine torque curve, gear ratios, diff setup, aero, visual scene, audio set. See [[Vehicle Physics Design]].

## Upgrades (career)
- Tiers per area: engine, gearbox, suspension, tires (surface-specific compounds), brakes, weight reduction.
- Upgrades change data parameters only — no special-case code.
- Simple **setup** options exposed to players: brake bias, diff lock, ride height, spring stiffness (soft/medium/hard), gear length. Each setup option has a one-line plain-language explanation.

## Career structure
- Championships per class, 4–6 events each.
- Credits from results buy cars/upgrades. Championship wins unlock the next class.
- Optional events: one-make challenges, mud-only events, time trials.

## Open questions
- Livery editor? (Later — high value for community, medium cost.)
- Car damage costs credits in career?
