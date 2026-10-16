# ADR 001 — Engine Choice: Godot 4

- **Status:** Accepted (2026-10-16)
- **Deciders:** @gambarini

## Context
We need a 3D engine for a PC-first, single-player off-road racer whose core value is a custom, convincing vehicle physics model. Development is AI-assisted (Claude Code), so text-based, diff-able project files are a big productivity factor. Candidates: Godot 4, Unity 6, Unreal Engine 5.

## Decision
Use **Godot 4** with a **custom raycast/shapecast vehicle model** on top of the engine's rigid-body physics (Jolt backend preferred), not the built-in `VehicleBody3D`.

## Rationale
- **Custom tire model is required regardless of engine** — Godot's `VehicleBody3D`, Unity's `WheelCollider` and Unreal's Chaos Vehicles all fall short of the surface-driven slip behaviour we want, so the engine's vehicle feature isn't the differentiator.
- **Text-based scenes/resources** (`.tscn`, `.tres`) and GDScript/C# are easy to review, diff and edit with AI tooling.
- Open source (MIT): no royalties, can patch the engine if needed.
- Lightweight editor, fast iteration.

## Consequences
- ➖ Fewer off-the-shelf assets/tools than Unity/Unreal (terrain, vegetation, audio middleware).
- ➖ Rendering ceiling below UE5 → stylised-realistic art direction ([[Art Direction]]).
- ➖ No built-in wheel force feedback → GDExtension spike ([[Controls and Input]]).
- ➖ Console ports need third-party porting partners (not v1 scope).
- ➕ Full control of the sim; vehicle code is ours and portable.

## Follow-ups
- ~~Pin Godot version; verify Jolt integration status for that version.~~ **Done (#1, #2, 2026-10-16):**
  - Pinned: **Godot 4.6.2.stable.official.71f334935** (matches `config/godot_version` and README).
  - Jolt is **built into the engine** (not an addon) since 4.4; the old extension is in maintenance mode. Source: [Using Jolt Physics](https://docs.godotengine.org/en/4.6/tutorials/physics/using_jolt_physics.html). `project.godot` sets `physics/3d/physics_engine="Jolt Physics"`; verified by `project/tests/jolt_smoke_check.gd` (setting prints Jolt; box dropped on a static floor rests; `intersect_ray` hits).
  - Jolt limitations relevant to a raycast/shapecast vehicle:
    - **Penetration slop:** default `physics/jolt_physics_3d/simulation/penetration_slop` = 0.02 m, so resting rigid bodies sit ~2 cm into the surface (measured -0.0200 m; -0.0050 m with slop 0.005). Irrelevant to ray suspension, relevant to chassis-vs-ground contact tuning. Not changed (tuning out of scope).
    - `RayCast` `face_index` is -1 unless "Enable Ray Cast Face Index" is set (+~25% `ConcavePolygonShape3D` memory). Use collider/surface metadata, not face index, for surface lookup.
    - Shape queries can return odd normals due to collision margins; prefer rays for wheels, validate shapecast normals if used.
    - Contact impulses are estimated; Baumgarte stabilisation differs (penetration may resolve slower); kinematic-frozen bodies don't report contacts by default.
    - Some joint soft-limit properties unsupported; "Run On Separate Thread" is experimental.
    - Cross-platform determinism is not documented as guaranteed.
- End of M1: decide C# vs GDExtension for the vehicle hot loop based on profiling (12 cars @ target tick).
