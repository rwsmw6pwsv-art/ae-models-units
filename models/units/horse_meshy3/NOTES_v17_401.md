# v17 - #401 armoured horse tiers + knight tiers + swords (additive)

Approved by Michael: hand-over 2026-11-26 17:12 (Europe/Athens). Additive only: no existing file or tag changed
(horse_stylized.glb, models.manifest.json, v2..v16 untouched). Labels Bronze / Iron / Royal; file names `_bronze / _silver / _gold`
(silver = Iron, gold = Royal). Kings get no armour.

## New file keys
- `models/units/horse_meshy3/ae_horse_meshy3_rebuild_{bronze,silver,gold}_lod{0,1,2}.glb` - armoured horse (Meshy rebuild), 82-joint skeleton, skinned, no clips.
- `models/units/rider_v9/ae_rider_rigged_{bronze,silver,gold}_riding_lod{0,1,2}.glb` - knight, 24 joints, 12 clips (Riding_Idle, Riding_Gallop, Riding_Attack, Riding_Hit, Riding_Fall + base clips).
- `models/units/rider_v9/knight_sword_{bronze,silver,gold}.glb` - 58-tri sword, nodes `Sword` + `Fist`.
- `models/units/clips/horse_stylized_dip.glb` - horse_stylized.glb with damped RunLoop/SlowWalk (30 clips, same 82 joints). Shared clip source for the rebuilt horses.
- `models/units/rider_v9/config/*.json` - sword_socket, fall_detach_v5, riding_params_v5, mounted_clip_map, horse_clip_stats.
- `models.manifest.v17.json` - manifest entries as a fragment (models.manifest.json NOT edited; append when wiring, as v16 did).

## Tiers
Texture-only: geometry, UVs, skin and clips are identical across tiers (hash-verified) - only baseColor (image 0) differs (plus material name
`AE_MeshyHorse_{bronze,iron,gold}` and `extras.aeTier` on the horse). Knights were retextured with Meshy (retexture, original UV) from the approved
"bottom-row" concept: black armour, tier colour on helmet top, pauldrons, gloves. LOD1/LOD2 knight textures are baked from LOD0 (softer).
Horse rebuild tris LOD0/1/2: 1201 / 539 / 232. Knight tris: 1484 / 785 / 387. Sword 58.
Mounted LOD0 total 2,743 tris (budget 1,800 - over; open question for Michael). LOD1 1,382, LOD2 677.

## Wiring spec (Engineer)
1. Who gets it: knights only. Tier -> files via the suffix. Kings/captains: decision pending (recommended: keep plain horse_stylized.glb).
2. Horse: load the rebuilt horse GLB as the mount mesh; take clips from `models/units/clips/horse_stylized_dip.glb` (retarget by joint name, same skeleton). The rebuilt GLB has no `Seat` node:
   take Seat from horse_stylized.glb (`.../Bip01_Spine1_025/Saddle_026_scaleCompensation/Saddle_026/Seat`; same skeleton).
3. Rider pivot under Seat, offset `[0, 0.1825, 0.0589]` Seat-local native units (= `[0, 0.279, 0.09]` m at review scale: horse 1.5287, knight worldScale 1.365).
4. Mounted clip map (`rider_v9/config/mounted_clip_map.json`): Idle/Idle3/SlowIdle/SlowWalk -> Riding_Idle; RunLoop -> Riding_Gallop; Attack -> Riding_Attack
   (hit at 1.9 s); mounted hit -> horse HorseALL_Restless (play 0-1.6 s) + Riding_Hit (0.983 s then Riding_Idle at t%2); riderless horses keep KnockedBack;
   Dying -> Riding_Fall with detach. Replaces Idle_Seated/Combat_Stance/Charge/Hit_Reaction/Dead in the rider row of battleClips.ts and slimRiderCharging().
   Rider clips are rotation-only (loco strips root position).
5. Fall detach (`fall_detach_v5.json`): at t0 = 1.60 s into Dying reparent the rider to the world; over T = 0.70 s move pivot P0 -> L = horseRoot + R_yaw * (-0.30, z -2.70 m) at y = ground + 0.62,
   with a 0.35 m arc (4u(1-u)), rotation slerp to horse yaw. Review scale; native landing (-0.196, z -1.766).
6. Sword: parent `knight_sword_{tier}.glb` to bone matching /righthand$/i (RightHand$) with kingGear `applyGrip`: position [0,-4,0], rotation [0,0,0], scale = knight world scale
   (1.365 in review; applyGrip divides by bone world scale). Blade runs along hand +Y. Same files fix the on-foot slash smear (cut_arm skin fix is baked in).
7. Knight file: height ~1.748 m, positions meshopt-quantised (normalised +-1, ~87.4 scale in IBMs, 0.01 Armature scale). Textures: baseColor 512/256/128 px (LOD0/1/2), webp.
   Horse GLBs use EXT_meshopt_compression, EXT_texture_webp, KHR_mesh_quantization - loader needs MeshoptDecoder + webp support.
8. Known look caveats: LOD1/2 knights softer; Meshy PBR maps not used; whole helmet reads metal; Iron slightly bright; Royal has some black forearm patches.
