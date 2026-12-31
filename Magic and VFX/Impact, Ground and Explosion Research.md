# Impact, ground, explosion and wind VFX: final recipes (Magic And Weapons, 2026-12-24)

Research only. Nothing built, coded, or changed in Roblox Studio. Old rounds removed.

**Tags:** [WATCHED] seen on screen, with captions or a Properties panel, or from frame steps. [TRANSCRIPT] from the tutorial's own transcript. [OUR CODE] read in our own files. [GUESS] my own, untested.

## 0. What was checked
- **Tutorials:**
  - Simple impact VFX (Stomp ground), TerKungTH, 1FpYjHQxQsU, 24 min: full pass, values read from screen. Shockwave and wind read too.
  - Stylized Explosion VFX Tutorial, Twist VFX, J8uIGox3xfU, 16:34: full transcript read. (The 1:35 length earlier was the sponsor ad.)
  - Roblox VFX Ground Cracks Tutorial, Jam Pro, umopkB9uAuA, 6:40: no transcript; partial, from subtitles and frames.
- **Clips:** scythe_combo_final.mp4 (hit 4 reference); OQ-iiNqwQ2Q (slash hit, green); zygPSpCW4Cc (grey wind, Roblox Studio).
- **Showcases, not tutorials, not used for values:** Thunder Dragon, Megumin Explosion, the Nai Animator playlist (79 short clips).
- **Our code:** Crater.luau, LightCraterFX.luau, obsidian-vault/Magic/Craters.md.
- **Not reached:** TikTok (search page stayed empty, no sign-in prompt). Nothing from it is used.

## 1. Ground slam (hit 4), final recipe
Look: the tutorial's crack burst and flash. Depth: our crater code (rim and stepped floor).

