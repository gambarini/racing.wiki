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
- **Wrong-way and lap start rulings (#136, M2):**
  - Set: velocity . tangent < 0 and speed >= 3 m/s (estimate) continuously for 2.0 s. Below the speed floor the car counts as "correct heading" (like standstill), so creeping or rolling back near standstill never sets the flag and a flagged car that slows below the floor clears normally.
  - Clear: 0.5 s of *continuous* non-wrong heading (confirmed as built in #106/PR #125; a single wrong tick restarts the 0.5 s). Counters are whole physics ticks at 120 Hz.
  - Lap start, time trial: flying lap, first crossing of gate 0 starts timing (confirmed as built in #105/PR #123).
  - Lap start, race (#32): standing-start mode. Lap 1 is timed from the start signal (lights out) at the grid, not from gate 0; laps 2+ are gate-0 to gate-0. Gate-0 crossing on lap 1 is still required to validate gate order but does not restart the clock. Jumping the start is a race-manager concern (#32), not the timer's.
  - Code changes needed: speed floor in WrongWayDetector; start-signal mode in LapTimer (tracked in a follow-up issue).
- **Ghost (#25):** records car transform at 60 Hz plus inputs; playback is non-colliding and deterministic within 0.5 m of the recorded position at lap end.
- **Quarry layout (#103, [PR #134](https://github.com/gambarini/racing/pull/134), [issue](https://github.com/gambarini/racing/issues/103)):** 700 m x 700 m heightmap (2 m cells) in a quarry bowl, elevation 12-25 m, closed centre line 2133 m with 12 gates, road 13 m nominal, grass off-road. Surfaces by arc length s: tarmac start straight -150..450 m, dirt 450-1000, gravel 1000-1450, dirt/mud 1450-1883, tarmac back to the line. Flat start zone s in [-80, +60] at 16 m. Reviewer-verified check values (`tests/quarry_check.gd`, 4 m probe steps): surface samples tarmac 175 / dirt 229 / gravel 112 / mud 17, min road width 12.0 m. Greybox only: no joker route, props, AI line, off-road variety or benches/cliffs yet. Generated from a control polygon in `project/tracks/quarry/quarry.gd`.

## Terrain decision (#22)
**Custom heightmap. Terrain3D is not adopted.** Quarry (#103) builds on `project/tracks/terrain/` (`HeightmapTerrain`, `TerrainSource`).
- Design: one FORMAT_RF heightmap (1001 x 1001 samples, 1 m cell = 1 km^2) drives `HeightMapShape3D` collision (Jolt), 100 chunk meshes at 2 m step (405k tris), a GDScript bilinear `height_at(x, z)` and a `SurfaceMap` (#19) sampled by world XZ via `surface_at` / `dominant_surface_at`.
- Measured (Apple M4, Godot 4.6.2, `tests/terrain_check.gd`): headless load+build 113 ms; height query vs source 0.000 m at grid points, 3 mm max off-grid vs the continuous source; physics ray vs `height_at` 2.8 mm max; spheres rest within 1 mm of the surface (limit 5 cm); `height_at` 0.26 us, `surface_at` 1.34 us.
- Frame cost (`tools/bench/run_bench.sh terrain`, windowed 1080p, 12 bodies resting): render CPU 0.24 ms mean, physics 0.3 ms mean, whole frame held at the 120 Hz display cap (8.3 ms). Terrain-attributable CPU about 0.6 ms, under the 2 ms line. Metal reported no GPU timestamps, so GPU time is only bounded (< 8.3 ms), not measured.
- Why not Terrain3D: it is a native GDExtension needing per-platform binaries in the repo or CI, the same cost we want to avoid after #117; we could not verify it against the criteria without downloading an external binary, and the custom path already meets every criterion. Revisit only if #103 needs runtime sculpting, clipmap LOD or texture splatting beyond the SurfaceMap.
- Follow-ups for #103: author the heightmap from Blender/Image data (not procedural), add visual LOD/texturing, per-wheel ground query can use the existing downward ray or `height_at` + a slope normal.

## Open questions
- ~~Terrain plugin choice~~ **Decided (#22): custom heightmap**, see "Terrain decision" above.
- Real-world-inspired venues or fully fictional?
