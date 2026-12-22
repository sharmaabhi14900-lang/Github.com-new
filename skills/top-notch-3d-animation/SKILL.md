# Top-Notch 3D Animation (free stack, installed 2026-12-22)

Abhi ka feedback: animation style/characters bekar nahi chalenge. Matlab: thoda
realistic feel, natural body movements, continuous motion, cinematic camera
angles (close-up, wide, dolly, orbit, low angle). Flat drawing / sticker /
photo-motion reject.

## Installed free stack (sab ~/workspace/tools/3d-assets/)

- **KayKit Adventurers 1.0** (`kaykit-adventurers/`, CC0, Kay Lousberg):
  5 rigged characters (Knight, Barbarian, Mage, Rogue, Rogue_Hooded), har ek
  GLB mein **76 baked animation clips** (Idle, Walking_A/B/C, Running_A/B,
  Jump_*, Cheer, Wave-type emotes, Sit_*, Spellcast_*, Hit_*, Death_*),
  41-bone rig, embedded texture, weapons/shields hand-slot par.
  Path: `kaykit-adventurers/addons/kaykit_character_pack_adventures/Characters/gltf/*.glb`
  License file pack ke saath hai — CC0, commercial use, attribution zaroori nahi.
- **Quaternius Universal Animation Library Standard** (`quaternius-ual1/`, CC0):
  46 humanoid clips ek GLB mein (`Animation Library[Standard]/Godot/AnimationLibrary_Godot_Standard.glb`),
  Rigify-style skeleton. Retargeting source / Three.js ke liye.
- **MPFB2** (`mpfb2/`, code GPLv3, assets CC0): MakeHuman character generator
  Blender ke andar — parametric body/face, skin, hair, clothes, rig. Realistic
  human chahiye to ye raasta hai; stylized ke liye KayKit tez hai.
  Note: 2026-12-22 ko official zip se install + enable + character bana
  kar verify ho gaya — neeche "Realistic human — MPFB verified" dekho.
- **Rigify**: Blender 4.5 mein built-in (human/quadruped/cat/wolf/horse/bird/
  shark meta-rigs). Koi download nahi, addon enable karo.
- **Mixamo** (Adobe, free Adobe ID, royalty-free commercial, raw files
  redistribute nahi): auto-rig + 2000+ mocap clips. Browser-only hai, isliye
  Abhi ke account se manual download hoga — automation mein mat ghusao,
  sirf khaas character ke liye option rakho.
- Blender: `~/workspace/tools/blender/current/blender` (4.5.18 LTS).
  Eevee headless ke liye EGL deps `3d-assets/deps/` mein rakhi hain;
  `LD_LIBRARY_PATH=~/workspace/tools/3d-assets/deps/usr/lib/x86_64-linux-gnu`
  ke saath chalao, warna Cycles CPU fallback (slow).

Trademark rule: Roblox/Minecraft/PS2/Sims naam, logo, assets kabhi nahi.
KayKit/Quaternius generic stylized hain — unhe apne characters ki tarah
recolor/retexture karke pehchan banao, pack ka naam video mein nahi.

## Character rules

- Har main character ki fixed pehchan: kapde ke rang, accessory, baal/helmet,
  prop — har episode mein wahi. KayKit texture atlas recolor karke variant banao.
- Expressions: KayKit chehre simple hain, isliye emotion body language +
  camera close-up + light se dikhao; realistic face chahiye to MPFB character.
- Character kabhi T-pose/idle-freeze mein nahi dikhega: har shot mein motion
  (walk cycle, gesture, saans wala idle sway, sar ghumana).
- Ground contact + shadow har frame; pair zameen par slide nahi (walk speed
  aur character ki aage badhne ki speed match karo, ya in-place clip + camera move).

## Animation rules

- Ready clips pehle (KayKit 76 / UAL 46), phir keyframe polish: ease in/out,
  anticipation (jump se pehle crouch), follow-through (cape/baal/bells rukne
  ke baad bhi hilein), overshoot chhota sa.
- Ek action ek beat: pehle action pura, phir reaction. Ek saath sab mat hilao.
- Lip-sync ki jagah sar/hat gesture narration ke zor wale shabdon par.
- Sound exact contact frame par (pair, darwaza, thokar), jump se pehle
  ek beat silence. Soft SFX, voice ke neeche duck.

