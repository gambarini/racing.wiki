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
| Quarry | Fast, flowing sweepers with elevation, a loose-gravel first corner and a joker detour (ruled #140; was "tight, technical") | Tarmac start, dirt, gravel, short mud | M2 |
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
- **Quarry layout (#103 [PR #134](https://github.com/gambarini/racing/pull/134), redrawn by #104 [PR #139](https://github.com/gambarini/racing/pull/139); character ruled in #140):** 700 m x 700 m heightmap (2 m cells) in a quarry bowl, elevation 12.2-24.8 m, closed centre line **1668 m** with 12 gates, road 10.75 m min (13 m nominal in #103, 18 m at the first corner). Surfaces by arc length s: tarmac to 380, dirt 380-700, gravel 700-1050, dirt 1050-1250, mud 1250-1280, dirt 1280-1338, tarmac 1338-end. Flat start zone s in [-80, +60] at 16 m. Check values (`tests/quarry_check.gd`, 4 m probe steps): tarmac 178 / dirt 146 / gravel 85 / mud 8 samples, start grid slope 0.02 deg.
  - **Character (ruling #140):** fast and flowing, not tight/technical. The #103 layout (2133 m) could not reach the 55-75 s lap with the M1 car on loose surfaces (loose-surface grip limits corners to about 0.7 mu g), so wide sweepers replaced the S-section. Accepted because the lap target and the corner-with-two-lines / joker targets are met and pillar 1 is served by the grip and elevation variety; technical content is carried by the first corner (s 205-315, 18 m wide, loose gravel inside lane), the crest/compression pair and the surface changes. Farmland (M3-M4) must differentiate on mud, low sections and grass rather than on being fast.
  - **Measured (M1 reference car, scripted driver, flying lap):** 63.95 s (first lap from grid 65.90 s). Two first-corner lines: tarmac (+4 m outside) 63.950 s vs inside gravel (-4.5 m) 64.025 s, delta 0.075 s, 8.5 m apart at the apex. Joker: detour of the left-hand bend over s 710-985 (303 m vs 275 m, gravel, 10 m wide, entry/rejoin gantries), +2.54 s; gates 5/6 at s=650/1030 bracket it. Crest at s=105 (-0.70 g), compression at s=160-163 (+0.80 g) from the new `vert_g` telemetry column (8-row smoothing); flat start zone 0.00 g.
  - Greybox only: no rough patches/washboard, props, cliffs/benches or AI line yet. Generated from a control polygon in `project/tracks/quarry/quarry.gd`; reusable drive scene `tracks/quarry/quarry_drive.tscn` for #128/#130/#132.
  - Risk: scripted-drive numbers (lap, joker delta, line delta) move if car physics change; the check ranges will show it. If playtests find the lap too easy/fast, tighten the first corner or add a braking zone before widening the lap range.

## Terrain decision (#22)
**Custom heightmap. Terrain3D is not adopted.** Quarry (#103) builds on `project/tracks/terrain/` (`HeightmapTerrain`, `TerrainSource`).
- Design: one FORMAT_RF heightmap (1001 x 1001 samples, 1 m cell = 1 km^2) drives `HeightMapShape3D` collision (Jolt), 100 chunk meshes at 2 m step (405k tris), a GDScript bilinear `height_at(x, z)` and a `SurfaceMap` (#19) sampled by world XZ via `surface_at` / `dominant_surface_at`.
- Measured (Apple M4, Godot 4.6.2, `tests/terrain_check.gd`): headless load+build 113 ms; height query vs source 0.000 m at grid points, 3 mm max off-grid vs the continuous source; physics ray vs `height_at` 2.8 mm max; spheres rest within 1 mm of the surface (limit 5 cm); `height_at` 0.26 us, `surface_at` 1.34 us.
- Frame cost (`tools/bench/run_bench.sh terrain`, windowed 1080p, 12 bodies resting): render CPU 0.24 ms mean, physics 0.3 ms mean, whole frame held at the 120 Hz display cap (8.3 ms). Terrain-attributable CPU about 0.6 ms, under the 2 ms line. Metal reported no GPU timestamps, so GPU time is only bounded (< 8.3 ms), not measured.
- Why not Terrain3D: it is a native GDExtension needing per-platform binaries in the repo or CI, the same cost we want to avoid after #117; we could not verify it against the criteria without downloading an external binary, and the custom path already meets every criterion. Revisit only if #103 needs runtime sculpting, clipmap LOD or texture splatting beyond the SurfaceMap.
- Follow-ups for #103: author the heightmap from Blender/Image data (not procedural), add visual LOD/texturing, per-wheel ground query can use the existing downward ray or `height_at` + a slope normal.

## Open questions
- ~~Terrain plugin choice~~ **Decided (#22): custom heightmap**, see above.
- Real-world-inspired venues or fully fictional?

## Rulings from builder-interpretation reviews (#164, #183)
- **Quarry (#104):** 1668 m layout confirmed; `quarry_check` minimum length 1500 m (lower bound only guards against a regression to a stub). Lap and joker deltas are measured on the flying lap (lap 2), not the grid lap. Two first-corner lines via the 18 m wide first corner confirmed. `vert_g` is an official telemetry column.
- **Standing-start timing (#141):** confirmed. After `start_standing()` the first gate-0 crossing is consumed silently (validates gate order only); lap 1 runs from the start signal to the next gate-0 crossing. `min_speed` 3.0 m/s stays `(estimate)`.
- **Ghost (#132, #153):** an invalid lap (reset penalty) and a slower lap never replace the best ghost; a lap with a joker counts as normal. The final pose is appended so ghost-vs-car at finish is 0 by construction; therefore the real ghost test is the negative control (1 m offset and 24-tick shift must fail) applied to logged ghost samples in the shared assertion, and ghost-vs-car is asserted on lap 2 only (lap 1 starts from a standing grid). The scene writes `user://ghost_best.dat` by default.
- **Test-only tracks (#34):** Proving Ground is a test-only 30 m tarmac circle, never shipped as a venue. Off-track for Quarry = a grounded wheel on grass; for Proving Ground = more than 4 m from the centre line.

## Rulings from builder-interpretation review (#222, session 2026-11-21 (2))
- **Quarry readability (#214, PR #218), all confirmed:** turn-in = first point with R < 60 m, braking/corner boards 61 m before it. Contrast = (Lmax+0.05)/(Lmin+0.05), with mid-blend zone colours excluded (blend pixels are not a surface a player reads). Edge-marker spacing is measured on exposed edges only (no markers where a wall or cliff already marks the edge). Boards also stand on corners under 100 m radius, 3 in total on the 1668 m layout.
- **Quarry zero-steer probes (#215):** see [[Vehicle Physics Design]], same ruling.
