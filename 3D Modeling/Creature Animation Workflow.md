# Creature Animation Workflow

**Rule (rami, 2026-12-25, project rule 10):** all animations are made in Blender, then brought into Studio as clips. Code plays them; it does not make them. Chains and other hanging parts are rigged and animated in Blender too. Only effect motion (particles, tweens, camera shake) may run in code.

**Ponytail:** the simplest way that fully delivers what rami asked for, at the quality, look and depth rami asked for.

For every creature's movement: skeleton, poses, ground, air, blending, checks, page, rami's yes, then Studio. Part of [[Creature Workflow]] (steps 9 and 10). The hellhound's proven parts are in the section below. **Skills:** ponytail, rigging and animation. **Tool:** Blender. **Starts only** after rami approves the gray shape and the paint (see [[Creature Workflow]], step 5).


## Steps
1. **Skeleton.** Like the hound's, plus wings, a longer neck and a longer tail. Check that the skin bends cleanly. *(Proven base: the hellhound's rig, below.)*
2. **Key poses first.** *(NEW, not proven yet.)* A few still poses for each animation. rami says yes before anything is animated.
3. **Ground.** Idle, walk and run. Each foot gets its own moment, and no feet slide. *(Proven on the hellhound: clips table below.)*
4. **Air.** *(NEW, not proven yet.)* Takeoff, hover, level flight, climb, dive, turning left and right, landing. The hound never flew.
5. **Blending.** *(NEW, not proven yet.)* A slider test that the move goes smoothly from climb to dive, the way the player will aim in the game.
6. **Checks in every frame.** Feet on the ground, wings not cutting into the body or the rider's seat, a nice tail wave, from several sides. Check for **gaps as well as cuts** (the werewolf's pistols floated almost 1 stud off his back because the checks only looked for cutting), and check hands against the face in every move. *(Proven checks: pass values below.)*
7. **Page.** A button for each animation, at normal speed.
8. **rami's yes, then Studio** (Studio is the last step, as clips made in Blender).

