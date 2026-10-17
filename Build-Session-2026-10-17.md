# Build Session 2026-10-17

- **Window:** 05:33 – 06:55 UTC (planned end 07:33; wound down at 06:55 because no item fitted the remaining time before the 07:03 wind-down)
- **Merge policy:** push + PR + merge
- **Usage:** 5-hour 3 % → 66 % (Δ 63), weekly 17 % → 25 % (Δ 8). Orchestrator context 9 % → 21 %.
- **Serial mode** from 06:31 (5-hour reached 60 %).

## Merged (10 PRs, 11 issues closed)
| Issue | PR | Notes |
|---|---|---|
| [#96](https://github.com/gambarini/racing/issues/96) anchor-release regression tests | [#101](https://github.com/gambarini/racing/pull/101) | tests only |
| [#11](https://github.com/gambarini/racing/issues/11) Powertrain v1 | [#107](https://github.com/gambarini/racing/pull/107) | 0-100 km/h 6.3 s; remainder split to #108 |
| [#81](https://github.com/gambarini/racing/issues/81) Physics validation A | [#110](https://github.com/gambarini/racing/pull/110) | scenario harness, slope rest, determinism |
| [#102](https://github.com/gambarini/racing/issues/102) v1 surface definitions | [#111](https://github.com/gambarini/racing/pull/111) | 2 rounds; designer revised stop-distance criterion |
| [#83](https://github.com/gambarini/racing/issues/83) + [#113](https://github.com/gambarini/racing/issues/113) Physics validation B + understeer tuning | [#114](https://github.com/gambarini/racing/pull/114) | 3 rounds; K 0.81 → 1.14 deg/g; handbrake check informational (KNOWN-FAIL #112) |
| [#19](https://github.com/gambarini/racing/issues/19) Surface blending per wheel | [#115](https://github.com/gambarini/racing/pull/115) | 2 rounds; continuity criterion = ramp-implied bound |
| [#17](https://github.com/gambarini/racing/issues/17) Profiling spike | [#118](https://github.com/gambarini/racing/pull/118) | follow-ups #116, #117 |
| [#109](https://github.com/gambarini/racing/issues/109) Spawn_Slope marker | [#119](https://github.com/gambarini/racing/pull/119) | dropped forward_offset workaround |
| [#108](https://github.com/gambarini/racing/issues/108) Reverse/neutral + steady-state checks | [#120](https://github.com/gambarini/racing/pull/120) | |
| [#116](https://github.com/gambarini/racing/issues/116) Cheap GDScript perf wins | [#121](https://github.com/gambarini/racing/pull/121) | full tick p99 75 → 71 µs (unloaded) |

Design-only work: acceptance criteria for #72, #96, all M2 items (#19–#26), #108, #109, #116; M2 split into #102–#106; wiki updated (Surfaces, Track-Design, Performance-Budgets, Vehicle-Physics-Design).

## In progress
None.

## Blocked
- [#112](https://github.com/gambarini/racing/issues/112) Handbrake turn doesn't separate gravel from tarmac. Blocked after 2 tuning rounds: no handbrake torque value (500–3000 Nm) and no locked_lateral_keep value (0–0.6) passes. Even the run with no handbrake spins the car to 114° on tarmac. The cause is rear lock-up plus large weight transfer (up to 12 kN on one rear wheel). The full tables are in the [#112 comment](https://github.com/gambarini/racing/issues/112#issuecomment-6230664764).

## Skipped
- [#72](https://github.com/gambarini/racing/issues/72) run_ci.sh FreeType errors on macOS: needs a repro on an affected Mac (draft PR #91 could not repro).

## Issues created this session
[#102](https://github.com/gambarini/racing/issues/102)–[#106](https://github.com/gambarini/racing/issues/106) (M2 split), [#108](https://github.com/gambarini/racing/issues/108), [#109](https://github.com/gambarini/racing/issues/109), [#112](https://github.com/gambarini/racing/issues/112), [#113](https://github.com/gambarini/racing/issues/113), [#116](https://github.com/gambarini/racing/issues/116), [#117](https://github.com/gambarini/racing/issues/117)

## Cost calibration (observed, approximate)
| Role | Runs | Avg minutes | Avg 5-hour % |
|---|---|---|---|
| gameplay-developer | 11 (incl. fix rounds) | ~10 | ~4–5 |
| qa-tester | 9 | ~1.5 | ~1–2 |
| tech-reviewer | 2 | ~1 | ~1 |
| game-designer | 7 | ~1 | ~0.5–1 |

The whole session used about 63 % of the 5-hour window for 10 merges, about 6 % per merged PR including QA and design.

## Recommendations for next session
1. **#112 needs a design and tech review before more tuning.** The test scenario itself spins tarmac without the handbrake. Review the scenario's entry script, the weight-transfer model and the locked-wheel model. Consider an opus model for that review.
2. **Re-evaluate #117 (native GDExtension tick).** #17's "GDScript fails the 0.10 ms budget" verdict came from loaded-machine numbers (p99 300+ µs). Measured unloaded, #116 gets p99 71–75 µs, under budget. #117 can probably be closed or deferred. The Performance-Budgets wiki text should say benches must run on an idle machine.
3. **Next M1 item is #18 (playtest)**, which needs a human. M2 is unblocked: #22 terrain spike, #105 spline/lap timing, then #103/#104/#106 and #20/#21 (both now unblocked by #19 and #102). #26 is unblocked by #11.
4. **Agent definitions:**
   - Builders should run `git lfs pull` in new worktrees; the reviewer hit an LFS failure.
   - Designers' wiki pushes were once refused by the permission classifier. It worked later, but it's worth an allow rule.
   - Builders often hand back "partial / NEEDS: design" when a criterion's numbers are only estimates. Designers should mark estimated thresholds as such, so builders can propose a measured bound in the same PR.
5. **#72** stays unrepro'd. Either find an affected Mac or close it as cannot-reproduce.