## Camera + light rules (cinematic)

- Har video mein kam se kam 3 angle type: wide establishing, medium dolly/orbit,
  low-angle ya close-up emotional beat par. Camera ek motivated move per shot,
  action ke just baad arrive kare.
- Ek warm glow per shot subject par, baaki shadow; glow agle location par
  pehle move kare. Rim light peeche se taaki character background se alag dikhe.
- Depth: foreground element (pillar, darwaza frame), midground character,
  background set — teeno layers, fog/halki haze se alag karo.
- Lens: close-up 50-85mm feel, wide 24-35mm. Vertical 9:16 mein subject
  upar ke 2/3 mein, caption ke liye neeche jagah.

## CPU reality / daily volume plan (honest)

Machine CPU-only hai (~1.5 core share, GPU nahi). Measured test 2026-12-22:
Cycles 540x960, 24 samples = ~42 sec/frame (daily runs ke load ke saath).
Eevee software-GL bhi slow hai. Isliye:

- **Roz ki volume (20 Story Time + 10 Mystery reels)**: fast style hi chalega —
  detailed 2D/HyperFrames/Three.js blocky. Blender har reel par lagaya to
  target miss hoga. Ye sach report mein bolo, chhupao mat.
- **Realistic-feel 3D**: roz 1 prime-time special (Story Time 3D special /
  Mystery Vault khaas scene), 35-50 sec, render pehle se buffer mein raat ko
  chalao. 540x960 render + 1080x1920 upscale, samples kam + denoise.
- **Documentary khaas scene**: 5-10 sec ka 3D establishing/hero shot Blender se,
  baaki documentary fast style.
- Render shuru karne se pehle 3-frame timing test pakka; estimate Abhi ko
  pehle batao, ghanton wala render bina bole mat chalao.
- Frames step-render (har dusra frame) sirf emergency mein, motion stepped
  lagega — quality gate par reject ho sakta hai.

## Quality gate (3D ke liye)

- Contact sheet par check: character pehchan saaf, koi pillar/prop camera
  block nahi kar raha, light chehra nahi jala rahi, pair zameen par hain,
  motion blur/stepped motion nahi, text tofu nahi.
- Test frame Abhi ko dikhane se pehle khud dekho. Flat/bekar lage to dobara
  banao, "top-notch" shabd tabhi bolo jab frame asal mein acha ho.
- Report mein saaf likho: kaunsa asset/tool asal mein use hua, render
  resolution native kitna tha, kitna time laga.

## Anime characters (added 2026-12-22, Abhi: "anime type characters, thoda real")

Installed + verified, sab free:
- **VRoid sample VRM models** (`3d-assets/anime/*.vrm`, pixiv samples, CC0
  per pixiv FAQ; base models ke file metadata mein bhi CC0 + commercial
  Allow — details `anime/LICENSES.md`): Sendagaya Shino (female anime),
  Sakurada Fumiriya (male anime), Base Female, Base Male. Har ek 54
  humanoid bones, spring bones (baal/kapde physics), face shape keys:
  vowels A/I/U/E/O (lip-sync), Blink, Joy/Angry/Sorrow/Fun/Surprised.
  **Rule:** sample naam (Shino/Fumiriya) video mein kabhi nahi — apni cast
  ke naam do, base model par recolor/outfit badal kar fixed pehchan banao.
  Trademark anime characters bilkul nahi.
- **VRM Add-on for Blender 4.10.6** (saturday06, MIT/GPL, PyPI
  `bpy-vrm-format` wheel se extension install; Blender Extensions site se
  download is machine par 403 deta hai): `bl_ext.user_default.vrm` enable
  karo, `bpy.ops.import_scene.vrm(filepath=...)`. MToon toon shader +
  outline materials import ke saath aate hain. VRMA animation import bhi hai.
- **@pixiv/three-vrm 3.7.0** (MIT, `3d-assets/three-vrm/package/`): Three.js
  mein VRM anime character + expressions/spring bones — Story Time 3D
  special ko blocky se anime par le jaane ka raasta, render browser/GPU-less
  headless mein bhi tez.
