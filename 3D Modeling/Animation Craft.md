# Animation Craft

**Rule (rami, 2026-12-25, project rule 10):** all animations are made in Blender, then brought into Studio as clips. Code plays them; it does not make them. Chains and other hanging parts are rigged and animated in Blender too. Only effect motion (particles, tweens, camera shake) may run in code.

How to make the clips: [[Animation Workflow]]. Reference sheets: [[Animation Reference Sheet Template]].

General animation and movement craft. Research 2026-12-23. Weapon specifics are in [[Weapon Animations]], [[Scythes]], [[Hit Reactions]]; creature clips in [[Creature Workflow]].
Tags: [S#] source · [mine] suggestion.

## Attacks
- Three parts: **anticipation, hit, recovery**. [S1, S2]
- Anticipation sells power and warns the viewer. Test: cut just before the action, it should still be obvious what comes. [S1]
- Player moves: short wind-up so they feel responsive; show weight with a **longer recovery** instead. [S1]
- Enemy moves: a long, distinct wind-up, at least reaction time plus the dodge. Each attack must look different. [S1, S2]
- Swing: 4 to 8 frames. [S2]
- Freeze attacker and target a few frames on contact. [S2]
- In a combo, later hits can have a bit more wind-up. [S2]
- Time effects and code with animation events. [S2]

## Walk
- Key poses: **contact, down, pass, up**. Highest at up, drops into contact. [S3]
- Hips tilt and sway (a figure of eight seen from the front); chest turns against the hips; arms opposite to legs. [S3]
- Feet stay planted until they leave the ground; heel peels first. No slowing just before touchdown. [S3]
- Heavier and bigger = slower, longer wind-up. [S3]

## In Roblox (R6, made in Blender, per the rule above) [S4]
- R6 IK rig. Pose one contact frame, copy and **paste flipped** for the other half; make keys cyclic for a clean loop.
- Lean the torso forward and twist it; arm and leg opposite.
- R6 has no knees: weight comes from torso height, lean and twist. [mine]

## Second pass: frames and captions
Stills sampled plus captions; nothing was played through.
- **Walk pose order [S3]:** the video shows it on screen: contact, down, pass, up, contact.
- **Weight [S3]:** feet locked until they leave the ground (IK in 3D); feet keep their speed into touchdown, so remove the automatic ease-in; shift the centre of gravity forward for angry, back for proud.
- **Run vs walk [S3]:** in a run both feet leave the ground, strides are wider, the drop on the down pose is bigger, arms swing inward to balance.
- **R6 run recipe [S5]:** 40-frame loop at 60 fps timeline settings in the video's rig; torso leaning forward; down at 5, pass at 10, up at 15; paste flipped at 20 and the start pose again at 40; make the curves cyclic to remove the pause.
- **R6 walk recipe [S4]:** 60-frame loop; same copy and paste-flipped method; a small extra bounce by moving the up key.
- **On the R6 rig [S4, S5], stills:** legs and arms are whole blocks, so the pose reads from torso tilt and twist and from how far apart the blocks are. Push poses further than real life.
- **Anticipation [S1], stills:** examples are game characters holding a clearly readable wind-up pose (weapon drawn back, weight low) before the strike.

## Movement set to build later [mine]
| Clip | Note |
|---|---|
| Idle | 2 to 4 s breathing loop |
| Walk, run, sprint | match playback speed to move speed so feet don't slide (the hellhound method) |
| Jump start, air, land | start must not delay the jump; put weight in the landing |
| Dash | 1 to 2 frames in, hold one stretched pose, settle |
| Turn and stop | a short lean; optional |
| Weapon carried | one upper-body layer per weapon type over the same legs |

One set of legs shared by all weapons keeps the number of clips small.

## At scale
Clips play on each device and copies sync through Roblox; keep marker events client-side for looks, server decides damage. Not load tested.

## An attack read pose by pose [S1]
Stills one second apart of a slowed Smash Bros example: guard stance; weapon drawn back over the shoulder with the torso twisted away and weight low; that pose barely changes for several stills; then the strike, with a white smear arc and a dust puff at the feet. The footage is slowed, so it shows the order of poses, not real durations.

## Sources (S1, S3, S4, S5: stills and captions; S2: captions only)
- [S1] [Anticipation in games (New Frame Plus)](https://www.youtube.com/watch?v=28s1Hv3Zqlo)
- [S2] [How to improve attack animations](https://www.youtube.com/watch?v=aipti2jj6ek)
- [S3] [Animating legs, walk cycles and weight](https://www.youtube.com/watch?v=6lGPvMLE8Oo)
- [S4] [Smooth Roblox walk animation in Blender](https://www.youtube.com/watch?v=ap1xFKg_VTU)
- [S5] [Roblox run animation in Blender](https://www.youtube.com/watch?v=FoKSBfFGDBI)

Related: [[Weapon Animations]], [[Sprint and Dash]]

## Jump structure (research 2026-12-23)
Tags: [J#] source (list below) · [mine] suggestion, not tested in game.

**Air time with Roblox defaults [J1]** (check the game's own settings): JumpHeight 7.2 at gravity 196.2 gives about 0.27 s up and 0.27 s down, 0.54 s in all (JumpPower 50: 0.51 s). Height formula worked out by me. Every pose has to fit in that.

**Order [J2, J3]:** anticipation, take-off, rise, top (hang), fall, landing, recovery. Games often split it: take-off clip, air or fall loop, landing clip [J2].

**Keeping it instant [J2, J3]:** the character must leave the ground with no felt delay. Crouch 2 to 4 frames at most; delay is noticed past 4 to 6. Prince of Persia: The Lost Crown goes from run to take-off pose in 1 frame and is airborne by the 3rd [J2].

| Phase | Time from the button (s) | Pose (R6, seen from behind) [mine] | Flows into next |
|---|---|---|---|
| Take-off dip | 0 to 0.05, while already moving up | torso dips and leans forward, arms swung back | snap, no ease |
| Push-off stretch | 0.05 to 0.12 | torso tall, legs straight and trailing, arms driving up | legs start to separate |
| Rise | 0.12 to 0.22 | one leg forward and up, other back, one arm high, torso twisted a little | slows down |
| Top | 0.22 to 0.32 | hold the clearest pose, only a small drift | arms open out |
| Fall (loop) | 0.32 until ground | arms out to the sides, legs apart, slight forward lean, small flutter | hold as long as needed |
| Contact and squash (video check: hold the crouch longer, see below) | 0 to 0.07 after ground | torso low and forward, legs splayed, arms down | fastest change in the whole jump |
| Recover | 0.07 to 0.25 | rise to idle with a tiny overshoot | idle |

- Frame guides [J3]: whole arc 20 to 40 frames at 60 fps; top pose 2 to 4 frames; landing 4 to 8 frames, longer after a high fall. My landing times above are a bit longer so they read on R6.
- One strong held pose can carry the air time: Mario's first games used one frame, and in the SM64 footage from behind he holds one knee up and one fist high [J4].
- **R6 squash [mine]:** straight legs go through the floor if the torso just drops. Splay them: an angle a raises the feet by 2 x (1 - cos a) studs, so a 0.3 stud drop needs about 32 degrees, 0.5 needs about 41.
- **Weight [mine]:** it shows in the landing (depth and recovery time), arms arriving a few frames after the torso, and the head nodding late. Scale by fall height: small hop 0.15 s, normal 0.25 s, long fall 0.4 s. Never lock movement on normal jumps.

### Running jump [mine]
- Push off one leg: front knee-side leg swings up, back leg stays long behind. Mirror it to match the foot that was forward.
- From behind, forward and back leg swings are hard to see, so add a small sideways spread and a torso twist.
- Landing while moving: no full squash. Lead foot touches, torso dips for 0.1 s, go straight into the run's contact pose on the matching foot.
- Hang time in film-style jumps: the lead leg rises first and lands first while the back leg catches up [J5].

### With a scythe or other two-handed weapon [mine]
- Same take-off timing; never slow the jump for weight.
- Keep both hands and the grip angle from [[Scythes]]; arms do not flail.
- Rise: blade trails low. Top: blade floats up a little late. Fall: weapon held high and back, legs apart.
- Land: feet first, the blade and torso keep going down about 0.1 s more, then a slower recovery (0.3 to 0.4 s).

### Blending [mine, fade default from J6]
- Roblox fades a track over 0.1 s unless told otherwise [J6]. Suggested fades: into take-off 0.03 to 0.05, into fall 0.15, into landing 0.03, landing to walk or run 0.1 to 0.15.
- Start the fall loop when vertical speed turns downward, not on a timer, so ledges and high jumps work.
- Skip the landing squash if the player jumps again at once.

### At scale
Clips play on each device and Roblox copies them to others; no server code per frame. Not load tested.

### Jump sources
- [J1] [Humanoid docs](https://create.roblox.com/docs/reference/engine/classes/Humanoid/JumpPower)
- [J2] [Animotionx: jumps](https://www.animotionx.com/en/post/animation-gameplay-essentials-episode-3-5-jumps)
- [J3] [MoCap Online: platformer animation](https://mocaponline.com/blogs/mocap-news/platformer-animation-guide)
- [J4] [New Frame Plus: Mario's triple jump](https://www.youtube.com/watch?v=zCxpzIiUJIg) (stills only, not played through)
- [J5] [Animation Mentor: jump and land](https://www.animationmentor.com/blog/tutorial-animate-a-jump-and-land/) (page summary)
- [J6] [DevForum: jump animation transition](https://devforum.roblox.com/t/jump-animation-has-weird-transition/3480993)
- Not found: a source for jumping with a scythe or great weapon; that part is all mine.

## Idle, walk and run for our speeds (research 2026-12-23)
Walk 14 and run 24 studs/s, R6. Tags: [M#] source (below) · [mine] suggestion or my own arithmetic, not tested in game. General walk and run theory is in the sections above. Checked against video stills later: see Video check.

### Not sliding [mine]
- An R6 leg is 2 studs. Swung an angle a forward and back, a planted foot covers 4 x sin a studs: 2.8 at 45 degrees, 3.1 at 50.
- At 14 studs/s a true walk would need about 5 steps a second, so **both "walk" and run must be a jog or run with a moment in the air**. Cycle lengths slowed after the video check below; they assume the leg part also slides about 0.5 studs forward and back (planted travel about 3.8 studs).

| Clip | Full cycle (2 steps) | Leg swing | Each foot on ground | Ground covered per step |
|---|---|---|---|---|
| Walk (14) | 0.65 s | 45 degrees plus slide | 0.27 s | 4.5 studs |
| Run (24) | 0.72 s | 50 degrees plus slide | 0.16 s | 8.6 studs |

- While planted, the foot moves back at a steady speed: linear keys, no ease.
- Straight legs: at a 50 degree split the feet are 0.7 studs above where a vertical leg reaches (0.6 at 45). Lower the torso at least partly at contact or the runner floats; this works against the usual run bob, so test by eye.
- Play speed = real flat speed / speed the clip was made for (track:AdjustSpeed). Use the character's actual velocity, not WalkSpeed, so slows and walls match.
- Speeding a slow clip up too far looks frantic [M4]. Make each clip for its own speed.

### Key poses
Order for a run: contact, down, push, peak, then the other leg [M1]. One source counts a run at 16 frames a cycle and a walk at 24, with contact, down, passing, up [M2, M3].

| Run (24), time in the half cycle (old 0.5 s cycle: multiply times by 1.45) | Pose [mine] |
|---|---|
| 0 s contact | front leg out at 50, back leg behind, lean 20 to 25 degrees |
| 0.05 s down | lowest, torso dips about 0.3 studs, legs under the body |
| 0.13 s push | back leg long behind, torso rising |
| 0.18 s peak | highest, both feet off, widest split; 0.25 s is the other contact |

- Walk (14) [mine]: same order, lean 10 degrees, bob 0.15 studs, shorter air time, arms swing about half as far as the run.
- From behind [mine]: show it with torso twist (chest against the hips), arms moving a little out from the body, the up and down bob, and a slight side roll over the planted foot.
- Anime run option [mine]: deep lean with both arms held back. Clear from behind only if the arms sit slightly out.
- Weight [M2, M3]: the down pose is where it reads. Up stretches, down compresses.

### Idle
- Simple breathing loop 2 to 4 s; with weight shifts 8 to 12 s. About 15 to 20 breaths a minute calm, 25 to 30 in combat, very small movement. Combat idle: weight even, slight forward lean, one idle per weapon type [M5].
- R6 [mine]: 3.5 s loop, torso rises 0.08 studs with feet kept still, arms and head follow about 0.2 s late. Stand slightly side-on, one foot forward, so it is not a flat block from behind.

### With a scythe or big two-handed weapon [mine]
- Same leg clips and same speeds. One upper-body clip per weapon on a higher priority.
- **R6 catch:** the legs hang from the Torso, so a weapon clip that keys the RootJoint also moves the legs. Key only the arms, neck and weapon joint there; leave lean and bob to the leg clip. A side-on torso needs the hips keyed back the other way, or its own leg clips.
- Idle: resting hold from [[Weapon Holding]], breath slightly slower, the blade moving a touch after the body.
- Walk: both hands or shouldered, no arm swing, blade bobs a few frames late.
- Run: blade trailing low behind (already noted in [[Scythes]]), a bit more lean, blade lags on turns. Check it does not clip the legs at the back of the stride.

### Changes between clips [mine]
- Idle to walk or run: fade 0.1 to 0.15 s. Walk to run: 0.2 s, and start the new clip at the same point in the step so legs do not cross.
- Stop: fade to idle over 0.15 to 0.2 s with a small lean back.
- Sideways and backward movement was not researched: forward clips will slide there.

### At scale
Clips play on each device, no server work per frame. Not load tested.

### Movement sources
- [M1] [AnimSchool: run cycle key poses](https://blog.animschool.edu/2024/04/10/the-key-poses-of-a-run-cycle/)
- [M2] [Rusty Animator: run cycle](https://rustyanimator.com/run-cycle/)
- [M3] [Rusty Animator: walk cycle](https://rustyanimator.com/walk-cycle-animation/)
- [M4] [DevForum: animation speed and WalkSpeed](https://devforum.roblox.com/t/how-to-make-animation-consistent-with-walkspeed/2713407)
- [M5] [MoCap Online: idle animation](https://mocaponline.com/blogs/mocap-news/idle-animation-game-dev-guide)

## Video check (2026-12-23, stills, nothing played through; timings are rough)
**rami's reference [V1], the style to copy for movement:**
- Run: about 0.73 s for two steps, deep forward lean, big torso twist, arms swing wide and across the body, front leg far ahead, back leg kicked high, torso drops in the lunge and rises between. Keeps moving, no stiff holds.
- Walk: about 1 s a cycle, softer; back leg lifted into the torso like a bent knee, arms slightly out.
- The change from walk to run is an edit with a flash, so it shows nothing about blending.
- rami found our first set too fast and robotic.

**Moving R6 parts, not only rotating them** [V1, V2; DevForum V6]:
- Knee: slide the swinging or back leg up into the torso (try 0.5 to 1 stud [mine]).
- Longer stride: slide the leg forward or back at the hip (about 0.5 studs [mine]).
- Arms too: pull the shoulder forward or back with the twist. Small gaps are acceptable [V6].
- Do not slide the planted foot off its steady line, or it skates. A tutorial marks foot spots with small balls and onion skin to keep them put [V5].

**Other videos**
- R6 pack "Stylized Run 1" [V2]: about 0.67 s a cycle, raised leg lifted about a stud into the body.
- Realistic reference [V3]: walk about 1 s a cycle, run about 0.53 s. So stylized R6 runs are slower than real ones.
- Running jump with landing, Zelda [V4]: about 0.6 s in the air, arms spread to the sides at the top with one knee up, deep forward crouch for about 0.3 s, standing about 0.5 s after touching down. Longer than my 0.25 s: try 0.35 to 0.45 s, still without locking movement [mine].
- R6 scythe showcase [V7]: blade hangs low beside or behind, or the shaft lies level behind the shoulders; idle poses barely move. Scythe running and jumping still not confirmed.
- Mario jump [J4]: one held pose, knee up and fist high.
- A Genshin run reference [V8] was too small in frame to read anything.

**For flow [mine]:** torso, arms and legs reach their extremes a few frames apart; curved easing on body and arms (planted foot stays linear); 0.2 s walk to run fade at the same point in the step.

- [V1] [rami's video: R6 walk and run](https://www.youtube.com/shorts/vY73yuLhfPM)
- [V2] [Roblox movement animation pack](https://www.youtube.com/watch?v=MyzUS6Kwnh0)
- [V3] [Walk, jog, run at different speeds](https://www.youtube.com/watch?v=HRdB5wS4Of8)
- [V4] [Zelda TOTK jump in motion](https://www.youtube.com/watch?v=c72J0VzITZ4)
- [V5] [Moon Animator legs tutorial](https://www.youtube.com/watch?v=PjrUlyRiP-M)
- [V6] [DevForum: positioning R6 limbs](https://devforum.roblox.com/t/advice-for-positoning-r6-limbs-while-animating/1533251)
- [V7] [R6 scythe animations](https://www.youtube.com/watch?v=CeVg1pg7S2E)
- [V8] [Genshin run reference](https://www.youtube.com/watch?v=F3WiI6Id_8w)

## rami's jump references (2026-12-23): the jump style to copy
Stills 0.07 s apart, nothing played through. Both are R6 standing jumps [V9, V10].

| Phase | What the body does | Time in [V9] |
|---|---|---|
| Wind-up | deep crouch, torso well forward, both arms swept back, legs bent by moving the parts | about 0.25 s or more |
| Push-off | snap upright, arms throw forward then straight up overhead | about 0.1 s |
| Rise and top | arms stay high, slight back arch, legs bent back and staggered, never straight together | air about 0.65 s in all |
| Fall | arms start forward and down, legs reach under | last 0.15 s of air |
| Landing | deep crouch again, torso forward, head tips after it, arms swing back | low by 0.1 s |
| Recover | rise smoothly, arms settle last | standing by about 0.65 s |

- [V10] "Noob vs Pro": the "stiff" version keeps the torso upright and legs straight; the "pro" version adds a big crouch, legs split on the way up (one forward, one back), a knee tucked at the top, arms overhead, arms out to the sides into the landing. The clip looks slowed, so no times taken from it.
- Neither shows a walk or run, so joining them is **[mine]**: from a run, take off from whichever foot is forward and keep that leg forward in the air; land with that foot first, shorter crouch (about 0.15 s), and restart the run on that foot with a 0.1 s fade. From idle use the full crouch landing.
- Conflict: the references wind up for 0.25 s or more before leaving the ground, which delays a player's jump. [mine] Leave at once, show a 0.08 s dip while already rising, and keep the big crouch for the landing. To copy the full wind-up, the jump itself must be delayed: rami's choice.

- [V9] [ROBLOX R6 jump animation](https://www.youtube.com/watch?v=RJ7pxvgyctM)
- [V10] [Noob vs Pro, Blender jumping animation](https://www.youtube.com/shorts/-OA9xqMs7J8)


- Choice (rami, "do it", 2026-12-23, read as taking the suggestion): jump at once with a small dip; big crouch on landing.

## rami's approved pace (2026-12-23)
65% of the first set rebuilt after V1. This is the normal speed for every weapon set (preview Pace 100%).

| Clip | Full cycle |
|---|---|
| Walk | 1.54 s |
| Run | 1.11 s |
| Idle | 8.46 s |
| Fall loop | 2.3 s |
| Jump | about 0.83 s in the air; landing 0.65 s standing, cut short when moving |

- rami also asked for lower movement speeds: walk 7, run 16 studs/s (the plan approved on 2026-12-23, now in the test place). Exact planting was dropped later: it made legs slide instead of rotate (rami), so legs swing widely and feet slip a little.

## Falling (research 2026-12-23)
Stills only for videos. [F#] sources below, [mine] suggestions, nothing tested in game.

### What good falls show
- R6 game fall [F1]: arms held out sideways and a little up, one knee lifted (leg moved up), the other leg hanging, torso slightly forward. Close to one held pose with a gentle drift. Its landing is a wide crouch, arms spread, held a moment.
- Very long fall, skydive style [F2]: the body loses the upright shape, rolls and lies flat or back-down, arms and legs trail and drift apart, speed streaks around it.
- Split it in clips [F3, F4]: a short fall start, a looping fall, then the landing. One DevForum setup changes to a flatter fall after 2 s.
- Walking off a ledge goes straight to the fall, not through the jump [F3].
- Fall to landing blends in 1 or 2 frames, and the landing clip starts on the impact pose [F3]. Recovery can be cancelled by moving or another action [F3].

### Plan for our game [mine]
| Stage | When | Pose and motion | Fade in |
|---|---|---|---|
| Fall | falling for 0.1 s (skips tiny steps) | arms out and slightly up, one knee up, lean 10 degrees; 1 s loop, arms and legs drift a few degrees, out of step | 0.2 s |
| Long fall | after about 1.2 s | arms higher and trailing, legs further apart, faster flutter, more lean | 0.3 s |
| Soft landing | dropped up to 10 studs from the highest point | the jump landing crouch | 0.03 s |
| Hard landing | 10 to 30 studs | deeper and wider crouch, one hand toward the ground, about 0.6 s | 0.03 s |
| Roll or slam | over 30 studs | moving forward: roll into the run; standing: slam crouch | 0.03 s |

- **Pick the landing by drop height, not speed.** A normal jump already lands at about 53 studs a second (JumpHeight 7.2), so the example "over 45" speed rule on the forum [F5] would fire on every jump. That page also suggests a distance over 10 studs.
- With a scythe: keep the grip, blade trails up and behind the faller, lands last and dips.
- Stop the fall loop on landing, climbing, swimming and death, or it can stick [F6].
- Whether a hard landing slows the player for a moment is a game feel choice for rami. Fall damage, if wanted, is decided by the server.

### At scale
Clips play on each device; no server work per frame. Not load tested.

- [F1] [R6 falling animation](https://www.youtube.com/watch?v=Jds-HefHZSQ)
- [F2] [TikTok: Falling, 3D space scene](https://www.tiktok.com/@madness_lab/video/6981202704202845445)
- [F3] [Airshot Studios: breaking down a jump](https://www.airshot.studio/blog/breaking-down-a-jump)
- [F4] [DevForum: three-part fall](https://devforum.roblox.com/t/replace-the-default-fall-animation-with-a-new-fall-animation-consisting-of-three-consecutive-animations/2828013)
- [F5] [DevForum: landing roll](https://devforum.roblox.com/t/what-is-this-landing-roll-thingy-in-asyms/4678502)
- [F6] [DevForum: fall animation stuck after landing](https://devforum.roblox.com/t/falling-animation-playing-after-landing/3130925)

