# Build Session 2026-11-21

- **Start / end:** 09:50Z – 11:21Z (planned end 11:50Z; wound down early: nothing that could finish in time was left)
- **Merge policy:** push + PR + merge
- **Scope:** M1's remaining items are all split / human-check / blocked, so work ran in M3 AI pack & race rules.

## Merged
| Issue | PR | Notes |
|---|---|---|
| [#198](https://github.com/gambarini/racing/issues/198) CI: per-check time budget + timing-gate flake under sharding | [#208](https://github.com/gambarini/racing/pull/208) | Per-check budgets, 480 s ceiling, budget table, [sN] markers, process-tree kill, timing retry now active in shards/GitHub CI. The review caught that the retry was still disabled under CI=1; fixed in one round. QA PASS, review APPROVE. |

## Closed without PR (decision-only, wiki commit fc05853 verified on the remote)
- [#197](https://github.com/gambarini/racing/issues/197) Design: confirm builder interpretations from session 2026-10-25
- [#205](https://github.com/gambarini/racing/issues/205) Design: confirm builder interpretations from session 2026-10-26

## Blocked
- [#203](https://github.com/gambarini/racing/issues/203) AI crab drift in Quarry s~620-760 (draft PR [#209](https://github.com/gambarini/racing/pull/209)): the zone gates are met (0.8: 6.18 m ≤ 6.5; 0.76: 7.05 m ≤ 7.5) after a design ruling scoped it to the zone. But the crab cross-track term compresses the Medium-field best-lap spread to 0.392 s, below the 0.5 s `ai_personality_check` floor (2.658 s without the term). Blocked after 2 fix rounds. **Resume:** the Design decision on #203 says to ramp the crab term continuously over skill 0.70→0.74 and keep SPREAD_MIN 0.5 s.

## Issues created
- [#210](https://github.com/gambarini/racing/issues/210) AI whole-lap excursions at skill 0.8 (s~900, s~1200-1300), split from #203 by design
- [#211](https://github.com/gambarini/racing/issues/211) Tech debt from session 2026-11-21 (PR #208 nits)
- [#212](https://github.com/gambarini/racing/issues/212) Design: confirm builder interpretations from session 2026-11-21

## Open needs:human-check
- [#18](https://github.com/gambarini/racing/issues/18) M1 playtest: does driving feel good?
- [#192](https://github.com/gambarini/racing/issues/192) Human check: AI difficulty presets feel right (#30)
- [#200](https://github.com/gambarini/racing/issues/200) Owner: decide whether build agents get the GitHub `workflow` token scope

## Usage
- 5-hour window: 4 % → 40 % (Δ 36 %); weekly: 1 % → 6 % (Δ 5 %)
- Orchestrator context peaked at 15 %

## Cost calibration (approx., 5-hour %)
| Role | Runs | ≈ % per run | ≈ minutes |
|---|---|---|---|
| gameplay-developer (build) | 2 | 8–10 | 23–75 |
| gameplay-developer (fix round) | 2 | 3–6 | 4–26 |
| qa-tester | 2 | 3 | 13–18 |
| tech-reviewer | 2 | 1 | 1 |
| game-designer | 3 | 1 | 1 |

## Recommendations for next session
1. Resume #203 with the skill-ramp ruling; run ai_personality_check early, not only the sweep.
2. Run builder self-reports through a check: the #203 builder reported "run_ci exit 0" while CI was red. Builders should quote the run_ci summary line in TESTS.
3. #204 and #206 can go now that #198 has merged (their run_ci.sh items were sequenced after it).
4. A build of #198's size took 75 min. In a 2 h session, budget ~1 build + its QA/review per parallel slot.
5. Untracked `project/tests/support/vfx_scenario.gd.uid` in main: commit it or add it to .gitignore.
