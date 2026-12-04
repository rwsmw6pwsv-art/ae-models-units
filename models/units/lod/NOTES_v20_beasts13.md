# v20: 13 armoured beasts, fresh Meshy set (10) + wolf/puma/polar bear with real jaws (3)

Replaces, at the SAME paths, the 117 beast LOD files `models/units/lod/<beast>_armoured_<tier>/ae_<beast>_armoured_<tier>_lod{0,1,2}.glb` (13 beasts x silver/bronze/gold x 3 LODs). Nothing else in the repo changes. Tags v1-v19 are untouched.

Files are byte-identical to what QA tested (round 7 for the 10 fresh beasts, v4-jaw round for wolf/puma/polar bear; sha256 start = end in both QA runs).

## What changed vs the old packs (v12 beast LODs, as served at v16-v19)
- **Triangles, the 10 fresh beasts** (lion, tiger, hippo, crocodile, gorilla, buffalo, rhino, stag, moose, mammoth): LOD0/1/2 = **12k / 4k / 2k** (was about 1.5k / 700 / 350). Raw-look Meshy models, all LODs whole.
- **Wolf, puma, polar bear** (approved v4 look, unchanged skin, textures, armour and normals): real jaws. LOD0 **+17% / +27% / +30%** tris (wolf 1,757, puma 1,908, bear 1,954); LOD1 up to **+36%** vs v4 (bear 700 → 952); LOD2 +7 to +25%.
- **New jaw joints**: wolf, puma and polar bear gain one joint `jawX` (46→47, 55→56, 44→45 joints). Upper and lower jaw are split with fangs/teeth and a mouth interior hidden at rest. Wolf 34° gape (open 0.45-0.70 s, shut by 0.79 s; contact 0.72 s), puma 32° at 0.70 s (contact 0.70 s), bear 28° at 0.36 s (contact 0.36 s). Hit flinch about 15° (wolf, puma); no bear hit jaw.
- **Base colour factor 1.0** on all 117 files (the old 0.8 darkening is gone); silver is within -9% to +8% of the first delivery.
- **Gorilla and croc sizes kept by Michael's choice**: gorilla is about 28% taller than the game's current one; croc +19% height, -12% length, +38% width.
- **Hippo attack**: the clip is now **0.867 s with its peak (31°) at 0.433 s**, root lifted to the idle floor (no sink); the game's contact is 0.42 s.
- **Extra clips kept** (harmless, they add size): moose 22 clips, mammoth 27, wolf 13, lion 12, hippo 11, others 6-9. Clip names are identical to the game's on every LOD. The old repo LOD files had 0 clips, the new ones embed them.
- Textures: 3 webp images per file (base colour, metal/rough, normal): 1024 px on LOD0 and 512 px on LOD1/LOD2 (the old files had a single 256 px texture). Silver/bronze/gold remain clearly distinct.


## Triangles per beast (silver; bronze and gold are identical)

| beast | LOD0 old → new | LOD1 old → new | LOD2 old → new | LOD0 bytes old → new | clips in file (old files had 0) | note |
|---|---|---|---|---|---|---|
| wolf | 1,494 → 1,757 | 699 → 845 | 350 → 376 | 75,284 → 1,328,704 | 13 | real jaw (jaw joint jawX), LOD0 +17% |
| puma | 1,499 → 1,908 | 696 → 922 | 350 → 424 | 53,516 → 1,084,060 | 7 | real jaw, LOD0 +27% |
| polar_bear | 1,499 → 1,954 | 669 → 952 | 347 → 436 | 56,676 → 1,110,144 | 7 | real jaw, LOD0 +30% |
| lion | 1,500 → 11,999 | 680 → 3,999 | 345 → 1,999 | 58,608 → 1,475,504 | 12 | fresh Meshy model, 12k/4k/2k |
| tiger | 1,499 → 11,999 | 660 → 3,999 | 419 → 1,999 | 104,532 → 1,245,648 | 9 | fresh Meshy model, 12k/4k/2k |
| hippo | 1,493 → 11,999 | 694 → 3,999 | 409 → 1,999 | 65,488 → 1,182,256 | 11 | fresh Meshy model, 12k/4k/2k |
| crocodile | 1,450 → 11,999 | 699 → 3,999 | 350 → 1,999 | 64,540 → 945,804 | 6 | fresh Meshy model, 12k/4k/2k |
| gorilla | 1,500 → 12,000 | 699 → 4,000 | 347 → 2,000 | 51,796 → 901,576 | 8 | fresh Meshy model, 12k/4k/2k |
| buffalo | 1,500 → 12,000 | 698 → 4,000 | 349 → 2,000 | 58,260 → 1,055,080 | 8 | fresh Meshy model, 12k/4k/2k |
| rhino | 1,500 → 12,000 | 680 → 4,000 | 349 → 2,000 | 67,988 → 1,048,672 | 6 | fresh Meshy model, 12k/4k/2k |
| stag | 1,499 → 11,999 | 700 → 3,999 | 347 → 1,999 | 45,304 → 991,788 | 6 | fresh Meshy model, 12k/4k/2k |
| moose | 1,500 → 12,000 | 693 → 4,000 | 349 → 2,000 | 51,252 → 1,794,172 | 22 | fresh Meshy model, 12k/4k/2k |
| mammoth | 1,499 → 11,999 | 698 → 3,999 | 350 → 1,999 | 52,568 → 2,087,608 | 27 | fresh Meshy model, 12k/4k/2k |

