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

## M2 decisions (design gate for #22-#25)
- **Terrain default (#22):** custom heightmap is the default. Terrain3D is adopted only if it passes every spike criterion in #22 (headless import in CI, deterministic ground height query usable from physics, surface-map sampling by world XZ, under 2 ms frame cost on the reference budget). Otherwise custom heightmap mesh + HeightMapShape3D.
- **Quarry greybox targets (#23):** lap 55-75 s for the M1 car, 10-12 m width on main sections, elevation range 12-25 m, start on tarmac, at least 3 surfaces and one corner with two viable lines, joker route 2-3 s slower than the main line (measured by scripted drive), at least 1 crest and 1 compression.
- **Timing (#24):** checkpoints are ordered gates (min 8 per lap, 3 sectors). A lap counts only when all gates are crossed in order. Wrong-way = velocity dot centre-line tangent < 0 for 2 s. Reset to track puts the car at the last gate, facing the tangent, with 5 s time penalty recorded.
- **Ghost (#25):** records car transform at 60 Hz plus inputs; playback is non-colliding and deterministic within 0.5 m of the recorded position at lap end.

## Open questions
- Terrain plugin choice: default custom heightmap, final answer from spike #22.
- Real-world-inspired venues or fully fictional?
