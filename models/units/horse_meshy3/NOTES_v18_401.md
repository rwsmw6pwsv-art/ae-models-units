# v18 - #401 armoured horse + knight update (new commit on top of v17; v17 and older tags untouched)

Michael approved 2026-11-26 18:50 Athens ("publish the version with fists as v18"). Same repo paths and file names as v17 - Engineer only bumps the version/tag from v17 to v18. `models.manifest.v17.json` entries are still valid (no paths added or removed); no config JSON changed. `horse_stylized.glb` and every pre-v17 file are untouched.

## Changed files (15 GLBs)
- `models/units/horse_meshy3/ae_horse_meshy3_rebuild_{bronze,silver,gold}_lod0.glb` - LOD0 cut from 1,201 to 929 tris. LOD1/LOD2 horses are byte-identical to v17 (not in this commit).
- `models/units/rider_v9/ae_rider_rigged_{bronze,silver,gold}_riding_lod{0,1,2}.glb` - knights with modelled left fist, attack fix, LOD0 cut.
- `models/units/rider_v9/knight_sword_{bronze,silver,gold}.glb` - sword files, now carrying the right fist.

## What changed
1. **Fists.** Left fist is part of the knight GLB (skinned 100% to `LeftHand`; segmented finger plates, knuckle ridge, thumb; tier metal from the existing atlas, black gaps). **Right fist lives in the sword GLB**: the old 12-tri black `Fist` node is replaced by a 44-tri gauntlet fist wrapping the grip (materials `Gauntlet_<tier>` + `Gauntlet_Black`); it follows the RightHand bone because the sword is socketed there. The socket is unchanged (RightHand, position [0,-4,0], rotation 0, scale = knight world scale, see `rider_v9/config/sword_socket.json`) so no wiring change, but the sword file must still be loaded and attached for the right fist to show. Sword is 90 tris (was 58).
2. **Attack fix (Riding_Attack).** Removed the fused hand-to-thigh triangle (thin gold needle), stripped sword-arm weight from torso/hip vertices, kept the right pauldron/upper arm in the cut, and nudged the sword-arm clip keys (max ~19 deg, 1.1-2.8 s) away from the chest and helmet. Same clip names and durations.
3. **LOD0 cut.** Mounted LOD0 was 2,743 tris; now 1,835 (horse 929 + knight 816 + sword 90). LOD1 1,437, LOD2 729. Vertex-subset cut, raw positions/UVs/skin kept; poke-guided locks.
4. **Left-hand stub** (black wedge) removed and replaced by the fist.
5. **Kings and captains ride the Royal (gold) armoured horse** (`..._gold_lod*.glb`) per Michael; knights use the tier files. Kings get no armour on the rider.

## Checks (local, before publish)
- Poke check: horse body <= 1.9 cm; knight x horse identical to v17/v18 baselines except Riding_Fall rider arm x horse torso 1.3 -> 2.3 cm (left fist grazes the horse; fall max unchanged 3.5 cm). Sword vs horse 0.0.
- Attack crossing: sword-arm tri pairs 310 (v17) -> 114; left-arm numbers unchanged.
- glTF validator: 0 errors on all 21 GLBs in horse_meshy3 + rider_v9.

## Look changes (flagged)
Horse and knight LOD0 slightly more faceted; sword-arm swing nudged; new fist shapes; right fist is a flat tier-colour metal material (a little paler than the textured gauntlet); LOD1/LOD2 fists are coarser. Textures of the horse untouched; knight base-colour textures re-encoded (webp q90) with the left-fist tip recoloured.
