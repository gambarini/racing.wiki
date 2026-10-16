# Roadmap

Live tracking: **[GitHub Project "Racing Roadmap"](https://github.com/users/gambarini/projects/2)** and repo [milestones](https://github.com/gambarini/racing/milestones). This page explains the *why* of the order.

## Strategy: find the fun first
The riskiest, most important thing is **driving feel** (Pillar 1). Nothing else matters if driving a single car on gravel isn't fun. So we build outward from the car:

```
M1 car feels good → M2 surfaces + one real track → M3 AI pack + rules → M4 vertical slice → M5 content → M6 release
```

Each milestone ends with a **playable build** and a short playtest.

## Milestones
| # | Milestone | Target window | Goal / exit criteria |
|---|---|---|---|
| M0 | Project setup | Oct 19 – Oct 30, 2026 | Godot project, repo structure, LFS, CI building headless, coding conventions |
| M1 | Driving-feel prototype | Nov 2 – Dec 18, 2026 | One RWD car on Proving Ground with tarmac/gravel/mud patches; custom tire model; telemetry overlay; chase cam; gamepad. Passes physics validation tests |
| M2 | Surfaces & first track | Jan 4 – Feb 12, 2027 | Surface blending, all v1 surfaces, Quarry greybox, laps/timing, VFX/SFX per surface, time trial |
| M3 | AI pack & race rules | Feb 15 – Mar 26, 2027 | 7 AI on Quarry, racing line tool, overtaking/defending, grid start, joker lap, penalties, results screen |
| M4 | Vertical slice | Mar 29 – May 28, 2027 | 2 venues art-complete, 2 cars, engine audio model, menus, settings, replays — "a stranger can play a full event" |
| M5 | Content & career | Jun 1 – Aug 27, 2027 | 4 venues, 4 classes, career, upgrades, setups, damage, stretch: ruts |
| M6 | Polish & release | Aug 30 – Oct 29, 2027 | Performance, accessibility, wheel support (if spike succeeds), Steam page, Early Access build |
| — | Later (optional) | — | Online multiplayer, timed rally stages, livery editor, weather |

*Dates assume steady part-time solo development and are for planning only — re-plan at each milestone end.*

## How the roadmap gets built
Timed multi-agent build sessions — see [[Agent Build Pipeline]].

## Labels used on issues
`area:physics`, `area:vehicle`, `area:surfaces`, `area:ai`, `area:race`, `area:track`, `area:camera`, `area:audio`, `area:art`, `area:ui`, `area:input`, `area:tools`, `area:infra`, `area:design`, plus `type:spike`, `type:feature`, `type:task`, `priority:high`, `qa:found`, `blocked`, `needs:split`, `area:level`.
