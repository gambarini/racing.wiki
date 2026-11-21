# Agent Build Pipeline

How the game is designed, built, tested and delivered by a team of Claude Code agents, orchestrated from one main session in timed **build sessions**.

- Skill: `.claude/skills/roadmap-build/SKILL.md` — run with `/roadmap-build 3h` (or `90m`, `18:30`, `--dry-run`).
- Agent roles: `.claude/agents/*.md`
- Settings: `.claude/build/config.json` (Project IDs, tool paths, pacing thresholds, role mapping)
- Runtime state & reports: `.build/` (gitignored)

## Roles
| Role | Agent | Model | Owns |
|---|---|---|---|
| Producer / Orchestrator | main session | session model | Queue, pacing, dispatch, merges, Project board, session report |
| Game Designer | `game-designer` | sonnet | Acceptance criteria, splitting big issues, wiki design decisions, `area:design` |
| Gameplay & Physics Developer | `gameplay-developer` | sonnet | Code: vehicle, physics, input, camera, race, AI, UI, tools, CI |
| Technical Artist / Modeler | `technical-artist` | sonnet | Blender (headless Python) models, rigs, animation → `.glb`; import checks |
| Level Designer | `level-designer` | sonnet | Track greyboxes, splines, surfaces layout |
| Audio Designer | `audio-designer` | sonnet | Audio systems + procedural placeholder sounds (on demand) |
| QA Tester | `qa-tester` | sonnet | Verify PRs vs acceptance criteria; file `qa:found` issues |
| Tech Reviewer | `tech-reviewer` | sonnet | Architecture/physics/perf review (from M2 onwards) |

## Per-item flow
```
Roadmap queue ─► Designer gate (acceptance criteria / split)
                     │
                     ▼
          Builder agent (worktree, own branch) ──► PR
                     │                              │
         (art needed)└─► Technical Artist ─► PR    ▼
                                              QA tester ── FAIL ─► fix round (max 2) ─► QA
                                                 │ PASS
                                                 ▼
                                       Tech reviewer (M2+, code PRs)
                                                 │ APPROVE
                                                 ▼
                                Producer squash-merges, Project → Done
                                                 │
            new qa:found / sub-issues ◄──────────┘  (re-enter the queue, high-priority bugs first)
```

## Queue order
1. `qa:found` + `priority:high` bugs
2. Milestone order M0 → M6, `priority:high` first, then issue number
3. Skips `blocked`, `needs:split`, `Later (optional)`

Parallel work only for items with **disjoint `area:*` labels** and no dependency.

## Pacing & safety
The Producer checks before each dispatch:
- **Time:** absolute end time; wind-down (no new items) at end − max(30 min, avg task time); hard stop at end with background watchdog timers. Agents commit WIP every ~20 min so a stop loses nothing.
- **Plan usage (5-hour & weekly windows):** < 60 % → up to 2 parallel agents; 60–80 % → serial, finish work in flight first; ≥ 80 % → pause until reset (if before wind-down) or wind down. Per-role cost is calibrated from observed usage deltas and stored in state.
- **Orchestrator context:** lean mode at 60 %, early wind-down at 85 %; state is on disk so compaction or a resumed session continues.
- **Disk:** ≥ 8 GB free required for new worktrees; worktrees cleaned after merges.
- **Authorization:** merge policy (push+PR+merge / PR only / local) asked once per session.

## Session output
- Merged PRs and closed issues on the [[Roadmap]] Project
- A session report page in the wiki (`Build-Session-<date>`), linked from [[Build Sessions]]: merged, in progress, blocked, QA-found issues, usage spent, cost calibration, recommendations.

## Prerequisites
- Git LFS installed (`brew install git-lfs && git lfs install`) — required for art/level/audio roles.
- Godot (`/Applications/Godot.app`) and Blender (`/opt/homebrew/bin/blender`) — paths in config.
- `gh` authenticated with `repo` and `project` scopes.
- Start build sessions from a **fresh** main session for maximum orchestrator context.

## Confirmed builder interpretations: CI time budgets (#198, PR #208, #212)
- **Timing retry:** timing gates (`TIMING_STEPS`) retry once on first failure **everywhere**, including inside CI shards and on GitHub CI. The absolute 50 us gate is NOT loosened; retry is the chosen mechanism. `terrain_alloc_check` (relative-ratio gate that flaked at machine load ~9) is a member of `TIMING_STEPS`. Any new load-sensitive timing check must be added to `TIMING_STEPS`.
- **Budgets:** per-check budgets in `run_ci.sh` (`BUDGET_TABLE`, `BUDGET_DEFAULT` 45 s, `quarry_*` 70 s) are set from current GitHub runner step times at >= 1.6x, not from the stale Oct-26 numbers. Re-derive them from the latest green GitHub run when runner times drift or a check is added; do not copy local-machine times. Total ceiling 480 s (`CI_TOTAL_CEILING`), lock-wait excluded.
- Known nits: `ai_personality` / `ai_tactics` budgets are loose; no per-step timeout; retries are not shown in the final table.