## Review lessons
From the ratings of the [[Lightning Werewolf]] (2026-12-29). Add to this list after every round. Look: [[Creature Workflow#Review lessons (read before you start)]].

**What cost points**
- One held pose in the air. Every jump needs three: stretched on the way up, knees tucked at the top, legs reaching for the ground. Lowest score of all moves (64).
- A run that goes upright and never leaves the ground. Keep the lean, stretch the pushing leg, show both feet in the air.
- "Robotic" walk: the arms were locked out straight, the hand target was too far away. Measure the elbow: never fully straight. Let the hand ride on the shoulder.
- A knee that snaps straight in one frame. Measure the jerk of every joint, not only foot slide.
- A tail with one fixed curve, feet that never move in the stand, everything stops on the same frame. Root to tip each bone 2 to 4 frames later; hips stop first, then chest, head, hands, tail.
- Second form moves like the first. Give it its own stance and rhythm.
- A hand or weapon that crosses the face.
- Muzzles that nearly touch the floor when he holds the pistols in run and draw.
- A fall that looks frozen, a landing that recovers too fast, a transformation that goes flat after the burst.
- Two rounds of small fixes (`v14`, `v15`) left the animator at 70 and 71.

**What scored best**
- The transformation (80 to 83): tight ball, strike, wide open roar, bolts, slam. Big difference between the poses.
- Drawing the pistols (74 to 77): dip, reach, throw up, heavy drop, settle, second pistol a little later.

**From the start next time**
- Crossed weapons on the back: grab the outer one first and put it back last. Pull each along its own barrel until it is clear, then swing. Moving the bone to the hand at the grab frame must show a jump of 0.
- Test changes from move to move at every moment, not only the loops. A pop there came from the locked arm.
- Three clean check rounds do not mean it feels good. Look at dense frames from the side and from the game camera.

## Proven on the hellhound (2026-12-23)
The parts below were moved here from [[Creature Workflow]] unchanged, with all numbers. Everything is in `Swords And Magic\Models\Hellhound`.

### Bones (39)
| Group | Names |
|---|---|
| Body | Root, Hips, Spine1, Spine2, Chest, Neck1, Neck2, Head, Jaw |
| Face, L and R | Ear, Eye, Lid |
| Breathing, L and R | Rib |
| Front legs, L and R | FrontUpper, FrontLower, FrontPaw |
| Hind legs, L and R | HindUpper, HindLower, HindFoot, HindPaw |
| Tail | Tail1 to Tail8 |

Left and right bones end in L or R, such as `EarL`. L is the +X side. Root sits at 0,0,0. The armature is `HellhoundRig`, and clips are named `AN_Hellhound_<Clip>`.

### Weights
1. Blender's automatic (heat) weights, on a copy of the closed skin only.
2. Fur hanging over the front legs is moved to the Chest, so steps don't drag it.
3. Six smoothing passes. The face stays fully on Head.
4. The ribs take a soft patch on each flank.
5. Keep the 4 strongest bones per vertex, nothing on Root, total of 1.
6. Loose parts follow one bone: teeth and eyeballs Head, claws the paws, iris Eye, lid Lid.
7. Plain linear skinning, with Blender's "preserve volume" off.

### Clips (30 frames a second, all in place)
A pose is a small list of numbers: turns for the body bones, a target for each paw, jaw, ears, lids, look, breath. The legs reach their paw targets with two-bone IK. Every frame is keyed.

| Clip | Length | How |
|---|---|---|
| Idle | 4 s loop | Two breaths, a glance each way, ear flicks, three blinks (two close together), slow tail sway |
| Walk | 2 s loop, two strides | Each hind paw is followed by the front paw on the same side. Each paw is down 64% of the stride and moves back 3.0 studs. Hips sway, tail follows late, one blink |
| Run | 0.67 s loop | Gallop: hind paws, stretched flight, front paws, gathered flight. Paws are down 27% and move back 4.4 studs. Spine bends and stretches, ears back, tail streams |
| LieDown | 3 s once | Stand to crouch to sleep. Sniffs the spot, paws step one after another, head goes down last, eyes shut, a sigh |
| Sleep | 4 s loop | Spine turned in steps into a curl, tail round the other way, head on the tail, eyes shut, one slow deep breath, one ear twitch |
| WakeUp | 4.5 s once | Heavy blinks, head up, a yawn, uncurls, stands, shakes from head to tail |

- LieDown starts on Idle's first frame and ends on Sleep's. WakeUp starts on Sleep's first frame and ends on Idle's.
- **Matching speeds: Walk 4.7 studs a second, Run 25.0.** Formula: distance a paw moves back, divided by the time it is down.

### What version 5 changed
- **Breathing:** RibL and RibR push the flanks out and up, and a new Belly bone drops the belly, so 40 bones. Breath in, a longer breath out, a short rest. Asleep the body swells 0.85 studs wider and 0.45 higher; standing 0.39 and 0.30.
- **Sleep pose:** found by a search (`OPT=1`) that scores the gap from chin, jaw and cheek to the tail, the floor, and overlaps. `LEGS=1` does the same for the paws. The neck then corrects itself each frame so the head stays on the tail.
- **`CHECK=Run,Walk`** measures legs inside the torso, head contact, breath size, lowest point and tail thickness on every frame.
- **Results:** head pressed 0.03 to 0.09 studs into the tail on every frame. Hind legs: Walk 0.15 at most, Run 0.59 on 4 points in the groin fold, lying clips 0.28. Lowest skin point in the three lying clips is -0.13.
- **Sleep legs, sixth try (2026-12-23, waiting for rami's look):** forearms slope about 40 degrees down to paws lying flat, elbows about 3 studs up beside the shoulders, no sideways bend. The kneel for getting on and off works the same way.
- **Resting on the floor (2026-12-23, waiting for rami's look):** folded paws can touch the floor while the belly still hovers. He did, by 1.3 studs, and it only showed from a low side view. Measure the lowest skin point of every body part, not only of the whole model. Fix: lower the hips until the tail touches (0.45), refit the front legs, turn the hind knee out, and let the `Belly` bone sag the rest of the way (belly 0.21-0.25 up through the breath). In the kneel for riding only the `Belly` bone sags (belly 0.2-0.5 up, was 1.2-1.4), so the player's clips stay exactly the same; his chest still sits about 1.2 up between the front legs.
  - The fifth try had the forearm flat and in line with the paw. The angles looked perfect in numbers, but that is about 80 degrees from how the wrist was modeled, so the skin folded into itself. **Meet in the middle, and judge by close-ups of the wrist from the side, front and behind.**
  - **Helper bones `SoftPawL/R` and `SoftArmL/R`:** a skin that looks right on a standing leg stretches the paw on a folded one. These four bones carry only the difference. `P["soft"]` is 0 for the standing look and 1 for a folded leg, and the pose mixing blends it. The approved clips stayed the same to within 0.11 studs. The rig has 46 bones now.
  - Paws lift fast before they move (step height is the plain sine, not squared), and `claws_up` lifts a tilted paw until its claws clear the floor. That took sliding and claws under the floor to 0 in LieDown and WakeUp.
  - Earlier tries failed for reasons worth remembering:
  - Paws hidden in the chest fur: "they can colide with the furr but not so much".
  - Pose C, elbows out and paws turned in: first the skin stretched, because the shin did not turn with the paw. Then rami said "the front paws still bend and look weird", because the wrist was bent 46 degrees sideways. Skin stretch alone did not show that.
- **Judge a paw by the wrist angle, not only the stretch.** Sideways and twist should stay near 0, as when he stands. `PULL=Clip` prints both on every frame. Sideways at most: Sleep 3 degrees, LieDown 16, WakeUp 10, Mount and GetOff 3. Twist: 0 in LieDown and WakeUp, 6 in Sleep, 4 in Mount and GetOff.
- **`untwist()`** turns each front shin with its paw on every frame of the lying clips.
- **Steps between poses need the same care as the poses.** The old crouch folded his paws backwards under him while he stepped. The new crouch and step times came from a search that scores the wrists on every fifth frame.
- **Known limits:** Walk, Run and JumpStart dip the claws up to 0.45 studs under the floor (approved motion, left alone). A small dark patch shows in the elbow crook for a moment while he lies down and wakes up.
- The previous sleep is kept in `Models\Hellhound\Old_Sleep_Pose_C`.
- **`PAWS=Clip:from:to:step`** measures how deep each paw and shin sits in the fur. **`PULL=Clip`** measures reach, bone length and skin stretch at each joint. **`TIME=LieDown:0.26`** tries start times for the front paws.
- **Jump (approved by rami 2026-12-23, keep unchanged):** three clips. JumpStart 17 frames (the game lifts him from frame 11), JumpAir 24 (loops for any fall length), JumpLand 28 (first paw down on frame 3). From Run, start JumpStart at frame 5; back to Run, leave JumpLand at frame 6 and enter Run at frame 14 with a 4 frame blend. Details: `Jump\timing.json`.
- **HowlRoar (approved by rami 2026-12-23, keep unchanged; particles to be refined in Studio):** 138 frames, once. Head up, tail wags, three swells at frames 42, 63 and 84. Particles (sound-wave rings, ground dust) and their Roblox values: `Roar\Particles\ROBLOX_SPEC.md`. No sound yet.
- **Riding (2026-12-23, waiting for rami's look):** eight player clips: get on, ride idle, walk, run (leans forward as if hugging him), jump start, air and land, get off. The player is R6 and sits on the fur: no seat or saddle, not even a hidden part. In every riding clip the player's root stays at one spot, (0, 0.3, 10.9) from the hound's feet in Blender, so the game attaches him once and all movement is inside the clips. The hound kneels to let him on and off. Scripts: `ride_hellhound.py`, `r6_rig.py`; clips for Roblox: `Rider_Clips.luau` and `Rider_Animations\`.
  - Depth in the fur, worst frame: torso 0.34, hands 0.46, legs 0.44 studs. From Run into the jump the hands need a 4 frame blend in the game.
- **Petting (2026-12-23, waiting for rami):** the player pets his head, he wags his tail and licks. Uses a real tongue with two bones that slide. **Studio import must keep the position keys on `Tongue1` and `Tongue2`**, not only the turns, or the tongue won't come out.
- **Petting version 3 (2026-12-23):** he bows to the player, gets three strokes, lifts his head and licks twice; front paws step out into the bow and home again. A lifted paw may hang only about 20 degrees while the forearm is nearly level: 45 folded the wrist.
- **New mouth (2026-12-23, waiting for rami's look):** strong curved fangs that lock together, neat pointed teeth between them, dark lining, thicker tongue. 7 meshes now (new: `Hellhound_Upper`, `Hellhound_TongueOutline`), 46 bones with the four front leg helpers, 19,776 triangles.
  - The jaw picture has a **new layout**, so older jaw pictures do not fit. Its colours come from `Mouth\mouth_build.py`. `build_hellhound_v5.py` still makes the old jaw: don't use it for the mouth.
  - Fur under the chin was tried in three shapes and dropped: from the front it looked like hanging leaves.
- **Testing the viewer:** play a copy of the page frame by frame in a hidden browser and look at the film strip. A page in a hidden pane runs slowly, so its timing can't be trusted.

### Checks and pass values
| Check | Pass | Hellhound |
|---|---|---|
| Triangles, all meshes | 20,000 or less | 19,724 |
| Open and bad edges on the skin | 0 and 0 | 0 and 0 |
| Vertices the automatic weights missed | 0 | 0 |
| Most bones on one vertex | 4 | 4 |
| Paw misses its target | under 0.01 stud | 0.007 at worst (LieDown) |
| Loop and join gaps | 0 | 0 |
| Paw slip at the matching speed | 0 | 0 |
| All paws off the ground in the run | more than 0 frames | 4 of 18 |
| Lowest skin point, standing clips | above -0.1 stud | -0.08 (Walk) |
| Lowest skin point, sleeping | no limit set | -1.0, chest fur in the floor |
| Skin stretch | no limit set, look at the pictures | up to 3.1 times in the curl |
| Exports opened again in Blender | right bones, meshes, lengths | all 7 FBX files right |

Also look at: grey render, all sides and top, open mouth, eyes half and fully shut, and several frames of every clip from two or more angles.

### Export files and settings
- `Hellhound_v4_Rigged.blend`: everything, with all clips.
- `Hellhound_v4_Rigged.fbx`: model and bones, no animation.
- `Hellhound_v4_Animations\Hellhound_<Clip>.fbx`: one clip each.
- `Hellhound_v4_Rigged.glb`: all clips in one file, for the viewer.
- FBX settings: scale option "FBX Units Scale" (or it can import 100 times too big), Add Leaf Bones off, textures embedded, normal lit materials. For clips: Bake Animation on, All Actions off, NLA Strips off, Simplify 0.

### Viewer page
- [Hellhound model viewer]((private viewer link removed)rtifact/3G4u9TCsRpQkvRBefDtLfP), from `viewer\index.html`, `model.js` and `turn.png`. The rig script writes `model.js`.
- three.js plays the GLB. Buttons: each clip, slow motion, pause, camera views, open mouth, grey sculpt, light, outline, triangles, spin. The floor moves at the matching speed, so sliding paws would show.
- Test it on a local page first, then update the same page. Never make a second one.

### Not proven
- Everything in Studio: import, whether the custom normals survive, clip upload, particles.
- Phone speed and many hounds on screen.

