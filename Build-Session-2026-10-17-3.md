# Build Session 2026-10-17 (3)

- **Start:** 2026-10-17 12:43 UTC (23:43 AEDT). **End:** 20:43 UTC (07:43 AEDT, 18 Oct). Duration 8 h.
- **Merge policy:** push + PR + merge.
- **Usage:** 5-hour started at 60 %. It ran serially until the reset at 15:30 UTC, then cooled down for about 2 h (80 % reached at 13:35). After the reset it used 0 → 82 % by 17:30, then cooled down again until the 20:30 reset. Weekly 35 % → 50 %.
- **Agent active time:** about 4 h 15 m of the 8 h. The rest was the two cooldowns.

## Merged (14 PRs)

| Issue | PR | What |
|---|---|---|
| [#104](https://github.com/gambarini/racing/issues/104) | [#139](https://github.com/gambarini/racing/pull/139) | Quarry joker route, crests, telemetry drive test. Layout redrawn to 1668 m. Reusable `quarry_drive.tscn` car-in-track scene |
| [#141](https://github.com/gambarini/racing/issues/141) | [#142](https://github.com/gambarini/racing/pull/142) | Wrong-way 3 m/s speed floor and LapTimer standing-start mode |
| [#143](https://github.com/gambarini/racing/issues/143) | [#145](https://github.com/gambarini/racing/pull/145) | Standing-start gate-1 bug (found by the reviewer of #142) |
| [#130](https://github.com/gambarini/racing/issues/130) | [#144](https://github.com/gambarini/racing/pull/144) | VehicleAudio on the Quarry car, 5/5 surfaces identified headlessly |
| [#128](https://github.com/gambarini/racing/issues/128) | [#146](https://github.com/gambarini/racing/pull/146) | VehicleVfx on the Quarry car, per-surface screenshots in `docs/vfx` |
| [#135](https://github.com/gambarini/racing/issues/135) | [#147](https://github.com/gambarini/racing/pull/147) | Tech debt: allocation-free race/powertrain/ghost ticks |
| [#132](https://github.com/gambarini/racing/issues/132) | [#151](https://github.com/gambarini/racing/pull/151) | TimeTrial and ghost in the Quarry scene, scripted two-lap check |
| [#27](https://github.com/gambarini/racing/issues/27) | [#152](https://github.com/gambarini/racing/pull/152) | Racing line authoring and target speed solver (M3) |
| [#149](https://github.com/gambarini/racing/issues/149) | [#155](https://github.com/gambarini/racing/pull/155) | Race manager core: grid, start, positions, finish (M3) |
| [#28](https://github.com/gambarini/racing/issues/28) | [#156](https://github.com/gambarini/racing/pull/156) | AI driver controller on the player physics path. Quarry flying lap 1.091× the reference (M3) |
| [#133](https://github.com/gambarini/racing/issues/133) | [#157](https://github.com/gambarini/racing/pull/157) | Allocation-free `SurfaceMap.sample_into`, run on an idle machine (ratio ~0.71) |
| [#150](https://github.com/gambarini/racing/issues/150) | [#160](https://github.com/gambarini/racing/pull/160) | Joker enforcement, penalty ledger, results screen (M3) |
| [#148](https://github.com/gambarini/racing/issues/148) | [#161](https://github.com/gambarini/racing/pull/161) | Release-safe AWD guard in `Powertrain.step()` |
| [#158](https://github.com/gambarini/racing/issues/158) | [#162](https://github.com/gambarini/racing/pull/162) | Wheels use `sample_into`, so the physics path has no per-tick Dictionary allocations |


## Closed without a PR
- [#136](https://github.com/gambarini/racing/issues/136): wrong-way and flying-lap rulings. Wiki Track-Design commit 748ce76; code follow-up in #141.
- [#140](https://github.com/gambarini/racing/issues/140): redrawn Quarry character accepted. Wiki commit 2b15240.
- [#32](https://github.com/gambarini/racing/issues/32): split parent, closed after both children (#149, #150) merged.

## Design gates
Acceptance criteria were posted for #128, #130, #132, #133, #143, #27, #28, #148, #153, #154, #158 and #159. #32 was split into #149 and #150, and the M3 rulings went into wiki Core-Loop-and-Race-Format and AI-Opponents.

## Issues created
- QA/review-found: [#140](https://github.com/gambarini/racing/issues/140), [#141](https://github.com/gambarini/racing/issues/141), [#143](https://github.com/gambarini/racing/issues/143), [#148](https://github.com/gambarini/racing/issues/148), [#153](https://github.com/gambarini/racing/issues/153), [#154](https://github.com/gambarini/racing/issues/154), [#158](https://github.com/gambarini/racing/issues/158), [#159](https://github.com/gambarini/racing/issues/159).
- Split children: [#149](https://github.com/gambarini/racing/issues/149), [#150](https://github.com/gambarini/racing/issues/150).
- Follow-ups: [#163](https://github.com/gambarini/racing/issues/163) tech debt (43 nits), [#164](https://github.com/gambarini/racing/issues/164) design confirmation of builder interpretations.

## In progress / blocked
- Nothing in flight at the end of the session.
- [#112](https://github.com/gambarini/racing/issues/112) is still `blocked`. It needs a design and tech review of the handbrake scenario, and its known-fail line is still in every CI log.

## Human checks pending (Gustavo)
- #130: eyes-closed surface audio identification (`quarry_drive.tscn`).
- #128: review the 5 surface screenshots in `docs/vfx`. Dirt and mud are close (crop-mean Δ 8.6/255).

## Cost calibration (5-hour %, this session)

| Role | Avg cost % | Avg minutes |
|---|---|---|
| level-designer | 18 | 48 |
| gameplay-developer | ~5 | 7–12 |
| audio-designer | ~4 | 8 |
| qa-tester | ~2 | 2–6 |
| tech-reviewer | ~1.5 | 1–3 |
| game-designer (gates) | ~1 | 1–2 |

On average one full item (build + QA + review) cost about 6–8 % of the 5-hour window.

## Recommendations for next session
1. **Start right after a 5-hour reset.** The Pro window allows about 12 full items. This session spent about 3.7 h of its 8 h in cooldown.
2. **#154 (friction-circle budget in the racing-line solver) is the next M3 priority.** The AI is capped at `speed_scale=0.9` because of it, and the 1.10× lap margin is thin (1.091×).
3. **M3 next:** #29 tactics, #31 recovery and #34 headless AI lap test. #34 is now unblocked by #27, #28 and #149. Then #30 personalities, which own `skill_scale` and `speed_scale`, and #33 penalties.
4. **M2 leftovers:** #153 (shared `user://` ghost file and the empty ghost-bound check) and #159 (lazy surface cache causes a hitch) are small. #23 and #24 are `needs:split` parents whose work is effectively done. A designer should confirm and close them.
5. **#117:** close or defer it. #116 met the budget on an idle machine. Two sessions have now recommended this.
6. **Permissions:** the tech-reviewer's `gh pr review` call was denied by the permission classifier once (#162). Its APPROVE is in this report but not on the PR. Consider an allow rule for `gh pr review` / `gh pr comment`.
7. **Builder estimates vs. measurements:** marking estimated thresholds "(estimate)" worked well. Builders replaced 4 estimates with measured bounds in the same PR, with no "NEEDS: design" round-trips.
