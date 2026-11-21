# AI Opponents

Pillar 3: close, physical pack racing. AI cars **drive the same physics model as the player** with the same input interface (steer, throttle, brake, handbrake, gear). No grip cheats.

## Layers
1. **Racing line:** per-track spline(s) authored in the editor, with per-point target speed. Target speeds are **generated** by a solver from curvature + surface grip, then hand-tweaked.
2. **Path following:** pure-pursuit / Stanley-style steering controller toward a look-ahead point; PID on speed for throttle/brake. Slip-aware: counter-steers and limits throttle when slip angle exceeds target.
3. **Tactical layer:** lane offsets on the racing line for overtaking/defending, avoiding cars ahead, choosing when to take the joker lap.
4. **Personality:** aggression, consistency (error rate), braking bravery, contact tolerance, skill (fraction of max grip used).
5. **Recovery:** detect stuck/spun/off-track, recover to the nearest line point, request reset if stuck > N seconds.

## Difficulty
- Difficulty scales **skill** (how close to the limit they drive) and **mistake rate**, not car performance.
- Each AI has a skill spread around the difficulty mean so the field isn't a train.

## Rubber-banding policy
- **None in performance.** We will not give AI extra grip or power.
- Allowed: small skill adjustments (±3 %) for AI far out of contention, so lapped cars don't spoil races — clearly documented and disableable in settings.

## Senses
- Ray/shape sensors and a cheap "who is near me" query from the race manager (positions along the track spline).
- Visibility penalties from dust behind cars apply to AI too (slightly later braking reaction in dust clouds) — keeps the pillar fair.

## Tooling
- Debug draw: racing line, target speed colour map, look-ahead point, sensor rays.
- Headless "AI lap test" that runs N laps per car/track and reports lap times and incidents — used in CI later.

## Open questions
- Machine-learned line/speed optimisation later (offline training with our deterministic sim)?
- How much should AI react to the player specifically (rivalries)?

## M3 design gate notes (#27, #28)
- Order: #27 (RacingLine resource + solver) -> #28 (AiDriver) -> #29/#30/#31 -> #34. Controller writes only DriverInputState; no grip/power multipliers.
- Solver: v = sqrt(mu*g/|curvature|) with forward/backward accel and brake passes; targets in estimate until measured against the Quarry scripted-lap 63.95 s.

## M3 design gate notes (#30)
- `skill_scale` / `speed_scale` are owned by a per-driver `AiPersonality` resource (skill, consistency, aggression, braking_bravery, contact_tolerance, 0..1). Effective skill = difficulty mean + seeded per-driver spread (+-0.03, estimate). Presets Easy/Medium/Hard = 0.50/0.594/0.66 (estimate); capped at the highest value #171 verifies.
- AI never modifies car parameters; only `DriverInputState`.

