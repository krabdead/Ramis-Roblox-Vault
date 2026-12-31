# Scythes

Scythe attacks and movement. Part of [[Weapon Animations]].

The first scythe is the crimson skull scythe (see [[Weapon Workflow]]).

## Rules
- **Resting:** diagonally on the back, upside down, blade at the bottom, handle up at the shoulder. Draw from there into both hands (rami).
- **The scythe is TWO-HANDED** (rami). Both hands stay on when he holds it (idle, end of the draw). Attacks may be one-handed (rami, 2026-12-23), but **M1 hits 1 and 2 are two-handed** (rami, later the same day). Hits 3 and 4 and M2 are two-handed too, with the same hold (hit 4 and M2: the coordinator's pick, rami has not judged it yet). In M2 the left hand lets go before the kick and takes hold again after the catch. When a hand has to move along the handle, let it go for two frames and take hold again; sliding it cuts the handle through the arm. Before the kick he stands up straight early, so the end of the handle passes in front of his chest.
- **The whole body moves in sync with the scythe** (rami, 2026-12-23): hips, chest, arm and scythe turn together, smoothly. The scythe never goes through him.
- Suggestion: the left hand leads and carries the scythe joint.
- **Move list (rami, 2026-12-24):** 1 Crossing Death (Z, no key set yet). 2 Soul Chain (chain fan). 3 Death Bringer (teleports to the cursor, multi-slashes, souls slash too). Ultimate: Legion of the Damned (area). Plans: [[Scythe Special Move 1 Plan]], [[Scythe Special Move 2 Plan]], [[Scythe Death Bringer Plan]], [[Scythe Ultimate Plan]].
- **Second move: Soul Chain**, design only (rami, 2026-12-24). The chain hooks only the first enemy it touches, then yanks them in for one slash. Plan: [[Scythe Special Move 2 Plan]].
- **First move: Crossing Death**, no key set yet (rami, 2026-12-23). Work on it starts after rami approves the current scythe work. Plan: [[Scythe Special Move 1 Plan]]. Weapon moves and magic moves never share a key (rami, 2026-12-23). Light Beam stays on Z.

## Picked by rami
- Hold and idle: in front of the body on a diagonal, left hand high, right hand at the hip, calm, no spin.
- On the back: diagonal, upside down, handle up at the left shoulder.
- Draw: one turn over the head and round to the front. He keeps facing the same way. Put away is the draw backwards.
- Clips and values: [[Weapon Workflow]]
- Look of the attacks: the [reference video](https://www.youtube.com/watch?v=Hxu5-eO91kc), 12.5 to 16.5 s.

### Move set picked by rami (2026-12-23)
Built on the private 3D page, waiting for rami's review. Not in Studio.
- **M1, 4 hits:** 1 wide slash, his left to his right. 2 diagonal slash back, high right to low left. 3 vault on the planted scythe, a flip, then a full spin with the scythe. 4 over the head and into the ground: flash, cracks, rubble, the blade stays stuck a moment.
- **M2, kick throw:** he kicks the stuck scythe, it flies out as a spinning wheel that tears the ground, comes back, he catches it and ends with a wide slash. Works after M1 hit 4, or alone with a short plant first.
- The enemy is hit on the way out, carried on the way back and knocked away by the last slash.

| Clip (30 fps) | Frames | Steps forward | Hit frame, reaction, push in studs, pause in frames |
|---|---|---|---|
| M1_1 | 13 | 1 | 9.5, HitRight, 1, 1 |
| M1_2 | 13 | 1 | 8.75, HitLeft, 3.5, 1 |
| M1_3 | 33 | 3.5 | 28.25, HitStagger, 1.5, 3 |
| M1_4 | 23 | 0 | 14, HitKnockdown, .5, 4 |
| M1_End | 25 | 0 | back to the ready pose |
| M2_Plant | 13 | 0 | 10, HitFront, .5, 3 |
| M2_Kick | 74 | 0 | 16 HitLaunched 3.5, 32 HitCarried -3.5, 47 HitKnockdown 3 |

They start 9 studs apart. The values live in `Models/Scythe/Attacks.json` and `Enemy.json`, written by `anim_attacks.py` and `anim_enemy.py`.

### How the attacks are made to move as one
- The scythe's direction is keyed as seen from the chest, so turning the body turns the scythe.
- **Two hands in a slash:** right hand at -4.1, left hand at -2.9, in front of the chest. R6 arms cannot bend, so both reach only while the handle points past his left shoulder (about 68 degrees from straight ahead of his chest). Keep that angle fixed and let the chest turn the scythe. With the handle straight ahead of the chest his hands end up in his face.
- **Lean toward the opponent** (rami): the whole body leans about 26 to 30 degrees at the enemy as the blade lands, whichever way the chest is turned, with a long front step. A little back first in the wind-up. Before, he leaned away.
- When a hand lets go, blend the arm around the shoulder joint, or it comes off the body for a frame.
- **No delay** (rami, 2026-12-23: "make the animations sync together i feel like there is a delay"). One hit ends while body and scythe still move, and that motion is the wind-up of the next hit. No held pose between hits. In the hit pause only the attacker stops, the enemy reacts at once, on the frame the blade touches. Effects are drawn once while the page loads; before that the first slam froze it for almost a second (in Studio: preload them).
- **Hand and angle are locked** (rami: hits 2 to 4 did not hold well, both the hand position and the angle; hit 1 is the reference). The hand stays at one spot near the end of the handle (-4.1). The angle between arm and handle aims for 40 degrees, and the arm turns with the handle, as if the scythe were fixed to his hand. A hand that slides, or a scythe that rolls in the hand, looks wrong even when nothing overlaps.
- **Rotate the scythe, not only the body** (rami on hit 2: "remember you can also rotate the scythe"). After hit 1 the scythe goes up nearly upright over his shoulder and rolls about 160 degrees in his hands on the way, so the blade points at the enemy, while his chest already turns back to the enemy. Then it chops down on a slant. Both hands stay at the same spots on the handle. Don't leave him standing with his back turned while the scythe goes up.
- **Vault (hit 3):** the skull is planted beside the enemy and he swings around the handle like a gymnast around a bar. His whole body turns around the handle itself, so both hands keep the same hold through the flip. Don't flip him over a hand while the scythe stands still: the wrist folds and the hold looks weird. Then he turns to pull it out and spins into the slash with the same grip. Don't let him stand still before or after the flip.
- The body turns about 115 degrees, the scythe about 200.
- The right hand holds close to the end of the handle. Holding it in the middle put the handle through his body.
- Body and scythe reach the wind-up and the end of the swing on the same frame.
- The feet step with each turn and the free left arm swings against it.
- The end of one hit is the wind-up of the next.
- Check every frame with points along the whole handle, down to the spike. Leaving out the last stud hid the worst overlap.

## Attacks (first research: five-hit combo)
Research suggestions only. Nothing here is tested or picked by rami. Full tables: (private viewer link removed)rtifact/NTMyfe75NRdy2Z4T6udgXb

### Combo (wind-up / swing / recovery in seconds)
1. Flat sweep: .12 / .10 / .20
2. Rising backhand: .10 / .10 / .20
3. Hook and yank: .18 / .12 / .22
4. Full spin: .15 / .25 / .20
5. Jump overhead slam: .30 / .12 / .45

### Later
Charged reap, sprint slide sweep, air hits and dive slam, blade throw, dash and return.

## Combat rules (rami, 2026-12-23)
- **M1 is not a true combo.** Hits 1 to 3 connect, then a gap before hit 4 lets the enemy act (block, dash away or hit back). Hit 4 is the strongest, so it has to be earned.
- **M2 is a heavy attack that breaks blocks.** There is no blocking in the game for now.
- **For now (rami, "yes thats good for now"):** normal NPCs take the full M1 combo, while players and bosses get the escape before hit 4. M2 escapable or not is still open.

## Combat strings (round 2, for rami to choose)
Research only, nothing tested in Studio. Each string has 4 hits. Every hit's end pose is the next hit's start pose. Hits 1 to 3 differ from each other. Hit 4 is the finisher.
- **String A, Cross Cut:** Crescent Slice, Backhand Diagonal, Blade Thrust, Overhead Chop (finisher). Wide and easy to learn.
- **String B, Chain Pull:** Chain Lash, Shaft Strike, Drag Scoop, Soul Rise (finisher lifts the target). Whippy and flashy.
- **String C, Spike Crescent:** Crescent Slice, Shaft Strike, Drag Scoop, Ground Spike (finisher drives the blade into the ground). Low and heavy.
- Times are wind-up / hit / recovery in seconds, starting values to test: Crescent 0.10/0.08/0.12, Backhand 0.08/0.08/0.12, Thrust 0.07/0.06/0.09, Overhead 0.25/0.10/0.25, Chain Lash 0.10/0.08/0.12, Shaft Strike 0.06/0.06/0.10, Drag Scoop 0.08/0.08/0.12, Soul Rise 0.12/0.10/0.28, Ground Spike 0.14/0.08/0.28.
- [source] Anticipation of about one frame works, and longer wind-ups feel slow. [GDQuest](https://www.gdquest.com/library/juicy_attack). Light hits: 0.06 to 0.12 s wind-up.
- Full pose table and the research file are in the project folder: scythe-combat-research.md.

## M2 options (older ideas, rami picked the kick throw above)
- **Throws:** Spinning Boomerang (returns after about 1.2 s), Chain Throw (pulls the target in), Stick-and-Pull (plants the blade, then pulls back).
- **Grabs:** Chain Yank (drags the target in, then a shaft strike), Shoulder Toss (hooks and throws the target down), Shaft Pin (holds the target about 1.5 s).
- Grabs move the target through the server, not an arm pose. Each M2 needs a dodge window.

**Open question for rami:** whether bosses use the same strings.

## Movement
Research suggestions only, untested.

### Idle options
- Reaper guard (recommended): side-on, blade high behind the shoulder, over the head
- Low guard: blade low behind
- Shoulder rest
- Planted
- Spin flourish

### Movement
- Run: deep lean, blade trailing
- Dash: 4 pose sets, the scythe lags, red afterimage
- Jump: take-off, air, landing
- Landing: sparks from the tip
- Draw: spins off the back

### First set (11 clips)
Draw, combat idle, run, 3 jump clips, 5 hits.

## References
- [Scythe pack move list](https://builtbybit.com/resources/scythe-wielder-r15-animations.129630/)
- [Warframe scythe combos](https://wiki.warframe.com/w/Reaping_Spiral)
- [FFXIV Reaper](https://na.finalfantasyxiv.com/jobguide/reaper/)
- [War scythe: cuts on the inner edge](https://en.wikipedia.org/wiki/War_scythe)
- Videos not watched yet: [R6 pack](https://www.youtube.com/watch?v=CeVg1pg7S2E), [2](https://www.youtube.com/embed/hK2snUnqwY8), [3](https://www.youtube-nocookie.com/embed/rupGIMqMaNY), [4](https://www.youtube.com/watch?v=GOU43KHESBQ)

Hits and reactions for each scythe move: [[Hit Reactions]]. Animation prompt for special move 1: [[Scythe Special Move 1 Animation Prompt]]. M1 and M2 combined prompt (poses and effects in one picture): [[Scythe M1 and M2 Combined Prompt]]. Enemy hit sheets for M1 and M2: [[Scythe M1 and M2 Enemy Hit Prompts]]. The older separate animation prompts: [[Scythe M1 and M2 Animation Prompt]]. M1 and M2 effects: [[Scythe M1 and M2 Prompt]]. How the scythe is held: [[Weapon Holding]].

Related: [[Weapon Animations]]

## Professional standard, hit 1 first (2026-12-23)
rami asked for polished animations and grips. Hit 1 was redone first, on the page as "New hit 1". Waiting for rami's yes before the ready pose, draw, put away, hits 2 to 4 and M2 follow. Built by `Models/Scythe/anim_pro.py`.
- **Grip:** both hands stay on the two hand wraps, 3 studs apart (it was 1.2). Each arm keeps its exact length, so nothing floats or slides.
- **The arms alone turn little:** with hands that wide an R6 shaft can only swing about 20 degrees either way from the chest line before it cuts his chest. The chest turn has to carry the strike.
- **Timing (30 fps):** coil to frame 5, strike 5.5 to 10, contact 7.5, held pose 10 to 15, settle to 28. Same shape as rami's reference combo: low coil, 2 to 3 frame strike, about 8 frames of hold.
- **Stance:** long lunge, both feet locked during the hold. The rear foot is pulled in just after the front foot lands.
- **Hand path:** solve the hand positions over the whole move at once. Choosing them frame by frame made the hands flip sides in one frame.
- **Known:** one spike on the handle still presses up to .2 into his chest in the coil and the hold.

### Hits 2 to 4 and M2, with the whole body (updated 2026-12-24)
rami: "the character also needs movement thats the point". On the page, awaiting rami. Source: `Models/Scythe/anim_pro.py`.
- **M1 is one 87-frame string** (30 fps), so there is no gap: hit 1 0-12, hit 2 12-32, hit 3 32-71, hit 4 71-87. Forward travel 3.4, 4.4, 5.5 and 3 studs.
- **Hit 1:** rami asked for the same body movement here too ("also hit 1"). Deep coil on the back foot, a low leap, the same slash, a deep lunge (torso leans about 40 degrees). Slash and grip are the ones rami approved.
- **Switch the main hand before a slash from the other side** (rami's rule). The scythe spins round one hand, that hand slides to the top wrap, the other takes the lower one. **Hit 2:** leap, 1.5 turns round the right hand, cut from high right to low left with the right hand on top. **Hit 3:** a hop with the spin back, spike in the ground, vault, low spinning cut.
- **Hit 4:** hit 3's spin carries on the same way into one more full turn in the leap while the scythe climbs, then the slam. The old version turned the body back first, and that read as a delay.
- **Never reverse the turn between two hits.** Keep the body going the way the last swing went.
- **M2:** leaping slam, spinning jump kick, dash, leap to catch, low last slash (5.5 studs).
- Arms move out from the shoulder by up to .35 studs, .7 at the top of hit 4, so the handle clears his chest.
- **Limits:** contact left: about .3 studs into the left arm at the stab of hit 3, nothing in the chest any more, and up to .5 into a leg for a frame in the leaps of hits 2 and 3 and at the M2 toss. Not in Studio.
- **Measuring:** count contact from where the hand really is. During a hand switch the hand slides, and measuring from the fixed wrap counted the grip itself as contact.
- **Draw and put away (2026-12-24):** he never turns. He crouches while reaching back, hops as the scythe comes over, and lands in his stance as the right hand grabs on. Put away is the same clip backwards. Source: `anim_scythe.py`.

### Skull (2026-12-24)
rami wanted the skull "in the opposite direction it was before, like flip it": exactly 180 degrees about the shaft, facing the enemy in the ready pose. One setting, `TURN` in `build_scythe.py`. The chain hangs from the corner of its jaw.

### Slash and aura on the page (updated 2026-12-24)
Built from [[Slash VFX]] and [[Weapon VFX]], awaiting rami. rami refused the first set: many separate pieces were "all over the place", and the aura looked "made out of slashes". Rule: one clean shape, on the real path of the blade.
- **Slash:** a crescent (SlashCrescent) on the real path of the blade's tip, over a flat path of the blade (SlashPath). It lives .3 s. A little SlashSmoke and Specks when the cut is through; one star on the enemy.
- **Aura:** two shells grown from the scythe's own shape (AuraDark, AuraGlow), a little AuraMist and Specks. Only while attacking: climbs in the wind-up, full during the cut, fades after.
- **For Studio (rule 9):** the crescent and path become Trails, the shells two copies of the scythe mesh, the rest ParticleEmitters. All of them real objects.

## Combat videos (research 2026-12-23, stills only)
Tags: [C#] source below · [mine] suggestion, not tested in game.

**Scythe test combo [C1]** (Roblox, R6-style blocky figure, stills 0.2 s apart):
- Footwork: a short step forward, then the attacker drops low into a crouch before most swings and recovers by stepping back or turning. Travel per attack is small, about the length of one foot.
- Torso and hips: a strong turn into each swing (the blade side leads); the chest opposes the hips on the follow-through.
- Hands: both hands stay on the shaft, close together, through the swing; the shaft angle changes but the grip does not.
- Blade at the hit: the blade is near horizontal and angled, and the hit is with the curve, not the point.
- Timing: wind-up is about 0.5 s, the strike about 0.2 s, then a slow settle of about 0.4 s. Each attack is a new pose, so the chain reads.
- Flow: one attack ends in a low pose that becomes the next wind-up.

**nGpFa9dzpcU, "Scythe combo" (Hexal)** [C2]: stick-figure animation with heavy motion-smear and black-and-red flash frames. It shows a scythe combo with a big overhead arc, a low sweep, a ground slam with a crater, and a final slash with a white streak. Its poses are readable but the look is stylised, so only the flow and shape are useful, not the exact frames.

**Effects seen** [C1, C2]: a red or white arc trail behind the blade, dust and blood-like splatter at the ground, and a black smear at the hit.

**What R6 can copy [mine]:**
- Crouch and turn on the legs by moving the parts (see the knee note above) and rotating the torso; hands held together on the shaft.
- Do the wind-up low, the strike fast, and the settle slow, as in the test combo.
- Use the blade trail only as an effect; the R6 rig stays simple.

Sources
- [C1] [Scythe test combo (DiamondSlice)](https://www.youtube.com/watch?v=rZgTXTa-W2c)
- [C2] [Scythe combo (Hexal)](https://www.youtube.com/watch?v=nGpFa9dzpcU)

Dash animation research (8 directions, scythe rules apply): [[Dash Animations]].
