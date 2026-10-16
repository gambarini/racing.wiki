# Performance Budgets

Numbers are initial targets; revisit after M1 profiling.

## Targets
| | Min spec | Recommended |
|---|---|---|
| GPU class | GTX 1060 / RX 580 class (to verify) | RTX 3060 class |
| Resolution / FPS | 1080p @ 60 | 1440p @ 60+ (uncapped option) |
| Physics tick | 120 Hz | 240 Hz (if budget allows) |
| Field size | 8 cars | 12 cars |

## Frame budget @ 60 FPS (16.6 ms, CPU main thread)
| Area | Budget |
|---|---|
| Vehicle sim, all cars (per frame, incl. multiple ticks) | 3.0 ms |
| Engine rigid body physics | 2.0 ms |
| AI | 1.0 ms |
| Gameplay/race logic | 0.5 ms |
| Audio | 0.5 ms |
| Rendering CPU | 6.0 ms |
| Headroom | 3.6 ms |

→ **Per car per physics tick: 0.125 ms at 120 Hz (2 ticks/frame), 0.0625 ms at 240 Hz (4 ticks/frame)** for 12 cars in the 3.0 ms vehicle budget (corrected from the earlier "about 0.1 ms"; #17 uses 0.10 ms at 120 Hz as its pass line). This is the number that decides GDScript vs C# vs GDExtension.

## Memory / content
- Track scene: < 1.5 GB VRAM at high settings.
- Car LOD0 ≤ 60k tris, opponents use LOD1+ beyond 30 m.
- Particles: dust budget capped; quality setting scales lifetime/count.

## Measurement
- Built-in Godot profiler + custom timers around vehicle tick.
- "Stress race": 12 AI cars, worst-case venue, automated 3-lap run reporting avg/p99 frame times — add to CI once stable.
