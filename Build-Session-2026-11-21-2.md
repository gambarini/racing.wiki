# Build Session 2026-11-21 (2)

- **Start:** 2026-11-21 12:32Z, **planned end:** 14:33Z, **actual end:** 13:47Z (ended early: 5-hour usage at the 80 % serial threshold with nothing cheap left; the window reset at 14:10Z, after wind-down, so no new item could start).
- **Merge policy:** push + PR + merge.
- **Focus:** the three priority:high playtest bugs from [#18](https://github.com/gambarini/racing/issues/18).

## Merged
| Issue | PR | Rounds | Minutes | Notes |
|---|---|---|---|---|
| [#215](https://github.com/gambarini/racing/issues/215) Car sometimes steers by itself | [#217](https://github.com/gambarini/racing/pull/217) | 2 | 42 | No defect found: steer 0.000 deg / yaw 0.000 deg/s on flat surfaces; keyboard steer < 0.5 deg after 0.15 s; 5 of 82 Quarry probes > 2 deg/s attributed to bounce/camber. Adds self_steer_check + 2 GUT cases + wiki "Zero-steer behaviour". Fix round: check leaked VehicleAudio streams at exit. |
| [#214](https://github.com/gambarini/racing/issues/214) Quarry readability | [#218](https://github.com/gambarini/racing/pull/218) | 1 | 50 | Root cause: HeightmapTerrain triangle winding was backwards (ground culled from above) + one flat colour. Fixed (visual only), plus surface colours, edge markers, 3 corner boards, start/finish. Lap ticks unchanged. |
| [#216](https://github.com/gambarini/racing/issues/216) Front/back unclear after a spin | [#220](https://github.com/gambarini/racing/pull/220) | 1 | 18 | Chase camera yaw-rate cap 220 deg/s, realigns within 10 deg 0.38 s after spin end; front/back cue (roof stripe, head/tail lights) on blockout_car. Optional wrong-way HUD cue not done. |

Design gate: one batch for #214/#215/#216 (#210 already had criteria in its body).

## In progress / blocked
- None in flight. [#210](https://github.com/gambarini/racing/issues/210) (AI over-limit excursions at 0.8) is next in the queue and has criteria.
- Blocked from earlier sessions: [#203](https://github.com/gambarini/racing/issues/203), [#112](https://github.com/gambarini/racing/issues/112).

## Issues created
- [#219](https://github.com/gambarini/racing/issues/219) Human check: Quarry readable at speed (#214)
- [#221](https://github.com/gambarini/racing/issues/221) Human check: front/back clear after a spin (#216)
- [#222](https://github.com/gambarini/racing/issues/222) Design: confirm builder interpretations from this session
- No QA-found defects, no reviewer nits (M1 items, no separate review).

## Open needs:human-check
[#221](https://github.com/gambarini/racing/issues/221), [#219](https://github.com/gambarini/racing/issues/219), [#200](https://github.com/gambarini/racing/issues/200), [#192](https://github.com/gambarini/racing/issues/192), [#18](https://github.com/gambarini/racing/issues/18)

## Usage
- 5-hour: 52 % -> 81 % (Δ 29). Weekly: 7 % -> 11 % (Δ 4).

| Role | Runs | Avg cost % | Avg minutes |
|---|---|---|---|
| game-designer | 1 | ~2 | 1 |
| level-designer | 1 | ~12 | 34 |
| gameplay-developer | 3 (incl. 1 fix) | ~4 | 10-12 |
| qa-tester | 4 (incl. 1 rerun) | ~2.5 | 8-16 |

## Recommendations
- Starting at 52 % of the 5-hour window left room for about 3 items; start sessions just after a reset for a full run.
- Local run_ci.sh is at 461-482 s against a 480 s ceiling on a loaded machine (QA saw 482 s once). Raise the ceiling or trim the suite before it fails builds.
- run_ci.sh leaves an untracked project/tests/support/vfx_scenario.gd.uid; commit it or gitignore it.
- Owner: play the #18 playtest again with #214/#215/#216 merged and close #219/#221.