## Rulings from builder-interpretation reviews (#164, #183)
- **Lane offset / racing line (#27):** `lane_offset` is signed, +right of route centre; the joker is a separate line variant. Gravel speed <= tarmac speed at equal curvature. Brake/accel limits are grip-budget `(estimate)`s, not read from the car definition (acceptable until a car-aware solver is needed). `skill_scale` 0.66 is the calibrated cap (0.86 gave a 50 s lap, i.e. over the limit).
- **Driver (#28):** counter-steer toward the slide direction; lap-2 time within 1.10x of the scripted lap (1.091x measured, thin: do not tighten); cross-track measured from road centre. `AiDriver.speed_scale = 0.9` is a **temporary** workaround for running wide at 1.0 (#154 analysis); revisit when AI braking is retuned, do not use it as a difficulty lever (difficulty = skill).
- **Combined load (#154):** measured per sample as a_lat = v_i^2 |kappa_i| and a_long from step i to i+1.
- **Tactics (#29):** lane change bound 0.75 m (was 0.5 m estimate) measured on the start straight; line speed -> target x0.9; "80 %" -> skill scale 0.72; contact = chassis-box overlap; joker = seeded preferred lap in [2, laps-1], taken if no car within 1.5 s, forced on the last lap; defend only when follower is >1 m/s faster, one straight only. All thresholds `(estimate)`.
- **AI lap test (#34):** std-dev computed over laps 2..N; "whole test twice" = two processes compared by `run_ci.sh`. Quarry/RWD XFAIL until #178 lands, then must be a hard pass.

## Confirmed builder interpretations (#197, #205, #203)
- **Effective skill (#171, #30):** effective skill = baked `skill_scale` x `speed_scale` (resolved via `resolve_line`; tests use `speed_scale` 1.0). A re-baked line is accepted when lap time is within +-3 % of the previous line on the new controller (measured +0.15 %). Per-driver spread is **+-0.02** (supersedes the +-0.03 estimate above). Field spread = max - min best lap of an 8-car, 4-lap run.
- **#30 mappings:** minimum overtake gap = lateral clearance; contact tolerance maps to follow distance; a "mistake" = throttle lift (never a steering error or a car-parameter change).
- **Tactics test (#177):** zero car-car contact is asserted in the pack test; joker-lap grass time <= 2 x max(plain, 12 s) (estimate), where plain = `use_joker=false`; plain 3-lap metrics are taken from the first 3 laps of the 4-lap joker race, joker lap 4 only. Stranded = < 2 m/s with a wheel off-road for > 5 s. The added check costs ~47 s CI against a +30 s estimate: accepted, but counts against the #198 CI budget.
- **Determinism (#179):** "carried state reset" = **test-only isolation**. Each `ai_lap_runner` run gets its own physics space (SubViewport `own_world_3d`); root cause is Jolt body-id free-list ordering. `ai_lap_check` runs a two-pass in-process determinism compare by default; this replaces the two-process CSV compare in `run_ci.sh` and counts as "identical lap ticks" in criteria that say "two processes". Production race restarts keep sharing the root space for v1 (lap-tick drift of 1-2 ticks is invisible to the player). **Trigger to revisit:** ghosts, replays or a networked mode need bit-identical restarts; then restarts get a fresh space.
- **Grip limiter (#187):** the grip-ellipse throttle cap and `slip_target` 5 deg apply to **all** AI drivers; shipped defaults (`speed_scale` etc.) are unchanged. Clean effective skill ceiling on Quarry is **0.72** (6.21 m measured). The 0.8 case is split into #203 (zone s 620-760) and #210 (s~900, s 1200-1300).
- **Crab cross-track term (#203, PR #209) ruling:** the term ramps in with skill instead of applying to the shipped field. Gain = `crab_ct_gain` x clamp((skill - 0.70) / 0.04, 0, 1), exposed as AiDriver properties (`crab_ct_skill_start` 0.70, `crab_ct_skill_ramp` 0.04; estimates). Reason: shipped presets top out at 0.66 (+0.02 spread = 0.68), so the shipped field is untouched and `ai_personality_check` keeps its 0.5 s floor (2.658 s Medium spread without the term; 0.392 s with it compresses the field, which breaks "personalities are distinguishable"). `SPREAD_MIN` was not recalibrated for this reason. **Superseded in part (owner decision, PR #227, merged):** `SPREAD_MIN` in `ai_personality_check` is now **0.3 s** (measured Medium spread 0.43-0.73 s across platforms); the skill ramp still stands. Zone gates at 0.76 and 0.8 are unaffected (full gain at >= 0.74).

- **Zone max offset (#203, PR #209, #212):** "zone max offset s 620-760" = the per-tick centre offset in the `ai_grip_sweep` tool over s 620-760 (same quantity as the `AI_CSV` column). #203 covers that zone only; whole-lap excursions at 0.8 (s~900, s 1200-1300) are #210. Zone gates: 0.8 x1 <= 6.5 m (hard), 0.76 x1 <= 7.5 m (estimate).

## Open questions (added)
- Fresh physics space on production race restart: deferred until replay/ghost/netcode needs it (see #179 ruling).
- If the Hard preset is ever raised above 0.70, re-measure the Medium/Hard field spread with the crab term active.
