# Build Session 2026-10-26

- **Start / end:** 09:12Z – 10:36Z. Planned 2h (end 11:12Z). Wound down early because no new build (≈45 min plus QA and review) fit before the end.
- **Merge policy:** push + PR + merge
- **Usage:** 5-hour 4 % → 32 % (Δ 28), weekly 14 % → 18 % (Δ 4)

## Merged
| Issue | PR | Outcome |
|---|---|---|
| [#179](https://github.com/gambarini/racing/issues/179) Quarry runs not independent in one process | [#201](https://github.com/gambarini/racing/pull/201) | Root cause: Jolt body-id free-list ordering. Each ai_lap_runner run now gets its own physics space, and ai_lap_check does the in-process two-pass determinism compare. QA PASS, review APPROVE. |
| [#187](https://github.com/gambarini/racing/issues/187) AI throttle-on turn-in oversteer | [#202](https://github.com/gambarini/racing/pull/202) | Adds a grip-ellipse throttle cap and slip_target 5. Skill 0.8 no longer spins at s~1050. A design ruling re-scoped the gate to 0.72 (max centre offset 6.21 m against a 6.5 m limit). QA PASS, review APPROVE, verified on the merged tree with #201. |

## In progress
None.

## Issues created
- [#203](https://github.com/gambarini/racing/issues/203): AI crab drift in the Quarry s 620–760 braking zone (the 0.8 offset gate from #187 moved here)
- [#204](https://github.com/gambarini/racing/issues/204): Tech debt from session 2026-10-26 (6 nits from PRs #201–#202)
- [#205](https://github.com/gambarini/racing/issues/205): Design: confirm builder interpretations from session 2026-10-26
- [#206](https://github.com/gambarini/racing/issues/206), [#207](https://github.com/gambarini/racing/issues/207): split children of [#196](https://github.com/gambarini/racing/issues/196) (tooling/tests nits, source nits)

## Design gates
Acceptance criteria were posted for [#198](https://github.com/gambarini/racing/issues/198), [#163](https://github.com/gambarini/racing/issues/163) and [#182](https://github.com/gambarini/racing/issues/182). [#196](https://github.com/gambarini/racing/issues/196) is split into #206 and #207.

## Blocked
None new. [#112](https://github.com/gambarini/racing/issues/112) is still blocked.

## Open needs:human-check
- [#18](https://github.com/gambarini/racing/issues/18) M1 playtest: does driving feel good?
- [#192](https://github.com/gambarini/racing/issues/192) Human check: AI difficulty presets feel right (#30)
- [#200](https://github.com/gambarini/racing/issues/200) Owner: decide whether build agents get the GitHub `workflow` token scope

## Cost calibration
| Role | Runs | Avg minutes | Est. cost % |
|---|---|---|---|
| gameplay-developer | 2 (+1 short follow-up) | 45 | ~6 |
| qa-tester | 2 | 15 | ~2 |
| tech-reviewer | 2 | 13 | ~1.5 |
| game-designer | 3 | 1–2 | ~1 |

Each full item (build + QA + review) took about 75 min of wall time and about 10–12 % of the 5-hour window.

## Notes and recommendations
- The permission check denied the #187 builder's `gh issue create` call. Builders can't file follow-up issues, so the designer filed #203. Consider an allow rule.
- `board.sh` reported "not found" for the freshly created #205 instead of adding it; it was added by hand with `gh project item-add`.
- `merge.sh` pull step hit a ref-lock race (`cannot lock ref refs/remotes/origin/main`) while a reviewer agent was fetching. The merge succeeded and a manual `git pull` fixed it. Consider retrying the pull in merge.sh.
- The QA agent for #202 left a background command running after it reported; it had to be stopped.
- Next session: start with [#198](https://github.com/gambarini/racing/issues/198) (CI per-check budget, priority:high), then [#203](https://github.com/gambarini/racing/issues/203), [#31](https://github.com/gambarini/racing/issues/31), [#190](https://github.com/gambarini/racing/issues/190), and the tech-debt items (#163, #182, #206, #207, #204).
- For a 2h window, about two items fit. Dispatching a third build in the first 15 min would use the slot left idle while QA ran.
