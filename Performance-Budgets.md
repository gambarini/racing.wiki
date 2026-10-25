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

## Decision: vehicle hot loop language (#17, PR #118)
Pass line: p99 <= 0.10 ms per car-tick at 120 Hz (12 cars; budget 0.125 ms). Measured on Apple M4, Godot 4.6.2 editor debug build, 12 cars, 1200 ticks:
- Full GDScript tick: mean 122-157 us, p99 304-369 us per car-tick (2.6-3.2 ms p99 for 12 cars, the whole 3.0 ms budget). **GDScript as-is fails.** Split: tire/wheel ~63 %, probe + suspension ~27 %, powertrain ~10 %.
- C++ GDExtension of only the 4-wheel numeric core: 36.9 -> 2.0 us (18x), equal to GDScript within 2e-7 relative. Removes only ~34 us, so not sufficient alone. C# not measured (editor is not the .NET build); out unless the project moves to the .NET build.
- Plan: (1) cheap GDScript fixes, then re-measure (#116); (2) if p99 is still > 0.10 ms, a native C++ GDExtension for the whole per-car tick including a native direct-space ray query (#117, ADR first). Extra cost: a C++ compiler per platform in CI plus a build/ship step (no binaries in git). The raw-interface spike builds in seconds with clang++ (`tools/bench/gdext`).
- Not measured: release build, quiet machine, whole-tick native port.
- QA rerun of the benchmark: p99 125 us per car-tick, 37-50 % below the PR's numbers (the first run was taken on a loaded machine). Still above the 100 us line, so the decision holds.
- **Benches must run on an idle machine.** After the GDScript fixes, [#116](https://github.com/gambarini/racing/issues/116) measured p99 71-75 us per car-tick unloaded ([PR #121](https://github.com/gambarini/racing/pull/121)), under the 100 us pass line.
- Rerun: `tools/bench/run_bench.sh [vehicle|core|all]`.

## Memory / content
- Track scene: < 1.5 GB VRAM at high settings.
- Car LOD0 ≤ 60k tris, opponents use LOD1+ beyond 30 m.
- Particles: dust budget capped; quality setting scales lifetime/count.
- VFX budget ([#20](https://github.com/gambarini/racing/issues/20), [PR #127](https://github.com/gambarini/racing/pull/127)): 75 live particles per wheel = 300 per car `(estimate)`; 400 tyre-mark segments scene-wide via one shared TyreMarks `(estimate)`. Builder's choice, not measured against frame time.

## Measurement
- Built-in Godot profiler + custom timers around vehicle tick.
- "Stress race": 12 AI cars, worst-case venue, automated 3-lap run reporting avg/p99 frame times — add to CI once stable.

## Rulings from builder-interpretation reviews (#164, #183)
- **Allocation stability (#135, #158):** "0 net allocations" = 0 object-count delta + static memory growth < 64 KiB over 600 ticks + the Dictionary hot path removed (grep). `set_car` shallow-dup fixed at the caller (`duplicate(true)`). Telemetry golden 1e-5 = the existing surface_blend/telemetry checks stay unchanged (no golden file exists, none required).
- **Image cache (#133):** the "<= 60 % cost" target was an estimate and is unreachable in GDScript; measured ratio ~0.70, gated at 0.85. Size validation via returned Error plus silent `validate_image()`; duplicate ids occupy one slot each.
- **Frame hitch (#159):** see Surfaces rulings.
