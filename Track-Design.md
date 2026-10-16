# Track Design

## Principles
1. **Mixed surfaces create decisions.** Every track has at least one corner where surface change makes two lines viable.
2. **Width for pack racing.** Minimum ~10–12 m on main sections, wider at the first corner after the start; pinch points are deliberate and rare.
3. **Rhythm.** Alternate high-speed sweepers, braking zones and technical sections. Avoid long straights without a decision.
4. **Joker lap** route is ~2–3 s longer at racing speed and rejoins at a point where it creates position battles.
5. **Readability.** Corners announce themselves: crests show tyre walls/trees, surface changes are visually distinct at 120 km/h.
6. **Elevation & bumps** matter for suspension feel — every track needs jumps/crests, compressions and rough patches.

## Venue plan (vertical slice → launch)
| Venue | Character | Surfaces | Milestone |
|---|---|---|---|
| Test pad "Proving Ground" | Flat area with surface patches, slalom, circle, slope | All | M1 |
| Quarry | Tight, technical, rocky, elevation | Gravel, hard dirt, tarmac start | M2 |
| Farmland | Fast, flowing, muddy low sections | Dirt, mud, grass | M3–M4 |
| Forest rallycross | Classic RX: tarmac + gravel split | Tarmac, gravel | M4 |
| Coastal dunes (later) | Sand, water splash | Sand, wet dirt | M5 |

Each venue ships 2–3 layout variants (reverse, short, long).

## Production pipeline
1. **Paper/top-down sketch** with corner names, surface zones, joker route.
2. **Greybox in Godot** — terrain + CSG/simple meshes, surface map painted, racing line spline.
3. **Drive test** with M1 car + telemetry; iterate layout before any art.
4. **AI pass** — racing line, target speeds, AI lap test.
5. **Art pass** — terrain materials, props, foliage, lighting.
6. **Polish** — audio zones, crowd, trackside detail, performance pass.

## Tools to build
- Track spline tool (racing line, checkpoints, sector splits, start grid, joker detection).
- Surface painter (splat map bake from terrain materials).
- Terrain: evaluate Godot terrain plugins (e.g. Terrain3D) vs custom heightmap meshes — decide in M2.

## Open questions
- Terrain plugin choice and how surface maps integrate with it.
- Real-world-inspired venues or fully fictional?
