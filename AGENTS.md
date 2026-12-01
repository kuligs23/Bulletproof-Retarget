# AGENTS.md — Bulletproof Retarget

One-click animation retargeting add-on for Blender 5.x. Maps any supported humanoid
skeleton standard onto any other and bakes the result as a new action on the target,
writing through FK/IK controls where the target is a control rig (P2M, generated Rigify).

## Repo layout

```
bulletproof_retarget/
  __init__.py        register/unregister of all modules
  skeletons.py       canonical joint set, name normalization, asset prefixes,
                     SkeletonDef (base), P2M + Mixamo defs, detect()
  standards.py       vendor StandardDefs (UE4/5, UEFN, Rigify x3, FreeMoCap Skelly,
                     Daz, VRoid/VRM, CC, ARP, CMU, OptiTrack, HumanIK, Biped, MMD...)
  core.py            the engine: rest alignment, per-frame world-space solve,
                     chain re-aiming, bulk fcurve writing (plain data + mathutils)
  control_rig.py     ControlMap + driver for P2M and generated Rigify rigs
                     (FK / IK Legs / Full IK), residual verification & warnings
  mapping.py         fills/reads the scene's joint->bone mapping (auto or forced)
  heuristic.py       parent-chain guessing for unknown skeletons (fallback)
  generate.py        "New Mixamo Rig" skeleton builder
  ops.py             operators (bpr.retarget, preview, batch, mapping save/load...)
  props.py           scene.bp_retarget property group; enum items are generated
                     from sk.DEFINITIONS, so a new standard shows up in the UI for free
  ui.py              sidebar panel
  blender_manifest.toml   version lives here (bump on user-visible changes)
tests/
  test_standards.py  headless detection matrix (Linux-friendly, see below)
  fixtures/          bone-name lists (unreal_skeletons.json, skelly_bones.json)
  *.ps1 / harness.py Windows-side bake/render comparison matrices
```

## How detection works

- Every standard maps **canonical joint ids** (see `JOINTS` in skeletons.py) to
  candidate bone names. `resolve()` walks the table in **insertion order**, exact
  match first, then a case/separator-insensitive key that keeps numeric suffixes
  (`spine.001` != `spine`), then `normalize()`. A bone is never used twice.
- Spine semantics: `spine` = lowest spine bone above the pelvis, `chest` = the bone
  the clavicles hang from, `spine1`/`spine2` = in-between bones bottom-up. When a
  standard's spine length varies, list `chest` before `spine1/spine2` so it claims
  the highest existing bone first.
- Score (StandardDef.score): `core * (0.85 + 0.15*sig)` where core = fraction of the
  15 CORE_JOINTS resolved and sig saturates after `sig_need` signature hits.
  `exclude` bones or a missing `require` bone multiply the score by 0.6, which puts
  it under the 0.75 detection threshold in `detect()`. `bias` breaks twin-definition
  ties (source vs target variants).
- `ALL` order only matters for **exact** score ties (detect keeps the earlier def).

## Adding a new standard (recipe)

1. In `standards.py`: build the candidate table (`_expand()` handles `{s}/{S}/{Side}`),
   add a `StandardDef` with `signature`, `sig_need`, and — if names overlap other
   standards — `require`/`exclude` so it can't steal rigs (see FREEMOCAP_SKELLY:
   `require=("face",)` keeps real metarigs on RIGIFY_META).
2. Add it to `ALL`. The UI dropdowns and the manual standard override pick it up
   automatically (props.py generates enum items from `sk.DEFINITIONS`).
3. Add a row to the README standards table.
4. Add detection cases to `tests/test_standards.py` `LISTS` (real bone-name lists;
   put full name dumps in `tests/fixtures/`). Include an "own names" sanity check —
   the file already asserts every standard still finds itself in the OWN loop.
5. Bump `blender_manifest.toml` version and update the installed extension (below).

## Testing (headless, Linux)

```
cd Bulletproof-Retarget
blender -b --factory-startup --python tests/test_standards.py -- --root . --out /tmp/std.json
```

Prints one line per case (`STD ok/FAIL ...`) plus the OWN loop; exit is clean if all
pass. The FILES section skips files that don't exist on this machine (author's
Windows exports). Blender here: `/usr/bin/blender` (5.3). Note `bpy.ops.wm.fbx_import`
and `bpy.ops.import_scene.fbx` both work in 5.3; FBX import resets the scene fps to
the file's rate.

## Blender 5.x API gotchas (scripts crash otherwise)

- Actions are **slotted**: fcurves live at
  `action.layers[0].strips[0].channelbags[i].fcurves`. There is no `action.slots`
  and no flat `action.fcurves`.
- Assign via `arm.animation_data.action = act` (no slot juggling).
- Pose-bone fcurve `data_path` looks like `pose.bones["name"].location` — parse the
  bone name with quotes/regex, not `split('.')`.
- The add-on itself already follows these rules in core.py; keep new code consistent.

## Updating the installed extension

Installed at `~/.config/blender/5.3/extensions/blender_org/bulletproof_retarget/`
(**flat** layout: the `.py` files and `blender_manifest.toml` sit at the top level,
no nested package dir). To update: copy the changed files from
`bulletproof_retarget/` over the installed ones (and the manifest after a version
bump). The repo is the source of truth; never edit the installed copy directly.

## Domain notes that are easy to get wrong

- **Rigify head on short spines.** A metarig with only 5 spine bones has no
  `spine.006`, so its head *is* `spine.005`. In `_RIGIFY` and `_rigify_names()` the
  `head` row must come **before** `neck1` in insertion order, with `spine.005` /
  `ORG-spine.005` as a last-resort head candidate — otherwise neck1 steals it and the
  target head never animates. (Fixed for this user's rig; regression case is in
  `tests/test_standards.py`: "Rigify metarig, 5 spine bones".)
- **Generated Rigify rigs** read through ORG/DEF bones but are written through FK/IK
  controls (control_rig.py). The lowest spine joint can't be reached exactly by the
  controls — a small residual warning there is expected, not a bug.
- **FreeMoCap "Skelly"** (FREEMOCAP_SKELLY): root `pelvis`, spine chain
  `spine -> spine.001 -> neck -> face` (`face` = head, `face_end` its end bone),
  clavicles hang from `spine.001`, fingers run through `thumb.carpal.*` and
  `palm.01-04.*` metacarpals (unmapped by design — FreeMoCap's own UE/Daz export
  mappings skip them too), **no toe bones** (feet end in `foot_{s}_end`), no root
  bone. Source facts: `freemocap_blender_addon/.../armatures/freemocap_armature_definition.py`
  and `.../export_3d_model/helpers/bone_naming_mapping.py` in this workspace.
- End joints (`head_end`, `*_04_*`, `toe_end`) are never animated; they only steer
  aim/direction math.

## Local test data (this machine)

- Target character: `../freemocap-test-data/mogjun-anim_1_human5finger_good_v2.blend`
  (397-bone generated Rigify `Armature` + 59-bone custom `metarig`, 5-spine).
- Mocap FBX: `/home/kuligs2/freemocap_data/recordings/<date>/3d_models/<date>.fbx`
  (Skelly, 78 bones, ~15 fps, action range longer than the scene range — use
  `range_mode='ACTION'`).
- End-to-end script used for verification: `/tmp/opencode/e2e_skelly.py`
  (retargets Skelly -> generated rig in FK / IK Legs / Full IK, and -> metarig).
