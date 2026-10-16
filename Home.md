# Racing — Game Design Wiki

> **Working title:** *Racing*. A 3D off-road racing game where you fight wheel-to-wheel against a full field of cars across dirt, gravel, mud and mixed-surface tracks — driven by vehicle physics convincing enough that every surface change is something you *feel* and *use*.

| | |
|---|---|
| **Genre** | Off-road / rally-style circuit racing (rallycross-like packs) |
| **Engine** | Godot 4 (see [[ADR 001 Engine Choice]]) |
| **Platform** | PC (Windows / macOS / Linux) — keyboard, gamepad, wheel later |
| **Mode (v1)** | Single-player vs AI field |
| **Status** | Pre-production — see [[Roadmap]] |

## Start here
1. [[Vision and Pillars]] — what the game is, and what it is not
2. [[Game Design Document]] — the GDD overview, linking all design pages
3. [[Roadmap]] — milestones and how we get from nothing to a vertical slice

## Design
- [[Core Loop and Race Format]]
- [[Vehicle Physics Design]]
- [[Surfaces]]
- [[AI Opponents]]
- [[Track Design]]
- [[Cars and Progression]]
- [[Controls and Input]]
- [[Camera]]
- [[Audio Design]]
- [[Art Direction]]
- [[Art Pipeline Blender]] — Blender → Godot conventions
- [[UI and HUD]]

## Technical
- [[Tech Architecture]]
- [[Performance Budgets]]
- [[ADR 001 Engine Choice]]
- [[Physics Tuning and Telemetry]]
- [[Agent Build Pipeline]] — how agents design, build, QA and ship the roadmap
- [[Build Sessions]] — reports from each build session

## Reference
- [[Glossary]]
- [[References and Inspiration]]

## How this wiki works
- The wiki is the **source of truth for design intent**. Code is the source of truth for behavior.
- Every page has an **Open questions** section. Resolve a question → move the answer into the body and note it in the page's changelog line.
- Big technical decisions get an ADR page (`ADR NNN Title`).
- Work items live in the GitHub [Project roadmap](https://github.com/users/gambarini/projects/2) and repo [issues](https://github.com/gambarini/racing/issues); wiki pages link to them, not the other way round.
