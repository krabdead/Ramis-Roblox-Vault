# Scythe M1 and M2 Plan

Status: **M1 look approved by rami 2026-12-24 ("i aprove for now", may still be adjusted). M2 and Crossing Death: animations approved and in Studio; the code that makes them work waits for rami's yes to the plan below.**
From rami's M1 and M2 pictures (2026-12-24), made with the prompts in [[Scythe M1 and M2 Combined Prompt]]. Strength: M1, then M2, then the special move.
The picture's bent limbs, swapped grips and the missing blade in hit 3 pose A are not followed: R6 limbs are straight, and rami's hand switches, grips and skull direction stay.

## M1 poses
| Hit | Stays | Changes |
|---|---|---|
| 1 | coil, low leap, wide cut, long lunge | nothing |
| 2 | jump, hand switch, cut from upper right to lower left | deeper and longer landing lunge |
| 3 | spike planted, swing round it, cut from left to right | spike goes in beside him, less time round the shaft, lower and wider cut, wide low end stance |
| 4 | leap with a full turn, slam | back arches more, scythe further behind his head, low hold with the head up at the enemy |

## M1 effects
- **Stays:** one slash per hit, drawn from the blade's real path; dark layer, crimson body, pale core; hit flash, dust, sparks; hit 4's ring, rocks and spikes; hit 3's crack where the spike goes in.
- **New, every hit:** aura over the whole scythe, strongest at the blade (its smoke comes only from the blade now); 2 thin ribbons round body and feet; small skulls (3, 4, 4, 5) that follow the scythe's own path a moment later.
- **Hit 4 only:** the skulls are thrown outward, crystal shards, straight glowing cracks, aura flares.
- **Keeps it clean:** skulls and ribbons stay behind the blade, are smaller and darker than the slash, and are gone before the next hit's slash.
- **3D meshes:** small skull, ribbon, crystal shard. Each is one shared mesh.