## Files (path, bytes, sha256)

| path | old bytes | new bytes | tris old → new | sha256 |
|---|---:|---:|---|---|
| `models/units/lod/wolf_armoured_silver/ae_wolf_armoured_silver_lod0.glb` | 75,284 | 1,328,704 | 1,494 → 1,757 | `c51a288c847ef5e8b23e13d095a5bec365cfefddb33521eae73bfbd214b7d223` |
| `models/units/lod/wolf_armoured_silver/ae_wolf_armoured_silver_lod1.glb` | 57,848 | 877,988 | 699 → 845 | `63bbf62048d3182a0419784540d0a34bd4c368c3b165a4d9fb86b411d298d8b0` |
| `models/units/lod/wolf_armoured_silver/ae_wolf_armoured_silver_lod2.glb` | 50,428 | 859,028 | 350 → 376 | `875512b4bde554feafc9326bea8e537ec5214ee13f1d02d37d8e40dec2d45990` |
| `models/units/lod/wolf_armoured_bronze/ae_wolf_armoured_bronze_lod0.glb` | 75,012 | 1,332,404 | 1,494 → 1,757 | `cebc793dfa70b617eeeae66573556bc6c73a3d495c7266a89c26382a43325425` |
| `models/units/lod/wolf_armoured_bronze/ae_wolf_armoured_bronze_lod1.glb` | 57,792 | 879,352 | 699 → 845 | `cce01c6cf06e6a33b7d70c17c39b870329b0f283dfa6c37dfde3a77acd59f43c` |
| `models/units/lod/wolf_armoured_bronze/ae_wolf_armoured_bronze_lod2.glb` | 50,404 | 860,392 | 350 → 376 | `9605edc1b5e8f3fa0e3549d9c5bb216a53a60613b57a9eb252d8787035b34b4a` |
| `models/units/lod/wolf_armoured_gold/ae_wolf_armoured_gold_lod0.glb` | 75,608 | 1,339,368 | 1,494 → 1,757 | `af7b7e73bd06a9e50d23ae26710f68d7ef5eaa9808f673999d30aca3df2a677f` |
| `models/units/lod/wolf_armoured_gold/ae_wolf_armoured_gold_lod1.glb` | 58,020 | 881,052 | 699 → 845 | `6dccf71354adac56414b28e100194a170700925769090fa77e165a32ef8f3b8c` |
| `models/units/lod/wolf_armoured_gold/ae_wolf_armoured_gold_lod2.glb` | 50,476 | 862,092 | 350 → 376 | `3399b6f59c871d43ede7d51f10128cba1109d1f8daded203e71e671989385d15` |
| `models/units/lod/puma_armoured_silver/ae_puma_armoured_silver_lod0.glb` | 53,516 | 1,084,060 | 1,499 → 1,908 | `2f31802bb7fb1dd970df56c9c68ef6fd18a57fccafeeea010f01765d20ecd923` |
| `models/units/lod/puma_armoured_silver/ae_puma_armoured_silver_lod1.glb` | 37,340 | 677,656 | 696 → 922 | `9b28966651bfae4590030693c687182bc05a0d6aa6cb1e9ec66dbe07536b8f03` |
| `models/units/lod/puma_armoured_silver/ae_puma_armoured_silver_lod2.glb` | 30,456 | 657,436 | 350 → 424 | `be8a058cb603838c5e3ebc22b195757878a0f5c4cd52192c49fcb64f1668b78d` |
| `models/units/lod/puma_armoured_bronze/ae_puma_armoured_bronze_lod0.glb` | 53,388 | 1,080,444 | 1,499 → 1,908 | `767ac20a34b2aa6f76cabfe60c65b9c3884f39663a2ee85b0d691c607f81f73c` |
| `models/units/lod/puma_armoured_bronze/ae_puma_armoured_bronze_lod1.glb` | 37,284 | 676,180 | 696 → 922 | `21207758cf972495ca488644f0f6f71503eb3ba5aff1318d49595c482e349c10` |
| `models/units/lod/puma_armoured_bronze/ae_puma_armoured_bronze_lod2.glb` | 30,432 | 655,964 | 350 → 424 | `809cf3b01eb4a0aa865d4f46819fac712621dad7ad17cfb95c1754daf70e8955` |
| `models/units/lod/puma_armoured_gold/ae_puma_armoured_gold_lod0.glb` | 53,816 | 1,092,004 | 1,499 → 1,908 | `ce7f142ffeeb8cbbe2cc59f08936d362fbe76a67dfdbb3dd544e60401acd7967` |
| `models/units/lod/puma_armoured_gold/ae_puma_armoured_gold_lod1.glb` | 37,432 | 680,240 | 696 → 922 | `79a354a42b19354ff848232aa186c1df4a543692f268406f071972d6d6477f41` |
| `models/units/lod/puma_armoured_gold/ae_puma_armoured_gold_lod2.glb` | 30,508 | 660,020 | 350 → 424 | `d42f426aa58bd0a275bb9ebb95e6094508c3951075f64f649b923a8a8db31d7a` |
| `models/units/lod/polar_bear_armoured_silver/ae_polar_bear_armoured_silver_lod0.glb` | 56,676 | 1,110,144 | 1,499 → 1,954 | `412f8c2bc9da6b8127120dfbe580b10ee099e864f73499d313b3e1597cbc2629` |
| `models/units/lod/polar_bear_armoured_silver/ae_polar_bear_armoured_silver_lod1.glb` | 37,232 | 645,820 | 669 → 952 | `ccb160b70e539c844dfd740507853ac45be6ee7520437c6d43584c9ad4139189` |
| `models/units/lod/polar_bear_armoured_silver/ae_polar_bear_armoured_silver_lod2.glb` | 28,912 | 627,084 | 347 → 436 | `77c51eeda256b9c06c2b27e502bd4574174241ad192d6248adbee8049241d585` |
| `models/units/lod/polar_bear_armoured_bronze/ae_polar_bear_armoured_bronze_lod0.glb` | 56,532 | 1,109,388 | 1,499 → 1,954 | `393740a3c388468b2ab520959dddeee94d87b8274a158814923e88a9359d67e4` |
| `models/units/lod/polar_bear_armoured_bronze/ae_polar_bear_armoured_bronze_lod1.glb` | 37,168 | 646,552 | 669 → 952 | `49718bb062b39b2be430f0dbffd69dd6a20c9f93a2474dd4715a2060364a7623` |
| `models/units/lod/polar_bear_armoured_bronze/ae_polar_bear_armoured_bronze_lod2.glb` | 28,864 | 627,820 | 347 → 436 | `a27ca99f72507662d9df3e40e9951ea2648f5e41220a04e4046de6c9d9d4194f` |
| `models/units/lod/polar_bear_armoured_gold/ae_polar_bear_armoured_gold_lod0.glb` | 57,072 | 1,115,664 | 1,499 → 1,954 | `fd29bfede358ea4e2f5e68f824432785b7fcd3ac9468c7a3377fb88e3f8bad28` |
| `models/units/lod/polar_bear_armoured_gold/ae_polar_bear_armoured_gold_lod1.glb` | 37,388 | 648,884 | 669 → 952 | `bc35c3f848253073ef100aa9fb72d644592a9c8c8a916cd3638402dd2e82b530` |
| `models/units/lod/polar_bear_armoured_gold/ae_polar_bear_armoured_gold_lod2.glb` | 28,948 | 630,148 | 347 → 436 | `448866cfd908dc4180c224c0c5bfe65dbcd798a8fc755ed8b9fb69b7f55216c8` |
| `models/units/lod/lion_armoured_silver/ae_lion_armoured_silver_lod0.glb` | 58,608 | 1,475,504 | 1,500 → 11,999 | `833ec807b6de7ca1acb7d505076f5ca1ae84b3ca545e33756fdd477db7bc241d` |
| `models/units/lod/lion_armoured_silver/ae_lion_armoured_silver_lod1.glb` | 36,536 | 912,492 | 680 → 3,999 | `3e7e70c3a158f12e970b6dcb87d498184b26ea89a61bff65441a3e7a8db4be01` |
| `models/units/lod/lion_armoured_silver/ae_lion_armoured_silver_lod2.glb` | 26,080 | 840,372 | 345 → 1,999 | `2113257be69287f2ef8a899fea5dca747b4d091afc963b1bb48e77c1d85a95fc` |
| `models/units/lod/lion_armoured_bronze/ae_lion_armoured_bronze_lod0.glb` | 58,456 | 1,485,700 | 1,500 → 11,999 | `214d3b9682c7a585b5c394704c32f47ed151dc730632901aae837d5972aad4a4` |
| `models/units/lod/lion_armoured_bronze/ae_lion_armoured_bronze_lod1.glb` | 36,416 | 915,584 | 680 → 3,999 | `8cb374d0724c2ba2f971e73c925afb5723039906a8c6d5ddf325109a17a1d258` |
| `models/units/lod/lion_armoured_bronze/ae_lion_armoured_bronze_lod2.glb` | 26,000 | 843,468 | 345 → 1,999 | `cde4b3c7a985d967d5b26f418faa8f307027797b8e71c637b83cf6951dea3c73` |
| `models/units/lod/lion_armoured_gold/ae_lion_armoured_gold_lod0.glb` | 58,972 | 1,482,376 | 1,500 → 11,999 | `e6453aa25cd33180416f7f8151d639d7ac800fd6cb70b81e2c9ce63317dcac2e` |
| `models/units/lod/lion_armoured_gold/ae_lion_armoured_gold_lod1.glb` | 36,656 | 915,428 | 680 → 3,999 | `56ff461866c08236b02ec9c95a9ae3523fe1bc5caa12c811ebbc533a757d7771` |
| `models/units/lod/lion_armoured_gold/ae_lion_armoured_gold_lod2.glb` | 26,112 | 843,308 | 345 → 1,999 | `56670bec02a445553d984f2ad968fb8aa2b67b0c94204a72028e2fbffb06e14e` |
| `models/units/lod/tiger_armoured_silver/ae_tiger_armoured_silver_lod0.glb` | 104,532 | 1,245,648 | 1,499 → 11,999 | `963cddf083af79c3e049760dca341dfe45462ebaad77f31382725fd49651603e` |
| `models/units/lod/tiger_armoured_silver/ae_tiger_armoured_silver_lod1.glb` | 52,424 | 725,028 | 660 → 3,999 | `b9a36c0cf6d2dac4f9a9196941e482f4804918e13d6f71535f29a20d34ce437b` |
| `models/units/lod/tiger_armoured_silver/ae_tiger_armoured_silver_lod2.glb` | 34,928 | 671,116 | 419 → 1,999 | `6abedd0437d41d32e907134fc67d118e390c257279af6e69f46290948a044ead` |
| `models/units/lod/tiger_armoured_bronze/ae_tiger_armoured_bronze_lod0.glb` | 104,364 | 1,265,076 | 1,499 → 11,999 | `604b8a702eb75b40d438ebe6d452e14d95cb5a4025fb88d2a639ece29b87bebc` |
| `models/units/lod/tiger_armoured_bronze/ae_tiger_armoured_bronze_lod1.glb` | 52,360 | 730,748 | 660 → 3,999 | `6ce3c0baf2e3dd45c966a72134466892d321897d9896731d0e2aeb3ab580a688` |
| `models/units/lod/tiger_armoured_bronze/ae_tiger_armoured_bronze_lod2.glb` | 34,856 | 676,836 | 419 → 1,999 | `083da9082a495375a2bcabf5a4ae610fdd9753b0117f426caa2ffe61852a311b` |
| `models/units/lod/tiger_armoured_gold/ae_tiger_armoured_gold_lod0.glb` | 104,992 | 1,265,856 | 1,499 → 11,999 | `964fa953fbeed004486934b3182a06099366ff7d9bc4051a2bb5e4f18fb6d193` |
| `models/units/lod/tiger_armoured_gold/ae_tiger_armoured_gold_lod1.glb` | 52,508 | 731,312 | 660 → 3,999 | `1eeadc0473231a6c043203f19d5d5d8922a44a0f89dced2a17c502b48a4092be` |
| `models/units/lod/tiger_armoured_gold/ae_tiger_armoured_gold_lod2.glb` | 34,956 | 677,396 | 419 → 1,999 | `bb370dd52401d48f2083d5115afdd9437b1104e55e448662bdb43eecab4768da` |
| `models/units/lod/hippo_armoured_silver/ae_hippo_armoured_silver_lod0.glb` | 65,488 | 1,182,256 | 1,493 → 11,999 | `ba06f0350c57cff0b52008161bb2eab9e06a4c4d1cba1eb5faa656605da7db4a` |
| `models/units/lod/hippo_armoured_silver/ae_hippo_armoured_silver_lod1.glb` | 42,524 | 735,536 | 694 → 3,999 | `0f9ba633233f738263be30d4dc08ffe74f798be0017574ed9b131aae8d20088a` |
| `models/units/lod/hippo_armoured_silver/ae_hippo_armoured_silver_lod2.glb` | 32,884 | 687,920 | 409 → 1,999 | `4832a0b10e6be8148a017b71be031c457475b4f9387d09471792bb3df3e7b0ef` |
| `models/units/lod/hippo_armoured_bronze/ae_hippo_armoured_bronze_lod0.glb` | 65,376 | 1,198,872 | 1,493 → 11,999 | `47fa1dc1e408de1de55962a1f66f2c09c88538293e8dda5764b94f49fce2f018` |
| `models/units/lod/hippo_armoured_bronze/ae_hippo_armoured_bronze_lod1.glb` | 42,444 | 740,100 | 694 → 3,999 | `b98dbc8193c191336a4da963d58c6f9cbfc96f52a50b299d19ab66f70fc47465` |
| `models/units/lod/hippo_armoured_bronze/ae_hippo_armoured_bronze_lod2.glb` | 32,836 | 692,488 | 409 → 1,999 | `7f338bd67cfc91be7e766556bbe679eda035b6ce31c4280dc9fdb5db8c9c1d1a` |
| `models/units/lod/hippo_armoured_gold/ae_hippo_armoured_gold_lod0.glb` | 66,008 | 1,204,104 | 1,493 → 11,999 | `99ff396d83ea70fd3695791873ec4b2254bb432ff5cb911d42b15c0f5a18d77f` |
| `models/units/lod/hippo_armoured_gold/ae_hippo_armoured_gold_lod1.glb` | 42,668 | 741,408 | 694 → 3,999 | `afb0fb77648731766f30b32057b0abff2f2485a32f535ead50cc6d5c769d2aef` |
| `models/units/lod/hippo_armoured_gold/ae_hippo_armoured_gold_lod2.glb` | 32,824 | 693,792 | 409 → 1,999 | `a918bc630cf6f9d5686c0d87feb6b1bfb8e217b660a75a41cb1b46177ee9d2dc` |
| `models/units/lod/crocodile_armoured_silver/ae_crocodile_armoured_silver_lod0.glb` | 64,540 | 945,804 | 1,450 → 11,999 | `3597335be403c1047a801ed07a0a8e3f4099aeffdf733653c2abf5612fcb8e8b` |
| `models/units/lod/crocodile_armoured_silver/ae_crocodile_armoured_silver_lod1.glb` | 41,040 | 446,332 | 699 → 3,999 | `458fcd12d2ea593163fd1cb87cf76a3ccedb87fadda149c506832f5ccb1efe4e` |
| `models/units/lod/crocodile_armoured_silver/ae_crocodile_armoured_silver_lod2.glb` | 29,772 | 399,024 | 350 → 1,999 | `51f48579a9893658dd4833888dae81383a6e86750a6246047c622be83cbe76db` |
| `models/units/lod/crocodile_armoured_bronze/ae_crocodile_armoured_bronze_lod0.glb` | 64,412 | 966,908 | 1,450 → 11,999 | `4c3ff632ad7fb832fc4bb491c2b166c84e77a664613e5fedc35639e36562d67d` |
| `models/units/lod/crocodile_armoured_bronze/ae_crocodile_armoured_bronze_lod1.glb` | 40,960 | 453,136 | 699 → 3,999 | `163e638412e490275ca146361f4b56b9113eebc665924bafec756aaba7a4f2d3` |
| `models/units/lod/crocodile_armoured_bronze/ae_crocodile_armoured_bronze_lod2.glb` | 29,740 | 405,832 | 350 → 1,999 | `e5bd6dfce90cd514e020974b5d93f91db5ca727dbf21365b8bbe88dba5d02624` |
| `models/units/lod/crocodile_armoured_gold/ae_crocodile_armoured_gold_lod0.glb` | 65,072 | 966,716 | 1,450 → 11,999 | `c8810de1b516f9a134d84fcd25addca7e8de7c6ac4c3ae89b8c4354c009dd85a` |
| `models/units/lod/crocodile_armoured_gold/ae_crocodile_armoured_gold_lod1.glb` | 41,148 | 452,820 | 699 → 3,999 | `e95d63993cda721a90aaddc1ae88fbf1d2b2de4efe5d6fd5c561199467fd0a6d` |
| `models/units/lod/crocodile_armoured_gold/ae_crocodile_armoured_gold_lod2.glb` | 29,824 | 405,512 | 350 → 1,999 | `714970c212b3c5ea46809af397c6c1ad632078c109da39567bf500c3ee35c145` |
| `models/units/lod/gorilla_armoured_silver/ae_gorilla_armoured_silver_lod0.glb` | 51,796 | 901,576 | 1,500 → 12,000 | `d1bfdbda9776d83e799c6a66f537ff9d53b6e834a4bd53783ecf44b19d7fbcfa` |
| `models/units/lod/gorilla_armoured_silver/ae_gorilla_armoured_silver_lod1.glb` | 36,884 | 409,884 | 699 → 4,000 | `1b2371f92ef0584491132bdb1b61124c07089bbfb5fd3b2e721fede320bf62cf` |
| `models/units/lod/gorilla_armoured_silver/ae_gorilla_armoured_silver_lod2.glb` | 30,104 | 356,092 | 347 → 2,000 | `88e8ae9b39b2ea807261ba6a7212c4ad67620711c3ca567ad199fefba8caf284` |
| `models/units/lod/gorilla_armoured_bronze/ae_gorilla_armoured_bronze_lod0.glb` | 51,764 | 917,312 | 1,500 → 12,000 | `8078a3132bd4fee0346fb1ce3adea1f984726d511661c5f00210571ba28ade51` |
| `models/units/lod/gorilla_armoured_bronze/ae_gorilla_armoured_bronze_lod1.glb` | 36,856 | 417,456 | 699 → 4,000 | `53842098ff5c66eeedbfd1b0906dd63ac91d42d19102769be259f57c35a51025` |
| `models/units/lod/gorilla_armoured_bronze/ae_gorilla_armoured_bronze_lod2.glb` | 30,096 | 363,664 | 347 → 2,000 | `5948683921f42d839e6ee80b2ffe28cb34bca8ffdd0e7ebc78c320e795348b81` |
| `models/units/lod/gorilla_armoured_gold/ae_gorilla_armoured_gold_lod0.glb` | 52,364 | 918,344 | 1,500 → 12,000 | `9fe27a4af77af0831abd819cfe84a9f490ba4b34e023e94e6c5aa87eb420c83b` |
| `models/units/lod/gorilla_armoured_gold/ae_gorilla_armoured_gold_lod1.glb` | 37,068 | 417,244 | 699 → 4,000 | `862c2e7b050035ab8ffee925f7565033b5b49be979544b64efa0b7b6060d7f8a` |
| `models/units/lod/gorilla_armoured_gold/ae_gorilla_armoured_gold_lod2.glb` | 30,156 | 363,452 | 347 → 2,000 | `faa94a79f1ff561a87f6ffa25ceebeeddeeb54c4f7c81392de6e155656592cac` |
| `models/units/lod/buffalo_armoured_silver/ae_buffalo_armoured_silver_lod0.glb` | 58,260 | 1,055,080 | 1,500 → 12,000 | `09072ae749f7a90fa91d69646650997914f0a6769de0210340e906ea49c5625b` |
| `models/units/lod/buffalo_armoured_silver/ae_buffalo_armoured_silver_lod1.glb` | 36,300 | 643,692 | 698 → 4,000 | `73be7a95a54045072d88d17434944d8a6343038da49f081e9769ba745a7e8b4e` |
| `models/units/lod/buffalo_armoured_silver/ae_buffalo_armoured_silver_lod2.glb` | 26,328 | 600,728 | 349 → 2,000 | `e68cef3fcdb64cad9d1e38dde394d4852dba27f20c1d950ca56513918d619850` |
| `models/units/lod/buffalo_armoured_bronze/ae_buffalo_armoured_bronze_lod0.glb` | 58,068 | 1,074,060 | 1,500 → 12,000 | `dc0c2ce8af3d7fef39af469acd52ad7e1c84b5f66c9749097b84c21247adda70` |
| `models/units/lod/buffalo_armoured_bronze/ae_buffalo_armoured_bronze_lod1.glb` | 36,244 | 652,316 | 698 → 4,000 | `98592523fd4faf69d83585883370c96d8cb994a379bec2f1a9c7c86902a9311d` |
| `models/units/lod/buffalo_armoured_bronze/ae_buffalo_armoured_bronze_lod2.glb` | 26,304 | 609,348 | 349 → 2,000 | `4407ea5e481dd4dff1963726072ea140112ea7288e5ebeec155ed266dd7f8cea` |
| `models/units/lod/buffalo_armoured_gold/ae_buffalo_armoured_gold_lod0.glb` | 58,724 | 1,073,656 | 1,500 → 12,000 | `1c8c4065c0e5ecdc77f3a2e75743df1e0c10808cc0f65cfc3f19f84823dfde31` |
| `models/units/lod/buffalo_armoured_gold/ae_buffalo_armoured_gold_lod1.glb` | 36,460 | 651,476 | 698 → 4,000 | `8323730b4a6b9eac7c53e140d0bb29523bfc43023de2a800517613e2414dc078` |
| `models/units/lod/buffalo_armoured_gold/ae_buffalo_armoured_gold_lod2.glb` | 26,380 | 608,512 | 349 → 2,000 | `8a43214c7cecb279737fe009f53b091f37f15594a1f713ff972770082bac4f19` |
| `models/units/lod/rhino_armoured_silver/ae_rhino_armoured_silver_lod0.glb` | 67,988 | 1,048,672 | 1,500 → 12,000 | `803b880f1b9c1a64fc2f46f2e3e45fa2c303d8d9c84738a3764e72691e3e5467` |
| `models/units/lod/rhino_armoured_silver/ae_rhino_armoured_silver_lod1.glb` | 46,072 | 608,952 | 680 → 4,000 | `e4e5cef05bebeed586da0163ef768749f6b57d380bc4dbfb2546031bcba19b62` |
| `models/units/lod/rhino_armoured_silver/ae_rhino_armoured_silver_lod2.glb` | 35,788 | 559,740 | 349 → 2,000 | `8fe772bcd0d0867ecdea9684dee587f23d04c25e0e834d1a0e6e7eb59b06a206` |
| `models/units/lod/rhino_armoured_bronze/ae_rhino_armoured_bronze_lod0.glb` | 67,980 | 1,069,792 | 1,500 → 12,000 | `2fe672b164f99e3129a0ea53bc911c44c0d862d24decc92338b90a94cc34b5d4` |
| `models/units/lod/rhino_armoured_bronze/ae_rhino_armoured_bronze_lod1.glb` | 46,008 | 617,628 | 680 → 4,000 | `127d7666535d1f4b592679730363d8bd8d1c9757f9fdd6cac37eb10f529b3b5d` |
| `models/units/lod/rhino_armoured_bronze/ae_rhino_armoured_bronze_lod2.glb` | 35,724 | 568,420 | 349 → 2,000 | `8e597085628563f78232f6ca03d18efd5dee403fe156bd66cf6a328aafd3ee38` |
| `models/units/lod/rhino_armoured_gold/ae_rhino_armoured_gold_lod0.glb` | 68,488 | 1,068,168 | 1,500 → 12,000 | `dbdb1dae78550603f560cb49ec9c493d9b1c9302e359810e3de8070553a57390` |
| `models/units/lod/rhino_armoured_gold/ae_rhino_armoured_gold_lod1.glb` | 46,176 | 616,624 | 680 → 4,000 | `55a9fd9dc5e303fd97a733f30f1383e9980da43666d6d09f7f3bdd6897e0f8ec` |
| `models/units/lod/rhino_armoured_gold/ae_rhino_armoured_gold_lod2.glb` | 35,808 | 567,412 | 349 → 2,000 | `7e56015ef20d57b220985e7f0a2f20956c39df86eb517eb7bdc1bcebacec86e2` |
| `models/units/lod/stag_armoured_silver/ae_stag_armoured_silver_lod0.glb` | 45,304 | 991,788 | 1,499 → 11,999 | `7c1057e99dc5991c25a92d189adcf25bbb90c6c86fe12867af57ab6e12035589` |
| `models/units/lod/stag_armoured_silver/ae_stag_armoured_silver_lod1.glb` | 28,856 | 505,156 | 700 → 3,999 | `0ec556b6d6bb8a982c9cafc49d9b4a82c2c221e9f7b54827999e32025dbb2eba` |
| `models/units/lod/stag_armoured_silver/ae_stag_armoured_silver_lod2.glb` | 20,404 | 460,452 | 347 → 1,999 | `6f03f1613a9e720d710033eb5afcc6ba23ee6186d3ac63a48e1c7ef5cb448476` |
| `models/units/lod/stag_armoured_bronze/ae_stag_armoured_bronze_lod0.glb` | 45,336 | 1,015,296 | 1,499 → 11,999 | `2eb9af6eb9ea7f0fddd8d37a91bba614f250d40ee0e24f5544e467842a42086c` |
| `models/units/lod/stag_armoured_bronze/ae_stag_armoured_bronze_lod1.glb` | 28,856 | 511,320 | 700 → 3,999 | `5fbc643c22adf84f19b0938a040cf291e4ca54aa6c6f4a3c4530dcfd2f910704` |
| `models/units/lod/stag_armoured_bronze/ae_stag_armoured_bronze_lod2.glb` | 20,380 | 466,620 | 347 → 1,999 | `5e14909fa07d5b41c96f1943229423af1e7b1b891ba8e24d14706490c00c8033` |
| `models/units/lod/stag_armoured_gold/ae_stag_armoured_gold_lod0.glb` | 45,624 | 1,017,228 | 1,499 → 11,999 | `b1d903647cb4bdf51406e5a308ae742ba452577382b34c5804fae5e9bcacb65d` |
| `models/units/lod/stag_armoured_gold/ae_stag_armoured_gold_lod1.glb` | 28,928 | 510,948 | 700 → 3,999 | `afec382684983fa5a8f3e02f385ed41833f185b408ef7e740be0e07a199ca0d5` |
| `models/units/lod/stag_armoured_gold/ae_stag_armoured_gold_lod2.glb` | 20,452 | 466,244 | 347 → 1,999 | `87c084740656831f813806731bfdbec3a9aba4ce3cc4f89a0b999229fba903ff` |
| `models/units/lod/moose_armoured_silver/ae_moose_armoured_silver_lod0.glb` | 51,252 | 1,794,172 | 1,500 → 12,000 | `1934dfbe70e69a1b367518afc0213de9fa7df6efebcba9c3e9a66d4420413e51` |
| `models/units/lod/moose_armoured_silver/ae_moose_armoured_silver_lod1.glb` | 33,348 | 1,295,000 | 693 → 4,000 | `34a5fe8fd62e44f12fef3c840341df752546e5e89eed0558cd7b0f42d4020096` |
| `models/units/lod/moose_armoured_silver/ae_moose_armoured_silver_lod2.glb` | 25,088 | 1,247,088 | 349 → 2,000 | `efb192a6dec136fc7a6849ec0f97aaccb0b13506f11d4175dba0643254a3f9f9` |
| `models/units/lod/moose_armoured_bronze/ae_moose_armoured_bronze_lod0.glb` | 51,116 | 1,819,292 | 1,500 → 12,000 | `27d1d0feae0616c662418b6538880306c027f14912dbe2d2dc40cf2bb7f54b6b` |
| `models/units/lod/moose_armoured_bronze/ae_moose_armoured_bronze_lod1.glb` | 33,340 | 1,305,020 | 693 → 4,000 | `ac88233a5954695abac810b5e0a3a7f130ea53c8d4086709acde397b6c3fd416` |
| `models/units/lod/moose_armoured_bronze/ae_moose_armoured_bronze_lod2.glb` | 25,048 | 1,257,108 | 349 → 2,000 | `2d7bad2b933035a299fb9515bec1561737002ff208378037a0effbf992f1d566` |
| `models/units/lod/moose_armoured_gold/ae_moose_armoured_gold_lod0.glb` | 51,672 | 1,828,104 | 1,500 → 12,000 | `bb28992782f0a8e9a03ee667452185bca6a7bc25e2540a56c9c5c41fcee69776` |
| `models/units/lod/moose_armoured_gold/ae_moose_armoured_gold_lod1.glb` | 33,492 | 1,303,752 | 693 → 4,000 | `f66394994524f1a35c01ed8fe0846584965a560709ea087522ee31b64947bb85` |
| `models/units/lod/moose_armoured_gold/ae_moose_armoured_gold_lod2.glb` | 25,092 | 1,255,840 | 349 → 2,000 | `3bbc7a3d5953df32fbfb674789fc541ebcffdb00070733e4a61400bb6621507a` |
| `models/units/lod/mammoth_armoured_silver/ae_mammoth_armoured_silver_lod0.glb` | 52,568 | 2,087,608 | 1,499 → 11,999 | `4c03c44d844183ecbcbd4b84af153039cd1331062f1e3c7642bb29a19027fc6d` |
| `models/units/lod/mammoth_armoured_silver/ae_mammoth_armoured_silver_lod1.glb` | 36,140 | 1,531,896 | 698 → 3,999 | `8002bc4d4829b3503d401790bc356ede07430e111658927df8f49490b8360392` |
| `models/units/lod/mammoth_armoured_silver/ae_mammoth_armoured_silver_lod2.glb` | 28,268 | 1,457,768 | 350 → 1,999 | `fb071f4f69167dda6d7120cfac2d4c10e79f230f43171cbc51e2d30866cf4f07` |
| `models/units/lod/mammoth_armoured_bronze/ae_mammoth_armoured_bronze_lod0.glb` | 52,536 | 2,093,536 | 1,499 → 11,999 | `dd7c7c5218743c3af7b0f7448a5fbe703abc7e02db86b3b5dde9b583c6dbf50f` |
| `models/units/lod/mammoth_armoured_bronze/ae_mammoth_armoured_bronze_lod1.glb` | 36,076 | 1,533,260 | 698 → 3,999 | `33bc8d2681326145326a252afb7d4b1833005193dc09e94b6de74986b5cdb437` |
| `models/units/lod/mammoth_armoured_bronze/ae_mammoth_armoured_bronze_lod2.glb` | 28,236 | 1,459,136 | 350 → 1,999 | `f4f8334a8bd9d3adc11d2f1e0952b1e24e0e89a5688ca33619f5bc08411e8aae` |
| `models/units/lod/mammoth_armoured_gold/ae_mammoth_armoured_gold_lod0.glb` | 52,952 | 2,101,096 | 1,499 → 11,999 | `4dabded0dda3c1626449d3bae3cd551b1e6221db673fa51fd55f9c43abde157f` |
| `models/units/lod/mammoth_armoured_gold/ae_mammoth_armoured_gold_lod1.glb` | 36,196 | 1,534,392 | 698 → 3,999 | `bc0394c94ca1e13a1bd683a0eee1149c798d63c1a992258d9b6a46e5a37aadc6` |
| `models/units/lod/mammoth_armoured_gold/ae_mammoth_armoured_gold_lod2.glb` | 28,300 | 1,460,264 | 350 → 1,999 | `5d4876ec79837b543f4a74ada1bdf176bf8c57cc68c28fb1fe8ab17ba2ddafe7` |