- **Rhubarb Lip Sync NG 1.8.1** (Blender extension + rhubarb CLI 1.13.0
  verified): voice WAV se mouth cues. Hindi ke liye `-r phonetic`
  (PocketSphinx sirf English hai). Cues ko VRM vowel shape keys par lagane
  ka ready script: `3d-assets/test2/lipsync_vrm.py`.
- Pose calibration (VRoid rig, verified): baanh neeche = UpperArm
  rotation_euler X ≈ -1.15, wave upar = X ≈ +2.05 (dono side same sign).
  Z rotation baanh ko aage/peeche ghumata hai, upar nahi.

### Kab anime, kab realistic, kab blocky
- **Mystery Vault**: anime VRM character prime/hero scenes mein (Naruto-type
  detailed anime look Abhi ko pasand hai) — documentary hero shot, funnel
  reel ka khaas scene. Roz ki 10 reels fast style par hi, warna target miss.
- **Story Time 3D special**: anime VRM (Three.js three-vrm ya Blender) —
  emotion + lip-sync + expressions yahi sabse strong hai.
- **Realistic human (MPFB)**: jab sach-much ka insaan chahiye — documentary
  mein historical person ka realistic shot, Story Time emotional special
  ka khaas episode. Roz ka volume ispar nahi.
- **KayKit/blocky**: tez volume, crowd, game-feel scenes.

## Realistic human — MPFB verified (2026-12-22)

- **MPFB 2.0.18** official zip (`extensions/mpfb2-latest.zip`, code GPL,
  assets CC0) extension install + enable verified:
  `bl_ext.user_default.mpfb`. Purana git clone (`3d-assets/mpfb2/`) use
  mat karo — official zip wala installed version hi sach hai.
- **MakeHuman system assets CC0** (268 MB zip, `realistic/`) extension ke
  user data mein unpacked: skins (young/middleage/old x african/asian/
  caucasian), hair 10, clothes 20, shoes, eyes, eyebrows, teeth.
  Path: `~/.config/blender/4.5/extensions/.user/user_default/mpfb/data/`
- Script se character (verified, `test2/realistic_test.py`):
  `HumanService.create_human(macro_detail_dict={gender,age,muscle,weight,
  height,proportions,race:{asian,caucasian,african}})`,
  `set_character_skin(mhmat, body, skin_type='ENHANCED_SSS')` (SSS skin),
  `add_builtin_rig(body,'mixamo')` (animation retarget ke liye),
  `add_mhclo_asset(...)` eyes/eyebrows/hair/clothes/shoes.
- Test frame: young Asian male, casual suit + jeans + shoes, realistic
  skin/hair — `test2/realistic_test_frame.png`. A-pose rest hai; motion ke
  liye Mixamo-rig par UAL/KayKit clips retarget karo ya keyframe pose do.
  Character kabhi A/T-pose mein final video mein nahi dikhega.

## Measured render times (2026-12-22, CPU-only, daily load ke saath)

- Anime VRM, Cycles 12 samples + denoise, 270x480: **~9-10 sec/frame**.
  360x640: ~14.5 sec/frame. 48-frame (2s @24fps) clip ≈ 8 min.
  540x960 render + upscale plan: ~35-40 sec/frame anumaan — prime special
  raat ko buffer mein render karo, din mein nahi.
- Eevee software-GL (xvfb + deps): 62.7 sec/frame @360x640 — Cycles se
  slow hai is machine par, Eevee mat use karo jab tak GPU na ho.
  Eevee chalana hi pade to: `xvfb-run` + `LD_LIBRARY_PATH=3d-assets/deps/...`
  bina iske EGL crash hota hai.
- Realistic MPFB, Cycles 24 samples, 360x640: ek frame ~1-2 min (SSS skin
  mehenga hai). Samples 12 + denoise par lao, close-up sirf khaas beat par.
- Matlab: 35-50 sec ka 3D special (840-1200 frames) Blender Cycles par
  ghanton lega. Realistic/anime Blender = hero shots (5-15 sec) + prime
  special ke khaas scenes; poora episode Three.js (three-vrm) ya fast
  style par, Blender shots beech mein cut-in.

## Abhi quality rule (2026-12-22)
High quality mein ho: hero/anime/realistic scenes mein render resolution aur samples quality-first rakho, soft/grainy output Abhi ko mat bhejo. Agar CPU time zyada lage to pehle estimate batao, quality chupke se down mat karo. Frame QC mein sharpness check pakka.
