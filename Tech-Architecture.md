# Tech Architecture

## Stack
- **Engine:** Godot 4.x (pin exact version in `project.godot` and README) — see [[ADR 001 Engine Choice]].
- **Physics backend:** Jolt, **verified**: built into Godot 4.6.2 (since 4.4), enabled in `project.godot`; see [[ADR 001 Engine Choice]] follow-ups for limitations.
- **Language:** GDScript for gameplay/UI; vehicle hot loop in **C#** or **GDExtension (C++/Rust)** if profiling demands — decision at end of M1.
- **Content tools:** Blender for models/animation → glTF `.glb` (see [[Art Pipeline Blender]]).
- **Version control:** Git + Git LFS for binary assets (meshes, textures, audio).
- **Test framework:** [GUT](https://github.com/bitwes/Gut) **v9.6.1** (pinned), in `project/addons/gut`, tests in `project/tests/test_<subject>.gd`. Run: `godot --headless --path project -s addons/gut/gut_cmdln.gd -gdir=res://tests -gexit` (see README "Running tests"). Decided in #5.
- **CI:** GitHub Actions — headless Godot import + GUT unit tests + check scripts (#4); export builds to follow.

## Repository layout (proposed)
```
/project            Godot project root (project.godot)
  /core             autoloads: game state, settings, input, save
  /vehicle          vehicle sim: wheel, tire, suspension, powertrain, assists
    /definitions    VehicleDefinition resources per car
  /surfaces         SurfaceDefinition resources + VFX/SFX
  /ai               racing line, driver controller, personalities
  /race             race manager, rules, penalties, timing, grid
  /tracks           one folder per venue (scenes, splines, surface maps)
  /camera
  /audio
  /ui
  /debug            telemetry overlay, recorders
  /tests            GUT tests
/art-source         Blender .blend source files (Git LFS), exported to .glb inside /project
/tools              offline scripts (telemetry analysis, line solver)
/docs               short in-repo docs; design lives in the Wiki
```

## Key systems
| System | Responsibility |
|---|---|
| `VehicleBody` | Owns rigid body; orchestrates wheels, powertrain, assists each physics tick |
| `Wheel` | Contact query, suspension force, wheel spin integration, tire force |
| `TireModel` | Pure function: (slip, load, surface params) → forces. Unit-tested |
| `Powertrain` | Engine, clutch, gearbox, diffs |
| `DriverInput` | Abstraction for player (device) or AI; outputs normalized controls |
| `RaceManager` | Grid, laps, checkpoints, joker, positions, penalties, results |
| `TrackData` | Splines (racing line, centre line), sectors, surface map |
| `Telemetry` | Records channels per tick to ring buffer / CSV |
| `ReplaySystem` | Input + snapshot recording for replays/ghosts |

## Coordinate and axis conventions (decision, #88)
- **Simulation / world forward = -Z** (Godot native: `Camera3D`, `look_at`, `basis.z` = backward). Up = +Y, right = +X, so the driver's left is -X. Everything in `project/vehicle`, camera, AI, track splines and telemetry uses this: `Vehicle` heading = `-global_transform.basis.z`; positive longitudinal speed = motion along -Z.
- **Authored model nose = +Z** in the .glb (glTF/Godot model-front convention; see Art-Pipeline-Blender, nose -Y in Blender). We deliberately do **not** fight the exporter.
- **Single adapter:** `VehicleVisual` owns a `model_root` rotated 180 deg about Y. It is the only place that knows about the flip; all wheel/rig maths in it is in the model frame (nose +Z) and must be commented as such. No other node may carry a compensating 180 deg rotation.
- **Rule for new code:** any node whose forward matters (cars, camera rigs, spawn points, grid slots, checkpoints) documents its forward as -Z. Non-car props with a front (e.g. signs, barriers) follow the same glb rule and are placed with `look_at`, which already means -Z forward.

## Principles
- **Data-driven:** cars, surfaces, tracks, AI personalities are Resources. No car-specific code.
- **Sim separated from presentation:** vehicle sim doesn't know about meshes, audio or particles; presentation reads sim state via signals/properties.
- **Fixed tick sim, interpolated render.**
- **Testable physics core:** tire and powertrain math in pure functions with unit tests.
- **Multiplayer-ready seams:** input abstraction + deterministic tick + state snapshots, even though MP is not v1.

## Open questions
- C# vs GDExtension for the hot loop (C# export to web/consoles has caveats; PC-first makes C# viable).

## Confirmed CI interpretations (#197, #205)
- **CI headroom (#194):** `run_ci.sh` under `CI=1` runs the suites as 3 parallel shard processes; the workflow timeout stays at 10 min and is **not** raised. New checks must fit the budget (budget owned by #198); a check that adds > 60 s needs a justification (estimate).
- **Determinism (#179):** two-pass in-process compare (own physics space per run) is the determinism gate; production restarts share the root space for v1 (see AI Opponents).
