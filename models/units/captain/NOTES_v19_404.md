# v19 - #404 captain Bronze / Iron / Royal trims (additive)

Approved by Michael: look and publish, 2026-11-27 00:13 (Europe/Athens), relayed by COO.
Additive only: no existing file or tag changed (`ae_raid_captain_rigged_lod{0,1,2}.glb`, unrigged `ae_raid_captain_lod*`, `models.manifest.json`, v1..v18 untouched).
Labels Bronze / Iron / Royal; file suffixes `_bronze / _iron / _royal` (same as v16 rider and engines — not the `_silver / _gold` used on v17/v18 horse and knight). Kings are excluded.

## New file keys (canonical)

`models/units/captain/ae_raid_captain_rigged_{bronze,iron,royal}_lod{0,1,2}.glb`

These sit beside the live un-tiered clip-rig (`models/units/captain/ae_raid_captain_rigged_lod{0,1,2}.glb`). Same folder, new names.

## Sizes and LODs

| tier | LOD | path | bytes | KB (SI) | tris |
|---|---|---|---:|---:|---:|
| Bronze | 0 | `models/units/captain/ae_raid_captain_rigged_bronze_lod0.glb` | 163432 | 163.4 | 1496 |
| Bronze | 1 | `models/units/captain/ae_raid_captain_rigged_bronze_lod1.glb` | 123356 | 123.4 | 796 |
| Bronze | 2 | `models/units/captain/ae_raid_captain_rigged_bronze_lod2.glb` | 105228 | 105.2 | 400 |
| Iron | 0 | `models/units/captain/ae_raid_captain_rigged_iron_lod0.glb` | 166976 | 167.0 | 1496 |
| Iron | 1 | `models/units/captain/ae_raid_captain_rigged_iron_lod1.glb` | 124972 | 125.0 | 796 |
| Iron | 2 | `models/units/captain/ae_raid_captain_rigged_iron_lod2.glb` | 105516 | 105.5 | 400 |
| Royal | 0 | `models/units/captain/ae_raid_captain_rigged_royal_lod0.glb` | 166964 | 167.0 | 1496 |
| Royal | 1 | `models/units/captain/ae_raid_captain_rigged_royal_lod1.glb` | 128056 | 128.1 | 796 |
| Royal | 2 | `models/units/captain/ae_raid_captain_rigged_royal_lod2.glb` | 106916 | 106.9 | 400 |

Texture-only: geometry, joints, skin weights, clips and UVs are byte-identical to the v15/v16 source clip-rig and across tiers; only the base-colour WebP differs. Source LOD0 was 165,032 B.

## Look

- **Bronze:** dull brown / aged bronze plate, crimson cape (same as source).
- **Iron:** cool steel plate with painted rivets, crimson cape. Look left as the approved "unchanged" Iron.
- **Royal:** pale yellow gold plate, ivory edges, deep purple cape / cowl / crest (distance cue).

## Who uses which tier

- **Squad captains only** (the battle commander). Game currently loads `clipRigLevels("captain")` → `models/units/captain/ae_raid_captain_rigged_lod{0,1,2}.glb`. Swap that path for the matching tier file: `.../ae_raid_captain_rigged_<tier>_lod{n}.glb`.
- **Never kings.** Kings get no armour / no captain trim. Duel-mode commanders still use the empire KingModel mesh — do not retarget those to these files.
- The unrigged `ae_raid_captain_lod*` files are unused in battle and were not tiered.

## Wiring hints (Engineer)

1. Same 24-joint warrior/Hips skeleton, same 8 clips: Idle_11, Walking, Running, Right_Hand_Sword_Slash, Hit_Reaction, Dead, Sword_Parry, Combat_Stance. Clip names and durations unchanged.
2. Fitted to `UNIT_H.man` = 2 m, same as the live captain.
3. Loader already used on the live captain: `EXT_meshopt_compression`, `EXT_texture_webp`, `KHR_mesh_quantization` (MeshoptDecoder + webp).
4. Material_0 stays BLEND, double-sided, metalness=1, roughness=1, emissive [1,1,1].
5. `models.manifest.v19.json` is a fragment: `models.manifest.json` was not edited. Append the entries when wiring (same as v17).
6. Prefer `https://raw.githubusercontent.com/rwsmw6pwsv-art/ae-models-units/v19/<path>` (jsDelivr has historically 403'd this package when over 50 MB).

## Checks (local, before publish)

- glTF-Validator 2.0.0-dev.3.10: 0 errors (same 2 inherited warnings as the source: MESH_PRIMITIVE_GENERATED_TANGENT_SPACE, NODE_SKINNED_MESH_NON_ROOT).
- Preserve check 9/9: nodes, TRS, 24 joints, skin weights, positions/normals, triangle set, 8 clip names.
