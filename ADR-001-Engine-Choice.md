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
- Pin Godot version; verify Jolt integration status for that version.
- End of M1: decide C# vs GDExtension for the vehicle hot loop based on profiling (12 cars @ target tick).
