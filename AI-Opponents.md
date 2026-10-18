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
