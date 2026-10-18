# Build Session 2026-10-18

- **Start:** 2026-10-17 23:35 UTC (10:35 AEDT). **Planned end:** 04:35 UTC. **Actual end:** 04:06 UTC, because the queue drained at wind-down.
- **Merge policy:** push + PR + merge.
- **Result:** 7 PRs merged and no items blocked. One 5-hour reset fell inside the session, so there was no cooldown.

## Merged

| Issue | PR | Rounds | Notes |
|---|---|---|---|
| [#168](https://github.com/gambarini/racing/issues/168) Scenario harness `initial_speed` entry | [#169](https://github.com/gambarini/racing/pull/169) | 1 | Spawns grounded, in gear 3, clutch locked. Max Fz is 1.04× static. |
| [#154](https://github.com/gambarini/racing/issues/154) Friction-ellipse budget in RacingLineSolver | [#170](https://github.com/gambarini/racing/pull/170) | 2 (design ruling) | Combined load ≤ 1.000 at skill 1.0. Criterion 4 (speed_scale 1.0) moved to [#171](https://github.com/gambarini/racing/issues/171). The baked line is stale; #171 re-bakes it. |
| [#153](https://github.com/gambarini/racing/issues/153) Quarry checks use temp ghost files | [#172](https://github.com/gambarini/racing/pull/172) | 1 | Ghost vs car worst 0.301 m. Both negative controls fail as intended. |
| [#159](https://github.com/gambarini/racing/issues/159) Eager SurfaceMap weight cache | [#173](https://github.com/gambarini/racing/pull/173) | 2 (QA FAIL: resource leak under `--fixed-fps`) | First query after load is 4 µs, down from about 39 ms when built lazily. |
| [#34](https://github.com/gambarini/racing/issues/34) Headless AI lap test | [#180](https://github.com/gambarini/racing/pull/180) | 2 (design ruling) | 3 of 4 combos hard-gated. The quarry/rwd incident gates are a strict XFAIL tied to [#178](https://github.com/gambarini/racing/issues/178). |
| [#163](https://github.com/gambarini/racing/issues/163) Tech debt (part) | [#181](https://github.com/gambarini/racing/pull/181) | 1 | Fixed the 3 items added after #158. The 41 checklist boxes in the body are still open, so #163 stays open (Refs). |
| [#29](https://github.com/gambarini/racing/issues/29) AI tactics: overtake, defend, avoid, joker | [#176](https://github.com/gambarini/racing/pull/176) | 2 (QA FAIL: joker deferral unexercised) | Reviewed on a tree merged with main: ai_lap_check and ai_tactics_check both pass. |

## Design gates and splits
- Acceptance criteria were posted for [#168](https://github.com/gambarini/racing/issues/168), [#29](https://github.com/gambarini/racing/issues/29), [#31](https://github.com/gambarini/racing/issues/31), [#34](https://github.com/gambarini/racing/issues/34) and [#30](https://github.com/gambarini/racing/issues/30).
- [#33](https://github.com/gambarini/racing/issues/33) was split into [#174](https://github.com/gambarini/racing/issues/174) (track limits) and [#175](https://github.com/gambarini/racing/issues/175) (contact log and penalty).
- [#18](https://github.com/gambarini/racing/issues/18) (M1 playtest) is now `needs:human-check` and assigned to Gustavo.
- The wiki pages AI-Opponents and Core-Loop-and-Race-Format were updated with these rulings: AiPersonality owns skill_scale and speed_scale, and the penalty values are estimates.

## New issues
- [#171](https://github.com/gambarini/racing/issues/171): controller tracking at higher speed_scale, plus the racing-line re-bake.
- [#174](https://github.com/gambarini/racing/issues/174), [#175](https://github.com/gambarini/racing/issues/175): the #33 split.
- [#177](https://github.com/gambarini/racing/issues/177): AI pack robustness, about 1300 grass ticks per car on the joker lap, pass overshoot.
- [#178](https://github.com/gambarini/racing/issues/178): Quarry RWD standing-start lap leaves the road (lap 1 takes 170 s).
- [#179](https://github.com/gambarini/racing/issues/179): Quarry runs are not independent within one process.
- [#182](https://github.com/gambarini/racing/issues/182): tech debt from this session (reviewer and QA nits).
- [#183](https://github.com/gambarini/racing/issues/183): designer to confirm the builders' interpretations.

## Blocked
None.

## Human checks open
- [#18](https://github.com/gambarini/racing/issues/18): M1 playtest, does driving feel good?

## Usage
- **5-hour window:** 25 % → about 50 % before the 01:30 UTC reset, then 11 % → 62 %. Total spend was about 76 % of one window for 7 merges.
- **Weekly:** 53 % → 65 % (+12).
- **Orchestrator context:** 19 % at the end.

## Cost calibration (wall-clock; observed on a loaded machine)

| Role | Avg minutes | Notes |
|---|---|---|
| gameplay-developer | 45–60 (first round), 4–25 (fix round) | Larger M3 items (#29, #34) took about 45–50 min each. |
| qa-tester | 3–20 typical | Two early QA runs took 70+ min of wall time, probably while the machine was asleep. |
| tech-reviewer | 0.5–10 | |
| game-designer | 1–3 | |

One full item (build + QA + review, including a fix round) cost about 8–10 % of the 5-hour window.

## Recommendations for next session
1. **Machine load:** at 3 concurrent run_ci.sh runs the load average reached 8–14, and the wall-time checks (quarry_timetrial_check, telemetry_check, the ghost byte-identical check) flaked. Keep it to one CI-running agent at a time, or make those checks load-tolerant (a candidate small issue).
2. **Keep the machine awake** for the session (`caffeinate`). Two QA runs took more than an hour of wall time early in the session.
3. **Next M3 items:** [#178](https://github.com/gambarini/racing/issues/178) (it removes the XFAIL), [#171](https://github.com/gambarini/racing/issues/171), [#31](https://github.com/gambarini/racing/issues/31) recovery (gated), [#30](https://github.com/gambarini/racing/issues/30) personalities (gated), [#174](https://github.com/gambarini/racing/issues/174) and [#175](https://github.com/gambarini/racing/issues/175) penalties, then [#177](https://github.com/gambarini/racing/issues/177).
4. **#163 still has 41 unticked nits.** Merge it with [#182](https://github.com/gambarini/racing/issues/182) into one tech-debt sweep and time-box it to one builder. Point that builder at the body checklist explicitly; this session's builder only found the 3 later additions.
5. **Leftovers from earlier sessions:** close or defer #117, which three sessions have now recommended, and have a designer confirm and close #23 and #24.
