# Vision and Pillars

## Elevator pitch
Eight cars, one muddy hairpin, nobody lifting. *Racing* is a wheel-to-wheel off-road racer where the car is a living physical object: it slides on gravel, digs into mud, skips over ruts and bites when it finds tarmac. Winning comes from reading the surface and the pack, not from memorising a grip number.

## Player fantasy
"I'm a rallycross driver throwing a car sideways into a gravel corner, door-to-door with rivals, and I *feel* exactly how much grip I have left."

## Design pillars
Every feature must serve at least one pillar. When two conflict, the earlier pillar wins.

### 1. Physics that feel real — and serve the racing
- The car's behaviour emerges from a simulated tire, suspension and drivetrain model, not from scripted handling.
- **"Convincing", not "simulator"**: we chase *believable cause and effect* (weight transfer, slip, surface grip) while keeping the car controllable on a gamepad.
- Any assist or arcade tweak must be **legible**: the player should never feel the game took control away.

### 2. The surface is the track
- Dirt, gravel, mud, tarmac, grass, snow/water (later) each change grip, rolling resistance and how the car recovers from a slide.
- Mixed-surface corners create meaningful line choices: a tighter line on loose gravel vs a wider one on grippy tarmac.
- Surfaces evolve through a race (lines clean up, ruts form) — *stretch goal*.

### 3. Close, physical pack racing
- 6–12 cars on track at once. Contact is part of racing, but punting should not be the fastest strategy.
- AI drives with the **same physics** as the player — no cheating grip.
- Dust, mud spray and roost reduce visibility behind other cars, rewarding overtakes.

### 4. Readable at speed
- Audio, camera, controller rumble and visual cues (dust, tire marks, suspension movement) communicate grip state.
- The HUD stays minimal; the car itself is the main source of information.

## What this game is NOT (v1)
- Not a hardcore sim with tire temperatures, setup sheets and pit strategy.
- Not an open world.
- Not a kart racer: no power-ups, no rubber-band catch-up beyond what is documented in [[AI Opponents]].
- Not online multiplayer at launch (designed so it can be added later).

## Target audience
- Players of DiRT Rally/Rallycross, WRC, Wreckfest, Art of Rally, Overpass, MudRunner (for the mud feel).
- Comfortable with a gamepad; a meaningful subset will own a wheel.

## Success criteria for the vertical slice
1. Blind playtesters can tell which surface they are on **with eyes closed** (audio + rumble) on at least 3 of 4 surfaces.
2. A playtester's lap time improves measurably over 10 laps (skill expression exists).
3. A race vs 7 AI produces at least one overtake and one position loss for an average player.
4. Stable 60 FPS on target min-spec with a full field (see [[Performance Budgets]]).

## Open questions
- Final title and setting (fictional championship? historical eras?).
- Damage model depth: cosmetic only, or mechanical damage affecting handling?
