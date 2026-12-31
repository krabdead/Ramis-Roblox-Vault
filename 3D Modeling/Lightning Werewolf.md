# Lightning Werewolf

**Status 2026-12-29: modeled, painted, rigged, transformation, and all basic moves (stand, walk, run, jump, fall, land, draw, put away) in both forms, with pistols and with empty hands, on the private page, as `v16`.** A new base (`v17`, gray, no paint or moves yet) is being built, see New base. Paint and moves of it need rami's yes. Then the fighting moves. Nothing in Studio yet.

## Final light version (2026-12-29, on the private page, not in Studio)

- Arm fur has three saved versions in `Models/Werewolf/Practice`: `Before_Fur` (old), `Fur_A`, `Fur_B`. **B is in use, rami has not picked yet.** B is closest to the sheet: bare muscle with bolts, spikes only on the back edge.
- Normal 18,998 and charged 19,091 triangles. Both pistol pairs are extra, 12,384 together.
- Holes: the charged mane had holes of 0.34 square studs by the ears, now 0.01.
- Transformation: his fingers went through his jaw for 30 of 105 frames and no check saw it. Now his claws are up beside his head. `rig_werewolf.py` prints `CHECK HANDS`, it must say "touch nothing".
- Left over: up to 37 small faces of mane brush the ear root in run, jump, fall and draw (not seen in pictures), skin stretch 4.3 at the armpit in run and fall, flat roots on the back bolts, claws 0.09 under the floor at rest.

