# Build Session 2026-10-16 (10:53–12:23 UTC; wound down at wind-down time with nothing in flight)

Merge policy: push + PR + squash-merge after QA PASS. Milestones worked: M0 Project setup, M1 Driving-feel prototype.

## Merged (23)
| Issue | PR | Note |
|---|---|---|
| [#1](https://github.com/gambarini/racing/issues/1) Project skeleton | [#60](https://github.com/gambarini/racing/issues/60) | Godot 4.6.2, 120 Hz, Jolt |
| [#6](https://github.com/gambarini/racing/issues/6) CONTRIBUTING.md | [#61](https://github.com/gambarini/racing/issues/61) | |
| [#3](https://github.com/gambarini/racing/issues/3) Git LFS | [#62](https://github.com/gambarini/racing/issues/62) | |
| [#7](https://github.com/gambarini/racing/issues/7) Proving Ground | [#63](https://github.com/gambarini/racing/issues/63) | generated scene + headless check |
| [#56](https://github.com/gambarini/racing/issues/56) Blender→Godot pipeline | [#64](https://github.com/gambarini/racing/issues/64) | deterministic glb |
| [#8](https://github.com/gambarini/racing/issues/8) Vehicle body + raycast suspension | [#65](https://github.com/gambarini/racing/issues/65) | |
| [#5](https://github.com/gambarini/racing/issues/5) GUT 9.6.1 | [#66](https://github.com/gambarini/racing/issues/66) | |
| [#9](https://github.com/gambarini/racing/issues/9) Tire model v1 | [#68](https://github.com/gambarini/racing/issues/68) | |
| [#4](https://github.com/gambarini/racing/issues/4) GitHub Actions CI | [#69](https://github.com/gambarini/racing/issues/69) | also fixed invalid test_car.glb.import |
| [#10](https://github.com/gambarini/racing/issues/10) Wheel spin | [#73](https://github.com/gambarini/racing/issues/73) | implicit wheel/body solve |
| [#13](https://github.com/gambarini/racing/issues/13) DriverInput + steering filter | [#75](https://github.com/gambarini/racing/issues/75) | |
| [#2](https://github.com/gambarini/racing/issues/2) Jolt spike | [#76](https://github.com/gambarini/racing/issues/76) | |
| [#15](https://github.com/gambarini/racing/issues/15) Telemetry overlay + CSV | [#78](https://github.com/gambarini/racing/issues/78) | 1 fix round (re-broken .import) |
| [#77](https://github.com/gambarini/racing/issues/77) Jolt penetration_slop 5 mm | [#80](https://github.com/gambarini/racing/issues/80) | |
| [#74](https://github.com/gambarini/racing/issues/74) Lateral Fy, tire forces on, static_hold removed | [#84](https://github.com/gambarini/racing/issues/84) | |
| [#57](https://github.com/gambarini/racing/issues/57) Blockout car + wheel rig | [#87](https://github.com/gambarini/racing/issues/87) | |
| [#14](https://github.com/gambarini/racing/issues/14) Chase camera v1 | [#86](https://github.com/gambarini/racing/issues/86) | |
| [#82](https://github.com/gambarini/racing/issues/82) Steering geometry + input wiring | [#89](https://github.com/gambarini/racing/issues/89) | |
| [#79](https://github.com/gambarini/racing/issues/79) Overlay in Proving Ground + screenshot | [#90](https://github.com/gambarini/racing/issues/90) | |
| [#70](https://github.com/gambarini/racing/issues/70) Tire check ported to GUT | [#92](https://github.com/gambarini/racing/issues/92) | |
| [#85](https://github.com/gambarini/racing/issues/85) Static friction (no parked creep) | [#94](https://github.com/gambarini/racing/issues/94) | anchor spring per locked braked wheel |
| [#88](https://github.com/gambarini/racing/issues/88) Forward-axis convention (tests/comments) | [#95](https://github.com/gambarini/racing/issues/95) | sim -Z, glb +Z, VehicleVisual 180° adapter |
| [#12](https://github.com/gambarini/racing/issues/12) Surfaces per wheel | [#93](https://github.com/gambarini/racing/issues/93) | design ruling: braking ranges relaxed, linear_damp=0, [#82](https://github.com/gambarini/racing/issues/82) heading bound 8..55° |

Also done without PR: [#67](https://github.com/gambarini/racing/issues/67) wiki Tech Architecture GUT entry (wiki eb90cb2), closed after the session.

## In progress / parked
- [#72](https://github.com/gambarini/racing/issues/72) macOS FreeType errors — draft PR [#91](https://github.com/gambarini/racing/issues/91); could not reproduce on this Mac; needs repro on an affected machine.

## Created this session
QA-found: [#67](https://github.com/gambarini/racing/issues/67), [#70](https://github.com/gambarini/racing/issues/70), [#72](https://github.com/gambarini/racing/issues/72), [#74](https://github.com/gambarini/racing/issues/74), [#77](https://github.com/gambarini/racing/issues/77), [#79](https://github.com/gambarini/racing/issues/79), [#85](https://github.com/gambarini/racing/issues/85), [#88](https://github.com/gambarini/racing/issues/88), [#96](https://github.com/gambarini/racing/issues/96). Design split/new: [#81](https://github.com/gambarini/racing/issues/81), [#83](https://github.com/gambarini/racing/issues/83) (from [#16](https://github.com/gambarini/racing/issues/16), now needs:split), [#82](https://github.com/gambarini/racing/issues/82).
Also [#96](https://github.com/gambarini/racing/issues/96) (static-friction release regression test). Open qa:found now: [#96](https://github.com/gambarini/racing/issues/96), [#72](https://github.com/gambarini/racing/issues/72) (draft PR [#91](https://github.com/gambarini/racing/issues/91)), [#67](https://github.com/gambarini/racing/issues/67).

## Design gates
Acceptance criteria posted for [#1](https://github.com/gambarini/racing/issues/1)–[#5](https://github.com/gambarini/racing/issues/5), [#56](https://github.com/gambarini/racing/issues/56), [#7](https://github.com/gambarini/racing/issues/7)–[#10](https://github.com/gambarini/racing/issues/10), [#13](https://github.com/gambarini/racing/issues/13), [#15](https://github.com/gambarini/racing/issues/15), [#11](https://github.com/gambarini/racing/issues/11), [#12](https://github.com/gambarini/racing/issues/12), [#14](https://github.com/gambarini/racing/issues/14), [#16](https://github.com/gambarini/racing/issues/16) (split), [#17](https://github.com/gambarini/racing/issues/17), [#57](https://github.com/gambarini/racing/issues/57), [#81](https://github.com/gambarini/racing/issues/81)–[#83](https://github.com/gambarini/racing/issues/83). Wiki updated: Vehicle-Physics-Design, Art-Pipeline-Blender, ADR 001, Tech-Architecture, Surfaces, Camera, Performance-Budgets.

## Usage
- 5-hour: 16 % → 68 % (window reset 11:50 UTC) → 40 % at end ≈ 92 points used.
- Weekly: 3 % → 15 % (+12).
- Orchestrator context: 9 % → 29 %.
- Pacing: serial mode 11:34–11:50 (5-hour ≥ 60 %).

## Cost calibration (approx., 5-hour % per agent run)
| Role | Runs | ~cost % | ~minutes |
|---|---|---|---|
| game-designer | 9 | 1.5 | 1–6 |
| gameplay-developer | 21 | 3–5 | 2–8 |
| level-designer | 1 | 3 | 3 |
| technical-artist | 2 | 3–4 | 4–5 |
| qa-tester | 25 | 1–2 | 1–4 |

## Problems seen
1. **Commit signing (1Password SSH agent) failed intermittently** (~11:11, ~11:20–11:24, ~11:27 UTC). [#10](https://github.com/gambarini/racing/issues/10)'s agent was blocked ~5 min; resumed once signing recovered. Unlocking 1Password / allowing the key for the session duration would avoid this.
2. **Report files not written**: agents say their role instructions forbid .md report files, and paths outside the worktree are refused by the sandbox. `.build/reports/` stayed mostly empty; reports went into PR bodies. Reconcile agent defs vs skill launch template (e.g. report path inside the worktree, or "PR body is the report").
3. **LFS + Godot .import**: worktrees without `git lfs pull` make Godot rewrite `test_car.glb.import` as invalid; PR [#78](https://github.com/gambarini/racing/issues/78) committed it and broke CI. Agent defs should require `git lfs pull` before any Godot run.
4. A QA agent created `~/.local/bin/godot` (symlink to Godot.app binary) so run_ci.sh finds `godot` on PATH — outside the repo; remove if unwanted, or document the PATH requirement in README.
5. Permission classifier denied one batched `gh issue create` and one wiki push early on; single calls worked.
6. QA-created issues are not added to Project 2 ([#67](https://github.com/gambarini/racing/issues/67), [#70](https://github.com/gambarini/racing/issues/70), [#72](https://github.com/gambarini/racing/issues/72), [#74](https://github.com/gambarini/racing/issues/74), [#77](https://github.com/gambarini/racing/issues/77), [#79](https://github.com/gambarini/racing/issues/79), [#81](https://github.com/gambarini/racing/issues/81)–[#85](https://github.com/gambarini/racing/issues/85), [#88](https://github.com/gambarini/racing/issues/88) missing from board).
7. Two agent worktrees stayed locked by their processes (agent-a32744421d70225bd, agent-ae0e78329719c38bd); remove with `git worktree remove -f -f` once those processes are gone.

## Recommendations for next session
- Next M1 items (criteria ready): [#11](https://github.com/gambarini/racing/issues/11) powertrain (big — consider splitting), [#81](https://github.com/gambarini/racing/issues/81) validation part A (needs [#11](https://github.com/gambarini/racing/issues/11)), [#17](https://github.com/gambarini/racing/issues/17) profiling spike (needs [#11](https://github.com/gambarini/racing/issues/11)), [#83](https://github.com/gambarini/racing/issues/83) (needs [#81](https://github.com/gambarini/racing/issues/81), [#12](https://github.com/gambarini/racing/issues/12), [#11](https://github.com/gambarini/racing/issues/11)), then [#18](https://github.com/gambarini/racing/issues/18) playtest.
- From M2 onwards tech-reviewer runs after QA — budget ~2 % per PR.
- Fix items 2, 3 and 6 above in the agent definitions / skill before the next run.

## Follow-up after the session
- [#98](https://github.com/gambarini/racing/issues/98): agents write no report files (notes go in PR bodies / QA comments); `git lfs pull` before Godot, and `run_ci.sh` refuses to run on LFS pointers and finds Godot on macOS; agents add the issues they create to the board; the Producer re-probes signing before builds and removes stale locked worktrees.
- [#99](https://github.com/gambarini/racing/issues/99) and local config: commit signing is off for this repo (GitHub still signs the squash merges to main), and the repo and wiki remotes use HTTPS via the `gh` credential helper, so 1Password is no longer in the pipeline.
- The session log moved from issue [#97](https://github.com/gambarini/racing/issues/97) to this wiki ([[Build Sessions]]).