| # | Layer | Time from contact | Source | Build (pre-placed in Studio) |
|---|---|---|---|---|
| 1 | White-pink flash core | 0 to 0.08 s | Simple impact, Flash, 11:40 [WATCHED] | Flare texture rbxassetid://77373651398413, FacingCamera, LightEmission 1, Brightness 10, Lifetime 0.05 to 0.15, Speed 0, ZOffset 5 to 10, emit 3 to 5 |
| 2 | Crack burst, crimson | 0 to 0.3 s | Simple impact, Ground/Shatter, 9:43 [WATCHED] | 4x4 flipbook crack texture rbxassetid://96969593942181, VelocityPerpendicular, LightEmission 1, Brightness 10, Lifetime 5 to 10 (tutorial says at least 1 s), Rate 20, Rotation -360 to 360, Speed 5, Shape Box Outward Volume, Transparency NumberSequence 0, 0, 1 |
| 3 | Shockwave ring | 0 to 0.4 s | Simple impact shockwave, 0:21 [WATCHED] | Circle shock texture rbxassetid://12402897209, VelocityPerpendicular, LightEmission 1, Brightness 10, Size 0 to 14 for a 16x0.1x16 part, kept close to part size |
| 4 | Rim: tilted slabs | pop 0.14 to 0.22 s, settle, sink at 4.6 to 5.6 s | Our code, Crater.luau slab(), LightCraterFX.luau slabPose() [OUR CODE] | Inner tier 22 degrees, outer 30 degrees. Pre-placed slab Parts, moved, never created in code |
| 5 | Floor: stepped dark discs | 0 s, 3 s fade | Our code, Crater.luau DISCS [OUR CODE] | Three darker discs toward the centre; the ground disc uses ZOffset -0.001 [WATCHED] |
| 6 | Cracks | start 0.03 s, fade 2.5 s | Our code crack() [OUR CODE], tutorial crack look [WATCHED] | 4 to 6 tapered cracks, thick at the root, not spiky. Pre-placed decals or thin Parts |
| 7 | Rubble | 0 to 0.8 s | Our code rock() [OUR CODE] | 6 to 10 pooled stone Parts in rock colours. Not gold (gold coins are rami's avatar) |
| 8 | Dust and smoke | 0.05 to 1.0 s | Grey wind recipe, section 4 | Soft dark puffs, circle smoke Grid4x4 OneShot |
| 9 | Hit-stop, shake | 0.05 s, 0.15 s | Our earlier notes, Unreal numbers [GUESS for Roblox] | Heavy hits only |

**Depth answer:** a flat disc alone looks flat. The depth comes from the raised tilted rim (layer 4) and the stepped dark floor (layer 5). Both are in our crater code. [OUR CODE]

**Rule 9 conflict:** the crater code creates Parts with `Instance.new` at run time. Hit 4 must place these pieces in Explorer first, and code only shows or moves them.

**Limits from our code:** MAX_CRATERS 4 (2 on phones), MAX_FULL 3 (1 on phones), GAP 0.25 s (0.5 s on phones). The full crater is about 75 studs across at the code's scale. Scale down for hit 4.

**Ground cracks tutorial (Jam Pro) [WATCHED, partial]:** a flat square Part with a crack texture on the floor, then a ParticleEmitter on it, emitted with the Emit button. Lifetime tuned by eye. Exact values not captured.

## 2. Explosion, final recipe
Sources: Stylized Explosion VFX Tutorial, Twist VFX, J8uIGox3xfU [TRANSCRIPT], plus the Simple impact values where noted.
1. **Flash core (0:20):** "a flash and then debris shooting out". Emitter lifetime about 0.03 to 0.05 s. Use a texture that is full on the inside, so the flash covers the effect. ZOffset "crank it up a bit". A second star emitter under it, with slightly higher lifetime, for a one-two effect.
2. **Fire ring (1:20):** emit in a ring: 180 degrees, VelocityParallel. Do not use FaceCamera ("looks super flat"). Speed high, drag up so it flings out and slows fast. Randomise speed so they do not land in one spot.
3. **Fireball and smoke (2:40):** a centre fireball emitter, speed low, FaceCamera on. Smoke: copy it, make it black, layer it under everything, raise transparency so it is not pitch black.
4. **Size curve (3:32):** size grows fast at the start and slows, not linear (about 7.5 at the start, per the narrator). Smoke lasts a bit longer than the flames.
5. **Texture contrast (4:14):** pick fire textures with natural contrast; very white ones look flat. Raise transparency at the end so it does not cut off abruptly.
6. **Embers (5:19):** off-centre spec textures, sized down, rotated, with transparency raised at the start. Lifetime matched to the smoke.
7. **Movement and detail (6:14):** remove random rotation so they rise at the end. Randomise lifetime and size so flashes do not sync. Avoid black-background textures.
8. **Vertical textures (8:57):** vertical textures for multi-direction explosions. Rotation -90 to point outward. Squash a bit.
9. **Glow (9:39):** glow over everything. ZOffset high, so it goes through the ground. Lifetime about 0.8 to 1. Transparency as a V-shape: less transparent at start, slow fade. Subtle.
10. **Shockwave ring (11:15):** circle textures that grow more at the start, with transparency up so it is subtle.
11. **Wind (12:17):** only for some effects. Perpendicular, spread 180, about 5 particles, size randomised a lot, a slight rotation.
12. **Flares and embers (14:18):** a flare with LightEmission 1, large and mostly transparent. About 10 embers above, fading with the rest. The narrator warns embers can look odd in a stylised look.

## 3. Slash hit, final recipe (OQ-iiNqwQ2Q, SoloTheDev, green, 24 s)
Colour is green, so use the layering only. Timings from frame stepping in 6-frame steps, about ±0.2 s [WATCHED]:
- **About 0:11:** character with blade raised; dark slash arc in front; no bright flash yet.
- **About 0:11.2:** the blade arcs down, with a dark trailing slash and small dust at the feet.
- **About 0:12:** the blade reaches the ground; a blue-white arc and dark streaks spread out.
- **About 0:12.5:** the slash has passed; dark glow and streaks trail the blade; sparkle points around the hit.
- **About 0:12.7:** the impact settles into dust and ground streaks.
Earlier 1 to 2 s samples showed: a thin vertical energy blade with a white-hot edge, white sparkles, dark red arcs on the character, and a large white-green burst with a bright core. Layer order: white core, saturated colour sheet, sparkles, vertical blade streak, then ground dust. Contact frame not confirmed.

## 4. Grey wind, final recipe (zygPSpCW4Cc, Roblox Studio)
What it looks like: a soft grey-blue smoke vortex around the character, with thin dark shards and white arc streaks. [WATCHED]
- **Smoke body:** circle-smoke emitter from the tutorial's smoke recipe [WATCHED]: EmissionDirection Front, SpreadAngle 15 to 25 then 360, Lifetime 0.5 to 3, Speed 25 to 100, Rotation -360 to 360, FlipbookLayout Grid4x4, FlipbookMode OneShot.
- **Swirl:** texture rbxassetid://10859315454, Color white, LightEmission 1, very transparent (Transparency 0.6 to 0.975, then 1). [WATCHED, tutorial advice]
- **Shards:** a few thin dark pre-placed parts, 3 to 5 per slash, faded over 0.5 to 0.8 s. [GUESS]
- **Avoid the old streak look:** soft, wide body; no Beam on the body; few short shards. [GUESS]

## 5. Sources
- Simple impact VFX (Stomp ground), TerKungTH: https://www.youtube.com/watch?v=1FpYjHQxQsU
- Stylized Explosion VFX Tutorial, Twist VFX: https://www.youtube.com/watch?v=J8uIGox3xfU
- Roblox VFX Ground Cracks Tutorial, Jam Pro: https://www.youtube.com/watch?v=umopkB9uAuA
- Sword Slash Combo, SoloTheDev: https://www.youtube.com/watch?v=OQ-iiNqwQ2Q
- Sung Jinwoo Bloodlust Activation (grey wind): https://www.youtube.com/watch?v=zygPSpCW4Cc
- Thunder Dragon, Megumin Explosion (showcases): https://www.youtube.com/watch?v=pXqH8vOZ8X8 , https://www.youtube.com/watch?v=c_6YHwMt2cU
- Our code: Crater.luau, LightCraterFX.luau (project files); notes: obsidian-vault/VFX.md, Magic/Craters.md

## 6. Open items
- Explosion sizes and emitter numbers: the transcript gives approximate values, and the screen did not show all of them.
- Ground cracks (Jam Pro): partial. No transcript; values not captured.
- Slash hit: contact frame not confirmed; steps were 6 frames.
- Rule 9 conflict in the crater code. Resolve before reuse.
- Everything not marked WATCHED, TRANSCRIPT or OUR CODE is a guess until tested in Studio.
