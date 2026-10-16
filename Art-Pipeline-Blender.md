# Art Pipeline (Blender → Godot)

All models and animations are authored in **Blender**. This page sets the conventions so assets import into Godot correctly the first time and the vehicle code can find what it needs.

## Workflow decision: export `.glb`, keep `.blend` as source
| Option | Verdict |
|---|---|
| **Export glTF binary (`.glb`) into the Godot project** | ✅ **Chosen.** Godot imports it natively; CI and other machines don't need Blender installed |
| Drop `.blend` files into the project (Godot's Blender import) | ❌ Every machine and the CI runner would need Blender installed and configured to import the project |

- Source files: `art-source/<category>/<asset>.blend` plus its `build_<asset>.py` generator (Git LFS for the .blend, outside the Godot project so Godot doesn't scan them).
- Exports: `project/<area>/<asset>/<asset>.glb` (Git LFS).
- Godot-side tweaks (materials overrides, collision, LOD settings) go in the **import settings** (`.glb.import`) or an inherited scene, never by editing the `.glb`.

## Scene setup in Blender
- **Units:** Metric, unit scale 1.0 → 1 Blender unit = 1 m. Model cars at real size.
- **Up axis:** Blender is Z-up; the glTF exporter converts to Godot's Y-up. Leave "+Y Up" enabled on export.
- **Facing:** model the car with its **front facing −Y** in Blender (i.e. looking at it in Front view `Numpad 1` you see the car's nose). After export this becomes **+Z in Godot**, which is Godot's model-front convention. *Verified by the M0 pipeline test (#56): nose −Y in Blender → +Z in Godot, driver's left (+X) stays +X, Blender (x, y, z) → Godot (x, z, −y).*
- **Why the car faces +Z in the glb but drives -Z in game:** deliberate (decision #88). Godot sim forward is -Z; the glTF/Godot model-front is +Z. `VehicleVisual` rotates the model 180 deg about Y once. Artists never pre-rotate or "fix" this in Blender. See Tech-Architecture, "Coordinate and axis conventions".
- **Transforms:** apply rotation and scale (`Ctrl+A`) on every mesh before export. Object scale must be 1.
- **Origins:** car root origin at ground level, centred between the axles. Each wheel's origin at its **hub centre** (it rotates around this point).

## Vehicle model rig (naming contract with code)
The vehicle code finds parts **by name**. Wheels are animated by the physics, not by Blender animations.

```
Car_<name>                (empty, root, at ground centre)
├── body                  (main body mesh)
├── body_damage_*         (optional detachable panels: bumper_f, bumper_r, door_l, ...)
├── wheel_FL / wheel_FR / wheel_RL / wheel_RR   (rim + tire mesh, origin at hub)
├── caliper_FL ...        (non-rotating brake parts, steer with the wheel, don't spin)
├── susp_FL ...           (optional visible suspension arms)
├── steering_wheel        (interior, origin at column axis)
├── body-convcolonly      (simplified convex collision hull, never rendered)
└── markers (empties):
    ├── marker_com            centre-of-mass hint
    ├── marker_cam_bonnet / marker_cam_bumper / marker_cam_cockpit
    ├── marker_exhaust_L / _R  (particles, backfire flames)
    ├── marker_light_*         (headlights, brake lights)
    └── marker_driver          (driver character seat point)
```

- Wheel order is fixed: **F**ront/**R**ear, **L**eft/**R**ight from the driver's seat.
- Wheel radius is read from data (`VehicleDefinition`), but the mesh must match it — set a `wheel_radius` custom property (metres) on each wheel object and the `Car_<name>` root. It reaches Godot as node metadata `extras` (`node.get_meta("extras")["wheel_radius"]`), **only if the export has Custom Properties on** (`export_extras`, part of the preset).
- Front/rear reference markers for tests and code: `marker_light_head` (front) and `marker_light_brake` (rear). `body-convcolonly` is imported by Godot as an unnamed `StaticBody3D` (the stripped name `body` clashes with the `body` mesh, so Godot auto-names it `@StaticBody3D@…`) holding a `ConvexPolygonShape3D`: find it by type, never by name. The hull mesh is not rendered.
- Godot import name suffixes: `-col` (trimesh collision + mesh), `-convcol`, `-colonly`, `-convcolonly` (collision only). Use **convex** for cars, **trimesh `-colonly`** for static track geometry.

## Track / environment models
- Build modular kits (barriers, tyre walls, grandstands, fences, signage) with origin at the base.
- Road/terrain meshes carry **surface info**: either via material name prefix `surf_gravel_*`, `surf_mud_*`, `surf_tarmac_*` ... or a painted surface splat texture — see [[Surfaces]].
- Collision for props: `-convcolonly` simplified hulls; static scenery: `-colonly` low-poly proxy.

## Materials & textures
- Use **Principled BSDF** only; it maps cleanly to Godot's `StandardMaterial3D`. Procedural Blender nodes do **not** export — bake them to textures.
- Texture set per material: Base Color, ORM (Occlusion/Roughness/Metallic packed), Normal (OpenGL / Y+).
- Texel density: ~1024 px/m for cars, ~512 px/m for props; power-of-two sizes.
- **UV1** for the main textures, **UV2** reserved for lightmaps (static track geometry) or the car **dirt/mud mask** (see [[Art Direction]]).
- Car liveries: body uses a separate livery texture slot so liveries can be swapped (and a livery editor added later).

## Polygon & LOD budgets
| Asset | LOD0 tris | Notes |
|---|---|---|
| Player/AI car | 30–60k | incl. wheels; interior only for cockpit view (later) |
| Wheel (each) | 2–4k | |
| Large prop | 2–10k | |
| Small prop | < 1k | |

Godot generates mesh LODs automatically on import; hand-made LODs (`_LOD1`, `_LOD2`) only if the auto ones look bad. See [[Performance Budgets]].

## Animation
- Physics drives the car: wheel spin, steering, suspension travel and body roll are **code**, not keyframes.
- Keyframed animation in Blender for: driver character (steering, gear shift, look), marshals/flag wavers, crowd loops, start lights/gantry, menu/garage presentation shots.
- Use **Actions** with clear names (`driver_steer_L`, `driver_shift_up`, `marshal_wave_yellow`); export with "Animation → NLA strips / all actions". Godot imports them into an `AnimationPlayer`.
- Character rigs: one shared humanoid armature for driver/marshals/crowd so animations can be reused.
- Root motion off for in-car animations.

## Export settings (glTF 2.0)
- Format: **glTF Binary (.glb)**
- Include: Selected objects or a dedicated collection; Custom Properties ✅ (for wheel radius, etc.)
- Transform: +Y Up ✅
- Mesh: Apply Modifiers ✅, UVs ✅, Normals ✅, Tangents ✅, Vertex Colors ✅ (if used)
- Materials: Export; Images: Automatic
- Animation: ✅ when the file has actions; uncheck for static props

Save this as an **Operator Preset** in Blender ("Racing glb") so every export is identical. The preset lives in the repo at `tools/blender/Racing_glb.py` (Blender 5.2: `export_format='GLB'`, `export_yup`, `export_apply`, `export_extras`, `export_tangents`, `export_animations=False` for static assets). Headless scripts load it through `tools/blender/racing_export.py` (`export_racing_glb(path)`); copy it to `<blender config>/scripts/presets/operator/export_scene.gltf/Racing glb.py` for GUI use. Note: Custom Properties is `export_extras` and is **off by default**; cameras/lights are off.

## Checklist before committing an asset
- [ ] Transforms applied, scale = 1, real-world size
- [ ] Origins correct (ground centre / hub centre)
- [ ] Names follow the rig contract
- [ ] Collision hull present
- [ ] Tri count within budget
- [ ] Exported with the "Racing glb" preset
- [ ] Opened in Godot, looks right, faces +Z

Pipeline verified end to end by the M0 test car (#56): `blender -b --python art-source/test/build_test_car.py` regenerates `art-source/test/test_car.blend` and `project/test/test_car/test_car.glb` (byte-identical on re-run); `godot --headless --path project --script res://tests/check_test_car.gd` asserts size, hub positions, +Z nose, convex hull, hidden hull and `wheel_radius`. Copy that pair as the template for new assets.

## Open questions
- Automate exports with a Blender Python script run on demand? (Per-asset `build_<asset>.py` + shared `tools/blender/racing_export.py` exist since #56; an `export_all` runner is still open.)
- Damage deformation: blend shapes (shape keys) vs vertex-shader deformation — decide in M5.
