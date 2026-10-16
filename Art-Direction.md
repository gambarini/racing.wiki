# Art Direction

**Tools:** models and animation in Blender — conventions in [[Art Pipeline Blender]].

## Direction
**Stylised-realistic, weathered and readable.** Realistic proportions, materials and lighting, but simplified detail and slightly boosted colour/contrast so surfaces read instantly at speed. Achievable by a small team in Godot 4 (Forward+ renderer).

## Keywords
Dust in low sun · mud caked on bodywork · tyre-wall chicanes · hay bales · temporary grandstands · overcast northern-European light · late-afternoon golden hour.

## Surface readability (must-haves)
- Gravel = light, grey/beige with visible stones. Dirt = brown, smoother. Mud = dark, glossy, wet. Grass = saturated green. Tarmac = dark, uniform.
- Transitions are clear — no ambiguous blends at corner apexes.

## Cars
- Fictional cars with era-specific design language. ~30–60k tris LOD0, 3–4 LODs.
- Dirt/mud accumulation shader driven by surfaces driven on.
- Deformable/detachable parts later.

## VFX
Dust trails (GPU particles, lingering, affects visibility), gravel roost, mud chunks, water splashes, tyre marks (decal ribbons), sparks.

## Lighting
Baked GI where possible (LightmapGI) for track statics, SDFGI/VoxelGI evaluated vs performance budget. Time-of-day presets, not dynamic cycles in v1.

## Open questions
- Reference board (moodboard) — to be added as images on this page.