## M2 poses
| Part | Stays | Changes |
|---|---|---|
| 1 Slam | leap, blade into the floor | same back arch as M1's hit 4; he turns as he pulls the blade out |
| 2 Kick throw | toss, spinning jump kick on the shaft, hands empty | leg fully stretched at the kick, low landing while the scythe flies away (the picture's pose C, kneeling with the scythe, is not followed) |
| 3 Flying scythe | the scythe flies, hits and hooks the enemy back | lower sprint, body far forward, arms trailing; he jumps to catch it with one stretched arm |
| 4 Final slash | second hand grabs, whole body turns, wide cut | lowest and widest lunge of the set, holds low with the head up |

## M2 effects
- **All parts:** the M1 aura and ribbons, stronger; 4 to 6 skulls. The aura stays on the scythe while it flies, the ribbons stay with him.
- **1:** thicker slash, dark smoke, more rocks, skulls burst up out of the ground.
- **2:** the round kick burst stays, with thin speed streaks.
- **3:** the spinning ring that is there gets a dark smoky layer and a brighter edge, so it reads as a burning ring; the skulls fly after it in a line.
- **4:** the biggest slash of M1 and M2, one medium skull bursting out of it, crystal shards, glowing cracks.
- **Mesh:** the medium skull is the same small skull, larger.

## Scale (100,000+ players)
- One small message per M1 hit and one per M2, which also starts the scythe's flight; the server works out the flight and its hits itself; the server checks the timing and who is hit, and tells only nearby players. Devices draw everything.
- Full effect for the 8 nearest attackers (3 on phones). Others: slash and hit flash only. Far away: animation only.
- Phones: 2 skulls, 1 ribbon, half the particles. Everything is pooled. These limits are guesses until tested in Studio.

M1 as built: skull (700 triangles) and shard (16) come from `build_fx.py` (FX.glb). Hits 2 to 4 have new poses, hit 3 spends 4 frames less round the shaft, hit 4 winds up 11 frames longer so the enemy can escape. Skulls fly the blade's path .18 s later. 58 to 60 frames a second in the browser; phones and Studio not tested.
**Slash (rami, 2026-12-24: "kinda mid i want a thicker slash", with a picture of a green brush-like crescent):** now a solid crescent on the blade's path, about 4.6 studs wide and 2.3 thick, with a ridge above and below so it is thick from every side. Dark, crimson and pale streaks run along the cut, thin arcs outside it, and it is eaten away stroke by stroke. M2 uses the same slash. Findings from rami's video are still to come. In Roblox this shape needs a crescent mesh per hit, or Trails; not decided.
**Slash B and new aura (rami, 2026-12-24: "b", and "yes this but keep the sculls"):** built on the page, waiting for rami's look.
- Slash: ragged near-black rim outside, crimson body, one smooth pale core along the middle, flame tongues on the inside, and a thin crimson streak that stays about 0.25 s. The thick part lasts 0.4 s, not the 1 s of the short, so the hits do not cover each other. Seen from the side the core slides to the edge, otherwise it shows as two lines.
- Aura: the flames are gone. A thin crimson line with a pale core on the cutting edge, a little past the tip, over a soft glow and a dark band. Off on his back, fades in on the draw, faint ring at the tip on the draw and before the slams, a few dark specks when it moves fast. Skulls unchanged. Recipe in [[Weapon VFX]], slash in [[Slash VFX]].
- Roblox: the aura is two Beams along the edge, which is close to how the page draws it. Not built there.

Enemy side: [[Scythe M1 and M2 Enemy Hit Plan]]
Related: [[Scythes]], [[Move Workflow]], [[VFX Style]], [[Scythe Special Move 1 Plan]]

## Hit 1 in Studio (2026-12-24, awaiting rami's try)
- Everything is in `ReplicatedStorage.Scythe`: `CrimsonScythe` (model, aura), `SlashVFX` (slash, flames, skulls), `Anims`, `ScytheContext` (R = take out or put away, left click = swing), `ScytheFX`, `Client`, `Server`. Look test only: no damage, no phone button. Files: `Models/Scythe/Studio`.
- Slash = four Beams (Dark, Body, Core, Streak) on one curve fitted to the blade's path. Each frame the client keeps only the piece between tail and head, so the picture stays pointed at both ends. The clip's own time is the clock.
- Move the slash in `PreRender`. In `PreSimulation` it was up to 6 studs behind the blade; now 0.1 to 0.3.
- Skulls and flames sit on `Burst1` to `Burst6` along the path (`At` = place on the path, `Count` = how many). One emitter on the blade tip bunched them up, because the blade crosses the whole path in about 5 frames.
- Trails on the blade were tried and removed: at this speed they are flat, faceted sheets.
- `WaitForChild` is not allowed inside `BindToSimulation`.
- Newly uploaded pictures show as plain blocks of colour for the first few seconds of each play session, until Roblox has finished processing them. `PreloadAsync` returns Failure for them ("No asset content representation found") while older pictures succeed. Drawing them early at 0.99 transparency or in an ImageLabel did not help. Still so 20 minutes after the upload.
- The Humanoid eats about a third of the forward step: 5 asked, about 3.4 in play.

## Whole M1 and movement in Studio (2026-12-24, awaiting rami's try)
- rami after trying hit 1: slash good; shine, glow, lag and the blade in the floor bad. Fixed: material Plaster (Neon switched on a full-screen glow pass), glow is a thin line plus a soft wide one. 20 scythes cost 4.4 ms a frame before, about 0.1 now (Studio, this laptop).
- `Slashes` folder replaces `SlashVFX`: `Hit1` to `Hit4`, each with its own curve and bursts. `Hit4.Ground` holds the cracks (flat Beams, tag `CrackGlow` = the light part), `Middle` the thrown skulls, crystals and flames. Hit 4 costs about 2.5 ms a frame while its effects show.
- Clips: 15 new ones in `Anims`. Hold, Back, Draw, DrawBody and Hit1 to Hit4 were made in Blender. Idle, Walk, Sprint, Jump, Fall and Land with the scythe came from the movement page with the scythe carried higher; rami keeps them for now, rework in Blender later. New and changed clips are made in Blender (rami's rule).
- Sprint picks the movement; the Scythe module plays the twin clip at the same time and speed, so Sprint and Dash are untouched. Order: Dash (Action), Hold (Action2), movement twins (Action3), hits and draw (Action4). Put away = Draw played backwards.
- Combo: a click during a hit, or up to 0.4 s after it, plays the next. State on the Humanoid: ScytheOut, ScytheDraw, ScytheSwing, ScytheHit, ScytheNext.
- Blend two clips with the same fade in and out, or the lower-priority pose shows through and the blade dips.
- Known: the blade tip still dips into the floor on slopes from about 10 degrees when running uphill (0.4 at 10, up to 1.2 studs at 20) and for a few frames in some dashes. Not tested: two players, phones (no button), real server lag.
- Pipeline: `studio_clips.js` (GLB to clips, floor check, slash curves), `crystal.js` (the crystal picture).

## Heavy hit 4 (2026-12-24, built and parked, waiting for rami's upload yes)
- Where: `ServerStorage.Scythe_new_hit4` is the whole new folder, not finished. `ReplicatedStorage.Scythe` is still the working old version. To switch: upload the clip and the two faces, set `Anims.Hit4` and the two Decals in `Faces`, then swap the folders. Files: `Models/Scythe/Studio`, old versions in `Models/Scythe/Old_Hit4`.
- Clip: 75 frames. Coil, leap, cut 22.5 to 26, slam 26, freeze 26 to 29 (three held frames inside the clip, so body, slash and effects stay together and the server timing is untouched), blade stuck in the floor, heavy breathing to 55, up. Walking ends it from frame 57.
- `Hit4.Burst` = spikes (tapered Beams, no picture) and the ring, `Around` = smoke and embers, `Ground.Feet` = foot dust, `Debris` = 14 pieces that copy the floor's colour and material and move with [[Craters]]' own functions, gone about 2 s after the slam. `SlamEdges` and `SlamTint` = red screen, own player only. `Faces` = two Decals copied onto the head once per character; his own face and a face accessory are hidden meanwhile.
- Smoke, embers, dust and ring use stand-in pictures until the VFX Studio plugin pictures come.
- Phones: half the thrown particles and pieces. Other players on the lite level: only the slash, cracks, main spikes and ring.
- Known limit: 3D heads (MeshPart) keep their own face.
- Studio draws nothing while the computer is locked: PreRender never fires, so look, video and frame time need an unlocked screen. A clip registered with KeyframeSequenceProvider loaded its length but never moved in Play, so the new clip needs the upload before it can be tested there.
- Uploaded 2026-12-24 with rami's yes: heavy Hit4 135232192170035, FaceTeeth 138758391144389, FaceShout 113686473618220. Set in the parked version; next is swapping the folders and testing in Play.
- Plugin flipbooks (VFX Studio) now in the parked version, all load in our place and their grids were checked on the sheets. They are other people's uploads, so they could disappear: smoke 11632052078 "Cartoony smoke" by kirbyzaz (8x8), foot dust 14641036736 "FLAME PARTICLE" by underbottomhitter (4x4), embers 13857087542 "FlamebitsFlipbook" by NinJared_XD (4x4, orange in the picture, so the crimson is only a tint), thin ring 14995139783 "Circle1" by Ambidect (4x4), burst behind the spikes 12360899465 "Flame burst" by kirbyzaz (4x4). Spare: 13504388478 and 13494950328 by NinJared_XD, 12156297119 by kirbyzaz.
- Spikes checked in the Edit view: LightEmission must stay 0, or the crimson turns pink against a bright sky. Flat ring = Beams without a picture; the attachments' Y axis has to lie flat, or the band stands up.
- 2026-12-24, after two filmed runs: heavy hit 4 is swapped in at `ReplicatedStorage.Scythe` (old one: `ServerStorage.VFXBackups.Scythe_before_heavy`). "Flame burst" and the orange embers are out; 12329133324 "ArcaneRing3" by niitroxen lies on the floor as the burst, embers are our own star. Not used: 11037173289 (solid black background), 13525831027 (cut off at the right edge).
- rami: wait for new effects before going on. Plugin picks to compare on one sheet when Studio is free: cracks 7994630128, 7994629852 (imShuang01), 11155931654 (IxJoke); sparks 118323587821210, 106087320867193, 13504062786 (NinJared_XD); burst 18326080169 (realkilometers); wind 11973936966 (DevLuckk), 15606777441 (Midori8972), 13131393513 (OkamiAtlas); ring 12402891438 and arcs 12402878232 (Ekzotericheskiy), 14187131206 (Ambidect).
- Open: smoke at the floor (raised and made smaller, not seen yet), faces up close, dash, walking out, respawn, frame time, video.

## Heavy M2 clip (2026-12-24, awaiting the coordinator's check and rami)
- Files: `Models/Scythe/M2_heavy` (`anim_m2.py` reuses a copy of `anim_pro.py`; `M2.glb` clip `AN_R6_Pro_M2`, `M2.blend`, `M2.json` frames, `M2_tracks.json` blade tip and skull per half frame, videos). Not in Studio, nothing uploaded.
- 129 frames at 30 fps (4.3 s), one clip from the ready pose back to it: coil, leap, slam (contact 22, freeze 3), yank, toss (46), kick, the flying wheel, catch (76), last cut (86, freeze 4), breathing low hold, up. Travels 9.5 studs.
- Gotcha: `anim_pro.py` uses `END` for the lower hand wrap. A script that exec's it must not reuse that name, or the scythe lands 30 studs away.
- Round 2 (2026-12-24, after the coordinator's check): moving feet are lifted into steps (worst planted slip 0.19 studs per half frame), blade below the floor only while stuck (22-38). Faces, full frames: teeth 4, shout 21.5, teeth 35, shout 52.5, teeth 57, shout 85, teeth 92, own 112. The freezes are inside the clip, so game code must not add its own. Video `M2_round2.mp4`; round 1 script `anim_m2_round1.py`.

## M1 finished, M2 and Crossing Death clips in Studio (2026-12-24)
- All four hits have the approved slash ([[Slash VFX]]) and matching background effects. Code: `ReplicatedStorage.Scythe` (`Scythe`, `ScytheFX`), effects in `Slashes.Hit1` to `Hit4`.
- **20 other players swinging the whole combo** (Studio, rami's PC): 16.4 to 17.3 ms a picture (worst 5%: 25 to 34), effects switched off 16.5. An earlier run rose to 38 ms; the longer run (8 rounds) did not repeat it, so the rise is not explained but not from the effects piling up. Memory climbs about 4 MB a second in Studio also when nobody swings, so that is not the scythe. Phone and real players: not tested.
- **"No asset content representation found" warnings:** they come for our own uploaded pictures (crystal, slash pictures, shout face). The pictures still show; checked by eye. Probably Studio asking for a version of the picture that does not exist and then using the original (a guess, Roblox does not document it).
- **Clips uploaded with rami's yes:** M2 75189491261257 (259 keys, 4.3 s), CrossingDeath 73967967786998 (109 keys, 1.8 s), as `Anims.M2` and `Anims.CrossingDeath`. In Play the poses match the Blender files (checked at 3 frames each). Nothing plays them yet.
- Uploading animations: the web upload refuses .rbxmx for animations. `AssetService:CreateAssetAsync` in Studio works. `studio_clips.js` writes `Studio/M2.rbxmx` and `Studio/CrossingDeath.rbxmx`.

### Plan for making both work (sent to rami 2026-12-24, waiting for a yes)
- M2 on a short right click (let go within 0.2 s), so holding right click still turns the camera. Crossing Death on T for testing (free in the place on 2026-12-24).
- Both become extra entries in the `HITS` table of `Scythe`, with two new buttons in `ScytheContext`. State stays on the Humanoid.
- No damage, blocking or enemy reactions yet. No new pictures.

### M2 stopped at a safe point (2026-12-24)
rami said yes to the plan, then stopped the M2 and Crossing Death to work on the slash first. Do not go on with either until rami says so.
- Built and in Studio: quick right click = M2 (held longer than 0.2 s = only the camera), `Slashes.M2Slam`, `M2Wheel` (fixed to the flying scythe), `M2Cut`, faces, steps. M1 still works. Backup of the whole folder without M2: `ServerStorage.VFXBackups.Scythe_before_M2`; files without M2: `Models/Scythe/Old_M1_only`.
- Tested: tap, hold, left click after it, right click during hit 1, two filmed runs, 0 script errors.
- Open: the floor crack shows as a black square for a moment on the very first slam (picture not ready yet), a retest after the scythe's cutting smoke was switched off during the flight, the 20-player test, travel is 8.3 studs of 9.5, no phone button, the video. Crossing Death: only the clip.
