# Core Loop and Race Format

## Moment-to-moment loop (seconds)
Read the surface ahead → choose line and entry speed → manage weight transfer into the corner → balance throttle/slip on exit → position against nearby cars.

## Race loop (minutes)
Grid start → first-corner chaos → settle into pack → pick overtakes (and when to take the joker lap) → defend → finish.

## Meta loop (hours)
Event in a championship → results award points and credits → buy/upgrade cars, unlock classes and venues → next event.

## Race format (v1)
| Element | Rule |
|---|---|
| Field size | 8 cars default (target up to 12, see [[Performance Budgets]]) |
| Start | Standing start from a staggered grid, launch control optional assist |
| Laps | 4–6 laps per heat, 6–8 per final |
| Event | 2 heats → points → grid for the final |
| Joker lap | Each car must take the longer alternative route exactly once per race. Missing it = time penalty |
| Track limits | Leaving the track with all 4 wheels and gaining time → warning, then time penalty |
| Contact | Contact is allowed. Contact that causes a rival to lose a lot of time without self-loss → penalty (see detection below) |
| Retire | Car can be reset to track (time cost) if stuck or flipped |

### Contact penalty detection (first version)
- Log every contact: impulse, which car's front hit which car's side/rear, relative speed.
- If car A hits car B from behind/side with impulse > threshold **and** B loses more than X seconds within 3 s afterwards **and** A gains a position → +N seconds penalty for A.
- Thresholds are tuning data, not code constants.

## Game modes
| Mode | Milestone |
|---|---|
| Free practice (single car, any track) | M1–M2 |
| Quick race (vs AI) | M3 |
| Time trial with ghost | M4 |
| Career championship | M5 |
| Timed rally stages | Later / optional |
| Online multiplayer | Later / optional |

## M3 rulings (design gate #32)
- Quick race on Quarry: 4 laps, standing start, countdown 3 x 1.0 s (estimate).
- Jump start (moving > 0.5 m before GO): +5 s (estimate), ledger reason `jump_start`.
- Joker: mandatory on Quarry, once per race, any lap. Missing it: +10 s (estimate; must exceed the measured +2.54 s Quarry joker cost so skipping never pays). Taking it twice: no extra penalty or bonus.
- All penalties go through one ledger (`add_penalty(car, seconds, reason)`), applied to race result only; lap records stay raw.
- Race ends when all cars finish or 30 s after the first finisher (estimate); rest are DNF.
- Implementation (#149, `RaceManager`): grid rows 8 m (shrinks to fit 12 cars in the flat zone), lateral +/-3 m; positions rank by (laps, last gate, distance past gate) with a 0.3 m hysteresis so side-by-side cars do not flicker; result time = race ticks / 120 + ledger penalties (reset-to-track penalties stay in lap records for now).
- Split into #149 (core manager) and #150 (joker, ledger, results screen).

## Open questions
- Joker lap mandatory on every track, or only some venues? (Quarry: mandatory, ruled in M3.)
- Points system and tie-breaks.
- Do we want a "rewind" feature? It conflicts with the consequence of mistakes but helps accessibility. Proposal: optional, disabled in career on hard difficulty.

## M3 rulings (design gate #33)
- Split into #174 (track limits) and #175 (contact log + penalty).
- Track limits: violation = all 4 wheels off the road; 1st = warning, each further excursion +2.0 s (estimate, reason `track_limits`); excursions debounced 0.5 s (estimate). Partial excursions never count; joker route is legal.
- Contact penalty v1 thresholds (estimates, in a data resource): impulse >= 400 N*s, victim loses >= 1.5 s within 3 s, attacker gains >= 1 position -> +3.0 s `contact`; max one per attacker/victim pair per 5 s.

## Rulings from builder-interpretation reviews (#164, #183)
- **Grid / ranking (#149):** grid spacing = min(8, 77/n) m rows, lateral +-3 m confirmed. Ranking hysteresis 0.3 m and 1 cm quantisation confirmed (determinism). Jump start = tangent displacement from the first countdown tick, measured along the track tangent.
- **Finish time (#149, #150):** finish_time = ticks/120 + ledger penalties. Reset-to-track penalties are mirrored into the ledger with reason `reset` (supersedes the "stay in lap records for now" note above, so they are counted exactly once). Best lap = raw lap, -1 when none.
- **Joker (#150):** only counts while the race timer runs; `joker_lap` = first use. The missed-joker +10 s applies only to finishers on tracks where the joker is required. `race_manager_check` runs with `joker_required=false`.

## Confirmed builder interpretations (#197)
- **Track limits (#174):** off-road = wheel distance to the road centre > local half-width (the joker route is legal). A violation registers on the first tick on which all 4 wheels are off; the excursion ends (debounce) once >= 1 wheel has been back inside for 0.5 s.
- **Contact penalty (#175):** the hit zone is judged on the victim. Pace = victim mean speed over the 1 s before contact; time loss = 3 s - (distance covered in 3 s / pace). Same-pair contacts within 0.25 s are merged into one event; a 5 s cooldown applies per pair. The 400 N*s impulse threshold is **still an estimate**, not measured against real collisions; open question: measure it from `contact_log` in a pack race and replace it, or confirm it.
