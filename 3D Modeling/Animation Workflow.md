# Animation Workflow

**Rule (rami, 2026-12-24):** all animations are made in Blender, then brought into Studio as clips. Code plays them; it does not make them. Chains and other hanging parts are rigged and animated in Blender too. Only effect motion (particles, tweens, camera shake) may run in code.

**Ponytail:** the simplest way that fully delivers what rami asked for, at the quality, look and depth rami asked for.

The steps for making any movement or attack animation, for any character, weapon or creature. Part of [[3D Modeling]].
**Read first:** Game Style and [[Animation Craft]].

A full move uses the combined prompt in [[Move Workflow]]. This note's sheet is only for an animation on its own. For a weapon, also [[Weapon Holding]] and [[Weapon Animations]]. For a creature, [[Creature Workflow]].

## Steps
1. **Look at the style.** Read Game Style. The look is stylized anime 3D, and the hellhound v4 is the standard.
2. **Describe the move.** rami says what the move does, what starts it and how it ends.
3. **Get a reference sheet.** Write rami a prompt from [[Animation Reference Sheet Template]]. rami generates the image, picks the favourite and sends it back, or sends a video. The animation is planned from that picture, not from the text alone. Keep the prompt with the character's or weapon's notes.
4. **Explain before building.** Planning and the preview page come first: in plain words, what the move looks like, how it is built, and how it holds up at 100,000+ players (see step 10). Show the preview to rami and **wait for rami's yes**. Only after that does any building in Studio start (project rule 2).
5. **Set the pace.** Use the approved pace of 65% for the real set. The preview runs at 100%, so rami can judge the look at full speed ([[Animation Craft]]).
6. **Move the whole body.** The legs, torso, arms, head and any weapon move together. Never animate only the weapon. For a weapon, the legs stay on the shared step cycle and the weapon is one upper-body layer per weapon type over them ([[Animation Craft]], R6 catch).
7. **Shape the move.** Low wind-up, fast strike, slow settle. Each attack's end pose is the next attack's start pose, so attacks flow into each other.
8. **Keep feet and speed in step.** Play speed = real speed / the speed the clip was made for, using the character's actual velocity. The feet follow rami's latest choice: legs swing wide and feet may slip a little. See the conflict note below.
9. **Check for clipping.** No body part or weapon goes through another, in every clip, from front, side and back.
10. **Check at scale.** The server decides damage and sends one small event per attack. Clips play on each device, with no server work per frame. Confirm it holds at 100,000+ players.
11. **Bring into Studio as real objects.** Every animation is made in Blender first, then brought in as a clip (rami, 2026-12-24). Animations, rigs and weapons exist in the Explorer. Code may find, play or move them, but must not create them with Instance.new ([[VFX Workflow]] step 12).
12. **Test.** Check the move in stills and in play, on desktop and on a phone. Check the speed and the feet by eye.
13. **Update the notes.** Mark the clip's state in its note and in [[Animation Craft]], and update [[Weapon Workflow]] if a weapon changed.

## Rules from our decisions
- Each attack decides its own hit strength and reaction ([[Hit Reactions]]).
- Characters are always R6 (project notes).
- Jump: leave at once with a small dip; the big crouch is for the landing ([[Animation Craft]]). rami's reference winds up longer, which is rami's call.

## Conflicts found (for rami)
1. **Speeds.** The research notes used walk 14 and run 24 studs a second. The plan rami approved is walk 7 and run 16, now in the test place. This note uses those numbers.
2. **Feet.** The brief says the feet don't slide. rami later dropped exact planting, because it made the legs slide instead of rotate. This note follows rami's latest choice: legs swing wide and feet may slip a little. Please confirm.
3. **Jump wind-up.** rami's reference winds up for about 0.25 s or more. The agreed choice is to jump at once. The "low wind-up" rule is for attacks.

## Sources behind the steps
- Style: Game Style. Animation craft and pace: [[Animation Craft]].
- Reference sheets: [[Animation Reference Sheet Template]], and the VFX example in [[VFX Workflow]].
- Weapons: [[Weapon Workflow]], [[Weapon Holding]], [[Weapon Animations]].

## Weight and emotion (rami, 2026-12-24)
rami's feedback: the animations "dont have emotions and wheight in them". Attacks need both.

Our method for weight, emotion and background effects. It is still being tried on the scythe's hit 4; nothing is approved as final yet.
- **Weight:** a slower wind-up, then a very fast cut, and a tiny freeze when the hit lands. His hips, chest and shoulders pull the scythe, and it drags him a little after the swing. A small camera shake, stronger on hit 4.
- **Emotion:** angrier poses, with head down, staring at the target, chest forward and legs wide. His face changes during the hits: gritted teeth, then a shout on hit 4. He breathes heavily for a moment after the last hit.
- **Background effects:** speed lines and a gust of wind with each swing. Dust and small stones from his feet. Dark smoke and crimson embers float around him during the combo. On hit 4 the screen darkens for a split second, with a crimson flash and a shockwave ring.
- **Where it lives:** the poses are made in Blender ([[Animation Workflow]]), and the effects are real objects in Studio ([[VFX Workflow]]). Camera, screen and face changes run only on each player's own device. Nearby players see fewer particles. The server sends no extra messages, so it holds at 100,000+ players.
