# Build Session 2026-10-17 (2)

- **Start:** 2026-10-17 07:50 UTC. **Planned end:** 11:50 UTC. **Actual end:** 11:20 UTC (wind-down, nothing left in flight).
- **Merge policy:** push + PR + merge.
- **Cooldown:** 08:20–10:32 UTC. The 5-hour window passed 80 % (73 % at start) and work paused until it reset.
- **Milestone:** M2 Surfaces & first track. The open M1 items were skipped, see below.

## Merged (8)
| Issue | PR | Notes |
|---|---|---|
| [#105](https://github.com/gambarini/racing/issues/105) Track spline, ordered gates, lap/sector timing | [#123](https://github.com/gambarini/racing/pull/123) | TrackSpline/Gate/LapTimer in `project/race`; joker flag |
| [#22](https://github.com/gambarini/racing/issues/22) Terrain approach spike | [#124](https://github.com/gambarini/racing/pull/124) | **Custom heightmap**, Terrain3D not adopted. Wiki Track Design updated (see signing note) |
| [#106](https://github.com/gambarini/racing/issues/106) Wrong-way detection and reset to track | [#125](https://github.com/gambarini/racing/pull/125) | RaceMonitor; reset with 5 s penalty, works while flipped |
| [#26](https://github.com/gambarini/racing/issues/26) Second car: AWD | [#126](https://github.com/gambarini/racing/pull/126) | Centre diff 40/60. Gravel 0–20 m/s: AWD 4.25 s vs RWD 7.50 s. Car select in the debug overlay |
| [#20](https://github.com/gambarini/racing/issues/20) Per-surface VFX | [#127](https://github.com/gambarini/racing/pull/127) | 1 review fix round (hot-loop allocations, particle cap, shared TyreMarks) |
| [#21](https://github.com/gambarini/racing/issues/21) Per-surface tyre audio and rumble | [#129](https://github.com/gambarini/racing/pull/129) | 1 review fix round (allocations, voice budget via is_player, rumble gating) |
| [#25](https://github.com/gambarini/racing/issues/25) Time trial with ghost | [#131](https://github.com/gambarini/racing/pull/131) | Tested with synthetic laps; scene wiring tracked in #132 |
| [#103](https://github.com/gambarini/racing/issues/103) Quarry terrain, surface map, base layout | [#134](https://github.com/gambarini/racing/pull/134) | 2133 m lap, 12–13.5 m wide, elevation 12.2–24.8 m. Generation is deterministic (3 identical runs) |

Each PR passed QA and tech review before merge, and every PR's CI was green.

## In progress / blocked
- Nothing in progress.
- **Skipped:**
  - [#112](https://github.com/gambarini/racing/issues/112) is blocked and still needs a design/tech review.
  - [#18](https://github.com/gambarini/racing/issues/18) needs human playtesters.
  - [#16](https://github.com/gambarini/racing/issues/16) needs a split.
  - [#72](https://github.com/gambarini/racing/issues/72) couldn't be reproduced.
  - [#117](https://github.com/gambarini/racing/issues/117) is conditional, and its condition isn't met.

## Issues created
- [#128](https://github.com/gambarini/racing/issues/128) VFX: per-surface screenshots and attaching VehicleVfx to car scenes.
- [#130](https://github.com/gambarini/racing/issues/130) Audio: VehicleAudio scene wiring, eyes-closed test, slip threshold tuning.
- [#132](https://github.com/gambarini/racing/issues/132) Time trial: scene wiring and a scripted lap with the real Vehicle.
- [#133](https://github.com/gambarini/racing/issues/133) Terrain: allocation-free `surface_at` for per-tick wheel queries (qa:found).
- [#135](https://github.com/gambarini/racing/issues/135) Tech debt: non-blocking review nits from #106, #26, #25, #20 (per-tick allocations, wrong-way speed floor, Powertrain.step args, shallow duplicate, ghost tick_hz).
- [#136](https://github.com/gambarini/racing/issues/136) Design: confirm the wrong-way clear rule and the flying-lap start (builder interpretations without sign-off).

## Usage
- **5-hour window:**
  - Before the reset: 73 → 84 % (+11).
  - After the reset: 3 → 46 % (+43).
  - About 54 points in total.
- **Weekly:** 26 → 34 % (+8).

## Cost calibration (this session, approximate)
| Role | Avg minutes | Avg 5-hour % |
|---|---|---|
| gameplay-developer | 6 | 4 |
| level-designer | 16 | 6 |
| audio-designer | 5 | 4 |
| qa-tester | 2.5 | 2 |
| tech-reviewer | 1.5 | 1.5 |

## Incidents
- **Wiki commit signing.** The global `~/.gitconfig` signs all commits through 1Password (`op-ssh-sign`), and the agent hit errors from it repeatedly. The racing repo opts out locally (`commit.gpgsign=false`), but fresh wiki clones don't. The level designer's #22 wiki edit therefore couldn't be committed, and the agent correctly refused to change git config. The user approved an unsigned one-off push (wiki `44e2f32`). This is unrelated to the earlier HTTPS + `gh` auth change, which covers push/pull only.
- **Stale PR numbers on #103.** The #103 PR body listed stale quarry_check numbers. The reviewer confirmed generation is deterministic; the actual values are in a PR comment.

## Recommendations for next session
1. **Fix wiki signing permanently.** Either allow builders/designers to set `commit.gpgsign false` in wiki clones in their agent definitions, as the skill already does for reports, or have the user add a global `includeIf` for the wiki. Until then, agents put wiki text in PR bodies.
2. **Publish #103's wiki notes.** They are in the [#134](https://github.com/gambarini/racing/pull/134) body under "Wiki notes" and aren't on the wiki yet; a designer should publish them. Also fix a nit in Track Design: in the Open questions entry for #22, "see below" should be "see above".
3. **Next M2 work:**
   - [#104](https://github.com/gambarini/racing/issues/104) Quarry joker route, crests, telemetry drive. It is high priority and now unblocked.
   - The wiring issues [#128](https://github.com/gambarini/racing/issues/128), [#130](https://github.com/gambarini/racing/issues/130) and [#132](https://github.com/gambarini/racing/issues/132) all need a car-in-track scene. One small "Quarry playable scene" task, with Vehicle, VehicleVfx, VehicleAudio and TimeTrial, would unblock all three.
   - [#133](https://github.com/gambarini/racing/issues/133) is small.
4. **Close or defer #117.** [#116](https://github.com/gambarini/racing/issues/116) met the budget on an idle machine, so the native C++ tick isn't needed now.
5. **Hot-loop allocation checklist.** Unfixed nits are collected in [#135](https://github.com/gambarini/racing/issues/135). Reviewers flagged per-tick allocations in 3 of 8 PRs (#20, #21, #25 nit, #22 nit). Add an "allocation-free physics/process tick" item to the builder checklist.
6. **Start sessions with more 5-hour headroom.** This one began at 73 %, and about 2 h were lost to cooldown.