## What rami wants
- A fierce, beastly werewolf, cobalt theme, glowing lightning everywhere. No suit, no clothes, no armor.
- Body: "Start, wider like my picture". Giant shoulders and arms, tiny waist, short bent legs. Face, fur and lightning from the sheet. The body picture (`Models/Werewolf/Body_Type.jpg`) shows an existing anime character: proportions and stance only.
- **Two forms on one body** (rami's yes on the card, 2026-12-28): normal, and charged with a lightning mane, a lightning tail and 2 bolts on the back. It is his own second form, not a player turning into him. The power-up animation and effect get their own plan. The loose arcs round arms and legs are effects for later.
- Weapon: our own [[Lightning Pistols]], not the pistols drawn on the sheet.
- Paint: PBR anime look, no metal, no black outline. Strong glow on bolts, crystal, eyes, claws, mane and tail tips, mouth. Glow is its own map. Three palettes first ([[Creature Workflow]]).

## Model
- Files: `Models/Werewolf`. `sh final.sh` = three rounds of build and checks plus all pictures (about 3 minutes, run it in the background). `sh go.sh "front,side"` = one build and a quick look (add `nobuild` or `charged`).
- `sculpt.py` distance field, AutoRemesher, mirror. `build_werewolf.py` the werewolf. `pose.py` test pose with pistols, not the skeleton. `check.py` numbers. `look.py` pictures.
- 11.1 studs high, 10.2 wide, 10.7 long with tail. A player is about 5.
- Normal 19,624 triangles, charged 19,970, without pistols. Shared: `Wolf_Body`, `Wolf_Head`, `Wolf_Jaw`, `Wolf_Crystal`. Swapped: `Wolf_Mane`, `Wolf_Tail` against `Wolf_ChargedMane`, `Wolf_ChargedTail`, `Wolf_ChargedBolts`.
- Lightning on the body is real grooves with their own material `Glow`. Only the charged locks have a channel down the middle (`BOLT` in `sculpt.py`); normal fur has a ridge (`CLUMP`).
- Pistols: scaled copy at 1.75 (4.3 studs long). The original file is only read.

## New base (version 17, gray, 2026-12-29)
- Why: small fixes stopped raising the scores. rami: "I want the 90 plus", "Aim for 200 always aim higher". Steps 1 to 4 (gray wolf) have rami's go. Paint, moves and the page need a new yes.
- Files: `Models/Werewolf/base2`. `cage.py` plans the rings, `body.py` is the clay of the muscles, `build_werewolf.py` makes `base2/Werewolf.blend` in about 10 seconds, `bend_test.py` bends all joints. The old checks run on it unchanged.
- Skin: 32 rings round the body, 20 round arms and legs, 8 round fingers and toes, all quads, closed. Same joint places as before, so the moves can be fitted again.
- Bend test, same pose: 149 crushed edges on `v15`, 20 now.
- **No grooves cut in the skin.** The cuts were what tore the joints. The lightning paths are stored in the file (`rig`, `bolts`) for the paint.
- Both forms have the same tufts in the same order, so each normal tuft has its charged twin.
- The knees-out stance is rami's own body picture. Reviewers who do not see that picture mark it down.

## Gray sculpt of the whole wolf (2026-12-29, waits for rami's yes to the shape)
rami: "sculpt everything not just the mane". Work copy only: the painted and rigged wolf is untouched. Files in `Models/Werewolf/Practice`: `sculpt_body_head.py` (body, claws, head), `sculpt_fur.py` (all fur, `high` or `charged`), `Wolf_Sculpt.blend`, `Wolf_Sculpt_Charged.blend`. Picture: `Models/Werewolf/Sculpt_Before_After.jpg`.
- Order told to rami: gray sculpt, rami's yes, light version under 20,000 triangles a form with the detail baked in, paint, 28 moves, reviewers.
- First sculpt, four reviewers: modeler 66, artist 67, animator 69, player 69. Weakest: short fur 51, legs and tail 61. Best: reads from far 81, outline 76.
- All four named the same faults: fur stuck on as loose blobs, balloon muscles, ball heel with spikes, bead fingers, bald forehead, holes in the nose, bare cone on the tail tip. Fixed after that, second review running.
- For the light version: the fur is one closed mass now, so the rig script can no longer tell the locks apart by island number. Give weights by place, or split it into mane, shoulders, arms and tail.
- Animator's tests before baking: arms overhead, elbow at 120 degrees, deep crouch, head turned 60 degrees.

## Paint
- **Palette: Midnight Volt (B)**, rami: "i want b but oposite lightining glow". Fur dark, main, light, tips: normal `0A1230 16265C 2C4A9E C4D3F5`, charged `0C1A4A 1B3A9C 3F6BE8 DCE6FF`. Lightning edge, middle, core: normal `1A2BFF 2F7BFF B5D4FF` (deep cobalt), charged `1747FF 19D3FF C9F7FF` (bright cyan).
- `paint.py` unwraps with xatlas and paints; writes `Werewolf_Painted.blend` and `Maps/`. `sh final_paint.sh` = three rounds, checks and pictures. `look_paint.py` pictures, `check_paint.py` numbers. To change the glow colors change `BOLT` in `paint.py`.
- Four sheets. **Skin** (body, head, jaw, crystal): color 2048 for each form, glow 1024 for each form, normal 1024 and roughness 512 shared. **Fur** (normal mane, tail), **Charged** (charged mane, tail, back bolts), **Pistols** (color and glow for each form): color, glow and normal 1024, roughness 512.
- No metal map, as in [[Texturing#Standard look]].
- The glow map is only a strength. Its color comes from the color map, as in Roblox. Strength stays at about 0.7, or the light turns white.
- Paint is computed from the place in space, so no seam shows. The right side shares the paint of the left.
- The halo in the pictures is drawn after the render. In the game that is Roblox's bloom.

## Page
- Newest: [transformation and moves]((private viewer link removed)rtifact/Bt68Tw9V1CUF1jzfmiHFBx) (private, 2026-12-29). The ground moves under him at his own speed.
- First page, still with the rough test: [Lightning werewolf]((private viewer link removed)rtifact/2Kt9xCweQLGAaZ2eLDBZT8). It was found **public** on 2026-12-28, so it is only updated on rami's yes: both forms, back bolts, pistols and player on and off, close-ups. Files in `Models/Werewolf/viewer`, packed by `export_page.py`.
- Open question to rami (2026-12-28): back bolts stay solid, become a lightning effect in Studio, or go.

## Animation plan (rami's yes, 2026-12-28: "yes upright")
- Order: skeleton (with finger and claw fix), still poses for rami's yes, animations in Blender, page with buttons, Studio.
- Moves: idle, walk, run (**upright, pistols in his hands**), jump, fall, land, pistol aim and shoot, claw attack, roar, hit, death, charged idle, change into charged (about 3 s, the swap hides in a white flash), change back (about 1.5 s).
- One skeleton for both forms. The server only sends "charged" or "normal". Flash, sparks and arcs are Studio effects with their own plan.

## Skeleton and transformation test
- `rig_werewolf.py` reads `Werewolf_Painted.blend`, writes `Werewolf_Rigged.blend` (skeleton `WerewolfRig`, 86 bones, 18 of them mane). Then `export_page.py` packs the page. `look_rig.py` pictures of any frame.
- rami's yes to the transformation (2026-12-28, "okay lets do it"): light turns cyan first, the swap hides in one lightning strike, fur shoots up from head to tail, back bolts burst out, charged stance. Shorter and backwards for changing back.
- **The charged mane is stored pressed flat onto the normal mane.** So both forms have the same rest pose and nothing jumps at the swap. The mane bones raise it (clip `AN_Werewolf_ChargedStand`). Every charged move needs that mane pose, or his fur lies flat.
- Pressed flat it lies 0.19 studs from the normal fur on average, 0.55 at most. Five clumps on the back of the skull have no twin; they wait under the normal mane.
- Clips (in place, no root motion, keyed 60 times a second): `AN_Werewolf_Idle` 3 s loop, `ChargedIdle` 2.4 s loop, `Transform` 3.73 s, `TransformBack` 1.93 s, `Hold` (arms with pistols), `Stand` and `ChargedStand` (still). Transform starts and ends exactly on the breathing loops.
- **How the motion is made smooth** (rami: "keep polishinhg make it smooth"): the keys are only targets, every bone follows its target like a weight on a spring. Hips first, then chest, arms, head, last fingers, ears, tail (`LAG` in the script). Fur clumps each have their own spring and start time (`OFF`). `measure_motion.py` measures it: biggest speed jump 210 studs a second in the rough test, 24 now.
- First test kept in `Models/Werewolf/v7`.
- Fingers close until they touch the grip, measured, and never go into the pistol. The little finger hangs in the air because the grip is shorter than his hand.
- **Color change, only with what Roblox can do:** a script can change a part's `SurfaceAppearance` tint, glow strength and glow tint while the game runs, not its maps ([docs](https://create.roblox.com/docs/reference/engine/classes/SurfaceAppearance)). So the light goes part by part: crystal, body, head, mane, tail. At the swap the charged paint starts tinted down to the brightness of the normal paint. Not tried in Studio yet. One report said the glow did not show in live games; try it in a published place.
- The crystal must stay its own part in Studio, or the light can not start there.

### Movement clips (2026-12-29, waiting for rami's look)
`moves.py`, run by `rig_werewolf.py` (`ONLY=Walk` makes a test quick, `SAVE=other.blend` keeps the real file safe). All in place, 60 keys a second. Names: `Walk` is with empty hands, `WalkPistols` with pistols, `Charged` in front for the charged form (mane already up).

| Clip | Normal | Charged |
|---|---|---|
| `Walk`, `WalkPistols` | 3.2 s loop of 4 steps, **3.96 studs a second** | 3.07 s, **4.33** |
| `Run`, `RunPistols` | 1.67 s loop of 4 steps, **18.97** | 1.6 s, **20.56** |
| `Draw` | 1.3 s once, pistol to the hand at frame **11 (left), 8 (right)** of 30 a second | same |
| `PutAway` | 1.33 s once, pistol to the back at **17 (left), 19.5 (right)**, ends with a loose shoulder roll | same |
| `Idle`, `IdlePistols` | 6 s loop | 4.8 s |
| `Jump`, `Fall`, `Land` (+ `Pistols`) | 0.8 s (the game lifts him at frame 9), 1.07 s loop, 1.2 s | same |

- rami, on the first ones: "make the animations more fluid and the gun a little bigger and the animations are stiff". On the second ones: "the walking jsut feels robotic and also the running feels too fast". Copies are in `v9` (first), `v10` (second) `v11` (before the rating) `v12`, `v13`, `v14`, `v15` (pistols still at the thighs).
- **What made it robotic:** every joint on the same even wave, left and right as mirrors, feet moved flat. **Now:** key poses with uneven timing (heel down, quick heavy drop, slow roll over the leg, late push), four steps in a loop that all differ a little, the foot rolls from heel to toes, the head stays on its target while the shoulders work. Springs only move ears, tail and fur. All numbers of a gait stand together in `walk()` and `run()`.
- Run steps are 28% slower than before, and both feet are off the ground almost half of the time. A slider on the page changes tempo and ground speed together: **ask rami which % they like**, then put it into the clip.
- **Feet only stay still on the ground if he moves at the speed in the table.** For another speed play the clip faster or slower: wanted speed divided by the speed in the table.
- **Pistols cross like an X low on his back, over the tail** (since `v16`). rami, on the pistols at the thighs: "The guns are floating and I want them to be like the draw from the guns it self like a cross and closer to body and may them a little smaller". Scale 1.8 now (was 2.05, about 12% smaller). They stay two separate objects. Two bones for each: `GunL/R` in the hand, `HipGunL/R` on the back (child of `Spine1`). Same offset on both, so changing the bone at the grab frame shows no jump. The right one lies on top: drawn first, put back last. Long mane tips lie over the pistols, on purpose.
- **Draw on the move:** play the whole upper body **and the tail** (spine, chest, neck, head, arms, fingers, tail) of `Draw` or `PutAway` over the walk or run. Fade in: `Draw` 5 frames, `PutAway` 7. Out over the last 11. Without the tail the pistol cuts it in the run. With 7 frames for `Draw` the right arm is half a turn away from the run and snaps to the other side. Hips and legs stay with the walk. With only the arms the hands missed the thighs and brushed his body. This way the hand meets the pistol exactly, so it can just change its bone at the grab frame. In Studio that needs an upper-body copy of the clips.
- **Transformation: hide the pistols.** The page hides them. Tested with the pistols at the thighs only, not again on the back.
- `check_draw.py` measures all of this (`PROBE=check_draw.py`). Nothing left over: only the hand touches the pistol, at the grab.
- **Fades that were tested** (as Roblox fades): stand, walk, run 0.2 s. From walk to run start at the walk's place in the loop minus 0.08. Draw in 0.12, out 0.15. Jump 0.08 from standing, 0.14 from walk or run, fall 0.13, land 0.07.
- **Foot dip while two moves are mixed:** fixed by lifting him by exactly as much as the lowest foot would be under the ground. The game needs the same small step on each player's own computer.
- Results, three equal rounds: feet slide 0.003 studs at most, 13 of 28 clips touch nothing, in the other 15 only his own back fur lies over the pistols (`v16`). `check_blend.js` tests the fades: worst speed jump 51 (tail, jump from the run).
- A knee must never fold tighter than hip to ankle 1.05: the build stops. So the foot can not kick up high in the run, his legs are too short.
- Not possible: toes that spread, all toes of a foot are one bone.
- **What made stand and air look dead:** left and right the same, and nothing moved but the head. **Now:** weight on one leg, hips against shoulders, pistols at two heights, deep breath, a snarl, a shoulder roll. In the air one knee up, one leg behind, one arm high, one low. He lands on the right foot, then the left, and holds the crouch.

### Ratings (2026-12-29, 0 to 100, three fresh reviewers each time)
| | Animator | Creature artist | Anime RPG player |
|---|---|---|---|
| Before (`v11`) | 68 | 71 | 69 |
| After the first fixes | 69 | 69 | 71 |
| Final (`v12`) | 70 | not asked | not asked |

- After the second scores one more pass: longer flight in the run, more drift in the fall, softer tail, pistols beside his face in the draw, back bolts more upright, pistols hang a little further out. Run, blind side by side with the `v11` run: new 72, old 68, so the new one stays. Copy: `v12`.
- Animator, final: walk 69, run 70, draw 71, stand 67, jump 66, fall and land 72, transformation 75. Next ideas: deeper crouch before the jump, the front foot reaches further in the run, a tail wave from root to tip.
- What holds the score down is his look, not the moves. **rami has to choose, it changes his look:** pale chest, belly and muzzle with near-black hands, feet and back (as on the sheet); one bushy tail instead of plates; mane in big, medium and small tufts; something that holds the pistols at the thighs.

**Version 13 (2026-12-29).** rami: "no you decide what to change", "We need higher scores", "At least a 90", "Also add a pro modeler reviwer".
| | Animator | Artist | Player | Modeler |
|---|---|---|---|---|
| `v13`, four new reviewers | 71 | 74 | 73 | 73 |
- New look: pale chest, belly and muzzle, near-black hands, feet and back, one brush tail, mane in three sizes, snarl, small lightning clamps for the pistols (no holsters or straps: rami wants no clothes). New stand, walk, run, jump, landing and transformation beats.
| `v14` | 70 | 74 | 74 | 71 |
| `v15` | 71 | 74 | 71 | 74 |
- Two rounds of small fixes, no rise. What the four name as the limit: rough bends at shoulder, elbow and knee, fur like crystal shards, weak legs, bolts on blocks, many tiny UV islands. Suggested to rami: rebuild the base. `v16` (crossed pistols) has not been rated.
- Lowest: jump (64). Highest: transformation (80 to 83). General lessons: [[Creature Workflow#Review lessons (read before you start)]].

**New sculpted wolf, four fresh reviewers each:** gray 68.5, gray light version 71.3, painted 74.3 (modeler 74, artist 74, animator 73, player 76). Painted by part: far view 83, outline 80, charged 79, color 78, tail 78, head 77, mane 75.5, likeness 75, shoulders 74, hands 71, legs 70, belly and back 70, arm and shoulder fur 59. That painted version is saved in `Models/Werewolf/Practice/Before_Fur`.

### Effect times for Studio (frames of 1/30 s)
| Effect | Transform | Change back |
|---|---|---|
| Crystal beats | 12, 21, 29, 36, 42 | none |
| Light turns cyan (back: to cobalt) | crystal 10-20, body 16-33, head 27-39, mane 31-43, tail 35-47 | tail 26-35, mane 27-37, head 29-40, body 31-46, crystal 38-52 |
| Lightning strike | 48-55 | none |
| Flash | up 47-50, fades 51-63 | up 20-25, fades 26-36, half as strong |
| **Swap of the two forms** | **50** | **25** |
| Charged paint to full brightness | 51-67, head 51-59 | dims 4-21, head 16-24 |
| Fur wave | 50 to about 70, head to back | lies down 3-22, back to head |
| Roar | 51-76 | none |
| Small sparks | 50-85 | 25-50 |
| Back bolts burst out | 72 | pulled in 3-13 |
| He slams down | 83 | none |
| Shakes himself | none | 18-42 |
| Settled in his stance | 112 | 58 |
- Roblox limits looked up: at most 4 bones on a point, none on Root, bones only turn and move, never scale, 20,000 triangles a mesh.

## Lessons
- rami pinned a bug on the charged back bolts: flat from the side, straight through a mane clump, loose below it. New bolts kink in two directions, grow from the back of the shoulders and touch no clump. The build now stops if a bolt cuts the mane. Look at every loose part from the side too, not only from front and back.
- A second light without shadows made a gray jagged patch under the mane in the pictures. It was not in the paint. Only the soft fill light may skip shadows.
- xatlas with brute force packing and a first scale that is far too big ran over 5 minutes. Start from the surface area and use the fast packer: 16 seconds.
- AutoRemesher works on a creature body. Blow up hands and feet before it and shrink them after (`swell()`), then small parts get more quads in one closed skin.
- Cut the grooves one at a time with the EXACT boolean. All at once left about 270 bad edges. The MANIFOLD solver did nothing here.
- The cutter must stand well above the skin (0.14), or small islands of skin stay in the groove.
- Lock kinks (`jag`) above about 0.3 look messy.

- AutoRemesher can drop a finger when the quad count or the clay changes a little. The build now measures every finger and tries the next count until all are there.
- rami, version 2 (2026-12-28): "the head amd fangs and head in general looks worse quality" and "the teeth are not 3d". Loose flat pieces stuck on a smooth ball look cheap. **Sculpt the face as one form** (`head.py`): brow, sockets, cheekbones, snarl folds, swollen lips and lip edge all melt together; fur locks start inside the skin and follow it.
- **Teeth:** round closed cones (6 sides, canines 8), widest at the gum, seated in a modeled gum ridge; uppers and lowers interlock. `check_teeth.py` measures that each is closed and as thick as it is wide.
- The mouth line is measured on the clay first (`arch()`), then lip edge, gums and teeth are placed on it.
- Loose crumbs of clay crash AutoRemesher: `one_piece()` drops them. `bake(floor=True)` cuts everything below z 0, so a part built round 0 needs `floor=False`.
- Fewer steps in a groove cutter leave islands of skin, and a wrong height can leave holes. The build now drops islands, tries other cutters and stops if the skin is not closed.
- rami, version 3 (2026-12-28): the werewolf's head fur "is blat" (read as flat). The locks were only 0.3 to 0.42 as thick as wide. **Fur clumps need a full cross-section:** about 0.8 to 0.85 thick against wide, round belly, ridge on top, small root sunk in the skin, long thin tip, 3 sizes that overlap. Same triangle count per lock. `check_fur.py` measures it, `sh look_fur.sh old.blend new.blend out.png` shows old and new.
- Thick clumps that are too short look like pebbles or a pinecone: make them longer, not only thicker.
- rami, version 4 (2026-12-28): "his tail looks like it has holes". The tail's inner tube flipped its up direction halfway, so it twisted and its last half was inside out. Roblox does not draw faces from their back, so that is a hole. Blender's normal pictures hide it, and counting open edges does not find it. **Always run `check_holes.py`**: it looks at both forms from 40 directions at 3 zooms and measures every face seen from its back. `look_tail.sh` renders the tail with back faces hidden.
- What is left are slivers up to 0.011 square stud in the corners of the lightning grooves (limit in the check: 0.02).
- The groove cutters keep a turned end cap on purpose: with a proper cap the boolean ate the body.
- Pictures have a soft light on the camera, so shade is not taken for a hole.
- Versions 1 to 4 are kept in `Models/Werewolf/v1` to `v4`. `sh look_head.sh Werewolf.blend out.png` shows the head closed and open.

- rami (2026-12-28): "his ear is inside the fur". The ears are bigger and further out now, and the forehead fur goes straight back between them. `check_ears.py` measures how much of each ear is seen (front, side, three-quarter: 95% or more; charged was 0%). The rig also checks that no fur goes through an ear in any frame.

## Not tested
Paint in Roblox (its light, its bloom, the emissive map). Roblox import of the skeleton, a real phone, the fades in Roblox itself.

## Sheets

Related: [[Creature Workflow]], [[Creature Style]], [[3D Modeling]], [[Lightning Pistols]]

## Charged pistols
**Status 2026-12-29: version 5 painted and in the rig, in his hands and on his back in every charged move. The normal pair turns into it at the swap of the transformation. Not in Studio.** The gray version 5 is saved. rami: "Also make pistols for the charged", sent the sheet, then "Do it" to the plan (without the three palettes and AutoRemesher). Files: `Models/ChargedPistols` (`build_charged.py`, `pictures.py`, `ChargedPistols.blend`, `Gray_Model.jpg`, `Sheet.png`).
- Same length (2.44 studs), grip and origin as his normal pistols, so the same hands and moves fit. 6,848 triangles each.
- Uses the shape helpers of `LightningPistols/build_pistols.py`; that file is only read.
- Scores of the gray model, four fresh reviewers each: version 1 about 71, version 2 about 73, version 3 about 75, version 4 about 76, version 5 not scored.
- The sheet's front view (one frame, three lights) does not agree with its three-quarter view (two barrels). The model follows the three-quarter view.
- After the yes: paint with glow, into his hands and on his back in the charged moves, swap in the transformation, finger fit and touch check. Lessons: [[Weapon Workflow#Review lessons (read before you start)]].
