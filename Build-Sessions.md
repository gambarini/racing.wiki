# Build Sessions

Reports of timed multi-agent build sessions (`/roadmap-build`), newest first. Each session has its own page; see [[Agent Build Pipeline]] for how sessions run.

| Date | Duration | Merged | Highlights | Report |
|---|---|---|---|---|
| 2026-11-21 (2) | 1 h 15 min (of 2 h; early wind-down at 81 % 5-hour usage) | 3 PRs | M1 playtest bugs: Quarry readability (terrain winding fix, markers, boards) [#214](https://github.com/gambarini/racing/issues/214); self-steer diagnosed as no defect + regression guard [#215](https://github.com/gambarini/racing/issues/215); spin camera yaw cap + car front/back cue [#216](https://github.com/gambarini/racing/issues/216) | [[Build Session 2026-11-21 (2)|Build-Session-2026-11-21-2]] |
| 2026-11-21 | 1 h 31 min (of 2 h; early wind-down) | 1 PR | M3: per-check CI time budgets + timing retry active in shards ([#198](https://github.com/gambarini/racing/issues/198)); [#203](https://github.com/gambarini/racing/issues/203) crab-drift fix blocked on the personality-spread floor; design interpretations #197/#205 confirmed | [[Build Session 2026-11-21]] |
| 2026-10-26 | 1 h 24 min (of 2 h; early wind-down) | 2 PRs | M3: Quarry in-process determinism (Jolt body-id ordering, per-run physics space); AI grip-ellipse throttle cap raises clean skill ceiling to 0.72; criteria for #163/#182/#198, #196 split | [[Build Session 2026-10-26]] |
| 2026-10-25 | 3 h 16 min (no cooldown) | 7 PRs | M3: AI grip-tracking fix (0.70 skill), AI personalities/difficulty, track limits, contact penalties, pack robustness; CI sharded under the 10-min timeout | [[Build Session 2026-10-25]] |
| 2026-10-18 | 4 h 30 min (no cooldown) | 7 PRs | M3: friction-ellipse racing line, AI tactics (overtake/defend/avoid/joker), headless AI lap test; M2 leftovers: ghost-file isolation, eager SurfaceMap cache; scenario-harness spawn fix | [[Build Session 2026-10-18]] |
| 2026-10-17 (3) | 8 h (~3.7 h cooldown) | 14 PRs | M2 wrap-up: Quarry joker/crests + car scene with audio, VFX, time trial; alloc-free terrain/wheel lookup. M3 start: racing line solver, AI driver, race manager, joker/penalties/results | [[Build Session 2026-10-17 3]] |
| 2026-10-17 (2) | 3 h 30 min (2 h cooldown) | 8 PRs | M2: track spline + lap timing, wrong-way/reset, terrain spike (custom heightmap), Quarry terrain, AWD car, surface VFX + tyre audio, time trial ghost | [[Build Session 2026-10-17 2]] |
| 2026-10-17 | 1 h 22 min | 10 PRs | M1 powertrain, physics validation A/B, reverse/neutral, GDScript perf under budget; M2 surface defs + per-wheel blending; [#112](https://github.com/gambarini/racing/issues/112) handbrake blocked | [[Build Session 2026-10-17]] |
| 2026-10-16 | 1 h 30 min | 23 PRs | M0 done (except [#72](https://github.com/gambarini/racing/issues/72)); M1 vehicle core: suspension, tire model Fx/Fy, wheel spin, steering, surfaces, static friction, telemetry, chase camera, blockout car | [[Build Session 2026-10-16]] |
