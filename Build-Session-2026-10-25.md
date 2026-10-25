# Build Session 2026-10-25

- **Start:** 2026-10-25 10:54Z, **end:** 14:10Z (planned 14:54Z; wound down early because nothing fit before the 14:24Z wind-down)
- **Merge policy:** push + PR + merge
- **Usage:** 5-hour window ~60 % used over the session (3 % -> reset at 11:20Z -> 61 %); weekly 3 % -> 13 % (+10). Orchestrator context 19 %.

## Merged (7 PRs, 7 issues done)
| Issue | PR | Notes |
|---|---|---|
| [#163](https://github.com/gambarini/racing/issues/163) tech debt 2026-10-17 (3) | [#185](https://github.com/gambarini/racing/pull/185) | partial; AI-file items deferred, issue stays open (now unblocked) |
| [#171](https://github.com/gambarini/racing/issues/171) AI tracking above 0.6 grip | [#186](https://github.com/gambarini/racing/pull/186) | cause: SteeringFilter speed range halved AI steer; 0.66 = 3 clean laps; 0.80 unreachable, 0.70 highest |
| [#174](https://github.com/gambarini/racing/issues/174) track limits | [#188](https://github.com/gambarini/racing/pull/188) | warning then 2 s penalty |
| [#30](https://github.com/gambarini/racing/issues/30) AI personalities and difficulty | [#189](https://github.com/gambarini/racing/pull/189) | Easy 80.35 / Medium 69.02 / Hard 64.38 s; field spread 2.49 s |
| [#175](https://github.com/gambarini/racing/issues/175) contact log and penalty | [#191](https://github.com/gambarini/racing/pull/191) | 400 N·s impulse threshold is an unmeasured estimate |
| [#177](https://github.com/gambarini/racing/issues/177) AI pack robustness | [#193](https://github.com/gambarini/racing/pull/193) | 2 QA rounds (CI-budget fail, then trimmed 47 s -> 25 s) |
| [#194](https://github.com/gambarini/racing/issues/194) CI over 10-min timeout | [#195](https://github.com/gambarini/racing/pull/195) | run_ci.sh shards checks into 3 parallel processes under CI=1; GitHub CI 5m41s |

Also closed without a PR: [#164](https://github.com/gambarini/racing/issues/164), [#183](https://github.com/gambarini/racing/issues/183) (design rulings, wiki 7c468b9); [#178](https://github.com/gambarini/racing/issues/178) (fixed by #186, verified on main).

## In progress
None.

## Issues created
[#187](https://github.com/gambarini/racing/issues/187) oversteer at effective skill 0.8 · [#190](https://github.com/gambarini/racing/issues/190) physics Vehicle crossing track edge untested · [#192](https://github.com/gambarini/racing/issues/192) human check AI presets · [#194](https://github.com/gambarini/racing/issues/194) CI timeout (done) · [#196](https://github.com/gambarini/racing/issues/196) tech debt from this session · [#197](https://github.com/gambarini/racing/issues/197) design: confirm interpretations from this session

## Blocked
None new. [#112](https://github.com/gambarini/racing/issues/112) remains blocked from earlier.

## Open needs:human-check
- [#192](https://github.com/gambarini/racing/issues/192) AI difficulty presets feel right (#30)
- [#18](https://github.com/gambarini/racing/issues/18) M1 playtest: does driving feel good?

## Cost calibration (observed)
| Role | Avg minutes | Notes |
|---|---|---|
| gameplay-developer | ~18 | 7 builds + 1 fix round |
| qa-tester | ~15 | 9 runs |
| tech-reviewer | ~8 | 7 reviews |
| game-designer | ~5 | 3 batches/rulings |
About 9 % of the 5-hour window per full item (build + QA + review), above the configured 7 %.

## Incidents
- **CI timeout:** main CI hit the 10-min GitHub workflow timeout after #189 and #191 merged; merges were blocked until #195 sharded the checks.
- **Permission:** the agent GitHub token lacks the `workflow` scope; a push touching `.github/workflows/ci.yml` was rejected. Workflow edits need the owner (or a token with that scope).
- QA verifying #178 closed the issue itself instead of leaving it to the orchestrator.
- Briefly 3 concurrent agents (#178 verification overlapping the #194 build and #177 fix round).

## Recommendations for next session
1. Watch GitHub CI wall time after merges: 5m41s now; new headless checks add up fast. Consider a per-check time budget in run_ci.sh.
2. Next in queue: #163 remaining AI-file items, #31 AI recovery, #179 run independence, #187, #190, then #182/#196 tech debt and #197 design.
3. Raise `item_cost_pct` to ~9.
4. Grant `workflow` scope if agents should edit CI workflows.
