# Lightning Fusillade

Lightning Fusillade is a move of the [[Lightning Pistols]] (pistol form), so a player can use it without the [[Lightning Werewolf]]. Steps from [[Move Workflow]], layout from Combined Move Prompt Template.

**rami, 2026-12-29:** players play as the werewolf "for now". Lightning Fusillade is a pistol move and is made **before** the M1. Blast design from https://www.youtube.com/watch?v=Vf87n-p-q2k (screenshot sent by rami), in lightning. "its bigger in the beast form". "you can get the pistols with out the beast".

One move, one timing, one set of effects, scaled by who uses it: player 1x, werewolf 2x, charged werewolf 3x (charged being biggest is Claude's assumption, rami asked to confirm; sizes are suggestions). Player and werewolf each need their own animation. How players get the pistols or the werewolf is a separate system.

Name: **Lightning Fusillade**, picked by rami on 2026-12-29.

**Lightning Fusillade (M2 for now). Status: the wolf's version (version 5, both forms) is animated in Blender and shown on the test page. rami has not said yet that it feels right. Nothing is in Studio.**
**Needs the pistols already in hand** (rami, 2026-12-29: "i want the move to be used when pistols are already out"). This counts for the player version too: no draw inside the move.
The player's own animation and the M1 wait until rami asks. The two werewolf picture prompts (Sheets 2 and 3) are not needed any more.
M1 Savage Pack (werewolf: right claw, left claw, rear back, bite): suggested, not confirmed.

## Approved sheet (the player version, used for the wolf too)

## Design plan (the wolf's beats are built; the hit numbers are suggestions, not tested)
rami, 2026-12-30: "no final beam they end togther make them fire a lot fast and like in waves", like the video from 0:08 to 0:12; "make it 2 times bigger the wall"; "keep the length like this for now".

**Beats of the wolf's version, both forms the same (built, measured at 30 pictures a second). Use these for the music:**
| Start | End | Beat | What happens |
|---|---|---|---|
| 0.00 | 0.20 | lift | pistols go up |
| 0.20 | 0.30 | stamp | feet slam down wide |
| 0.37 | 0.90 | charge | growl, light is pulled in, picture gets darker. This is the warning |
| 0.90 | 1.03 | hush | everything holds still |
| 1.03 | 3.47 | waves | roar, then fast waves of big beams, about 6 a second rising to about 8 |
| 3.47 | 5.07 | swell | beams grow until they nearly touch, about 11 waves a second |
| 5.07 | 5.20 | last wave | the whole wall fires at once, then all beams stop together |
| 5.20 | 5.30 | HIT | one hard hit on the target, short freeze. The one big accent |
| 5.30 | 7.03 | cool down | dust, smoke, he sags, two steps back to his place |
| **6.00** | | **control back** | the player may move again |

- Wall of light spots: 5 across, 4 high. Middle to middle, normal wolf: 20.8 studs wide, 17.4 high. Charged wolf: 25.6 wide, 21.3 high.
- **Hit area must match the wall, not a narrow cone:** a box as wide as the wall, from the floor up. In front of the shooter's own eyes the beams run together on the target.
- Hits (suggestion, not tested): 8 checks, 0.5 s apart from 1.03 s, plus the big hit at 5.20 s. Never one check per beam. Small flinch on each, push back on the last. Bosses only flinch. Total damage about that of a full M1 combo, a bit more charged. Cooldown 8 s.
- The shooter's screen uses other beams than everyone else's: longer, thinner, fat end near him, aimed at the target. Seen from behind, a normal beam looks like a flower petal.
- His body is not R6: keep the sheet's poses and timing, use his elbows, short bent legs, mane and tail.
- Size of effects: player 1x, wolf 2x, charged wolf 3x was the plan. Built: charged is about 1.25x the normal wolf. One set of effects, one size number.
- Aim: computer follows the camera and mouse; phone uses one button and the camera direction, with light aim help. He is aimed from behind, so the fan must not cover the middle of the screen: keep the middle beams thin.
- Range (suggested): player 40 studs, wolf 60, charged 75.
- Escape: move during the charge, or get to his side or behind. A wall stops the hit.
- A miss shows beams and scorch marks only; no spark, no flinch. No blocking in the game for now.
- Enemy reaction and hit effects are planned before the Studio build.

## At 100,000+ players
Players are spread over many servers, so what matters is the cost on one server. The client sends only the press and the aim direction. The server checks state and cooldown, clamps the aim, and does 9 box checks per use (not one object per beam), with a wall check per target. It sends one "fusillade started" message; each screen draws the beams itself from a shared pool of effects placed in Studio, with fewer beams on phones and far away. Not tested.

**Cost of each layer** (counted on the test page, most at one moment in one use):
| Layer | Most at once | Triangles each | Phones and far away |
|---|---|---|---|
| beam body | 67 | 216 | keep, fewer beams |
| white heart | 67 | 544 | keep |
| flashes, balls, hit sprites | about 900 sprites with dust and wisps | 2 | keep flash and hit, drop dust, wisps and streaks first |
| silky energy around the beams (2 shells) | 99 | 544 | drop the second shell |
| trails | 60 | 224 | drop |
| rings | 67 | 288 | drop |
| rocks | 34 | 20 | drop |
| light dome | 1 | 312 | drop last |
| lightning bolts | 3 | 315 | keep |

Speed: about 2 ms a picture on rami's PC (RTX 5060 Ti, small window), at most about 357,000 triangles with the wolf. Not tested on a phone or in Studio. The Studio version must be lighter than this.

## Build notes
Animations in Blender, then Studio. Effects, remotes and scripts are real objects in the Explorer. Studio work needs rami's separate yes.
Files: move in `Models/Werewolf/moves.py`, beam shapes and flipbooks in `Models/LightningFusillade`, test page in `Models/Werewolf/viewer`, video `Models/Werewolf/Previews/Lightning_Fusillade_v5_fixed.mp4`.

**Lessons**
- Every moment equally strong feels flat. It needs a quiet moment before the storm and one hard hit at the end.
- Beams that fly level meet at the horizon, above the enemy. Aim them at the enemy for the view from behind.
- Draw the trail before the bright heart, or it tears a notch into the beam.
- A spot must be empty before it fires again, or the new beam starts inside the old one.
- Judge full-size pictures and every frame, not only small strips.

## Sheet 1, player (do this first)
Attach: `3D Modeling/Weapon Sheets/Lightning_Pistols_Sheet.png`, rami's screenshot of the blasts.

```
Combined move reference sheet for a Roblox anime action game: Lightning Fusillade, a twin pistol lightning barrage used by a player, shown in two rows that match. Wide 16:9 sheet, 5 numbered moments in 5 columns, read left to right. TOP ROW "POSES": the player and pistols only, no effects, plain light gray background, simple floor line. BOTTOM ROW "EFFECTS": the same moments with the same numbers and names, with the effects, dark navy background, dark studded floor. A light gray blocky dummy the same size as the player stands where the shots hit. Same character, same size, same camera in every panel: side three-quarter view, facing right, full body visible. Short caption under each panel.

CHARACTER: blocky Roblox R6 avatar, exactly six solid blocks: one head, one torso, two straight arms, two straight legs, NO elbows and NO knees. Medium gray body, right side a little darker. WEAPON: the two single pistols at the top of the first attached picture (not the rifle), one in each hand. At rest they sit on his waist, one on each hip, without belt or holsters.

THE MOVE, moment by moment, same order on both rows:
1 "Quick Draw": straight arms cross in front of the body, each hand grabs the pistol on the other hip and swings it out. Effect: two short lightning streaks following the pistols.
2 "Charge": wide stance with both legs perfectly straight, torso leaning forward, both straight arms push the pistols side by side at the dummy. Effect: a ball of blue light swells at each muzzle, thin lines and small arcs pulled inward into it.
3 "Lightning Fusillade": leaning into the recoil, back leg straight and braced, arms jolting, firing fast. Effect: a huge fan of many separate beams of pure lightning energy pouring from the two muzzles.
4 "Hits": still firing. Effect: the energy beams strike the dummy and the floor around it, small sharp spark bursts and short scorch marks, the dummy knocked back.
5 "Cool Down": stands up out of the recoil, spins both pistols back to his hips. Effect: thin smoke and a few dying arcs from the muzzles.

ENERGY BEAM DESIGN (take the soft flowing shape from the second attached picture, then add lightning): each shot is a beam of pure energy, a long soft streak of light with no casing, no metal, no hard tip and no outline, about 2 to 3 times as long as the player is tall. Separate from the gun, fading to thin ends, with different lengths and thicknesses, slightly different angles and clear gaps between them. Pale white-blue center fading to strong blue, then dark blue soft glow. Inside each one a jagged white lightning core, a few small arcs on the edges and a forked back end.

GUIDES on the top row: thick red arrow for the path of the pistols, thin blue arrow for body movement, small dots under planted feet, a thin curved line of action.

EFFECTS, from back to front: dark navy layer following the same shape, cobalt blue body, thin near-white hot core, a few fine sparks. Glow only around the core.

STRIP at the bottom titled "PARTICLES": muzzle ball, Energy Beam, hit spark, scorch mark and smoke shown separately, plus a colour palette: 0A1230 navy, 1A2BFF deep cobalt, 2F7BFF blue, B5D4FF white-blue.

TIMELINE at the very bottom: a simple bar with moment numbers: very fast draw, short charge, long storm, short recovery.

STYLE: stylized anime game art, clean readable silhouettes, exaggerated poses, sharp edges, strong contrast. The whole body powers the move. Pistols gripped in his hands except while resting on his hips.

AVOID: black outline, holsters or straps, bent elbows or knees, extra limbs, extra weapons, one single joined beam, thin plain zigzag bolts instead of thick energy beams, solid physical shots, metal, casings or hard tips, explosions bigger than the player, gore, a different character between panels, cropped feet, rainbow colours, watermark, logos.
```

## Sheet 2, werewolf
Attach: the chosen Sheet 1, `Models/Werewolf/Painted_Normal.jpg`, `Lightning_Pistols_Sheet.png`, the blast screenshot.

```
Combined move reference sheet for a Roblox anime action game: Lightning Fusillade, a twin pistol lightning barrage by a giant werewolf, shown in two rows that match. Keep the same moments, names, energy beam design and art style as the first attached picture (the player version). Wide 16:9 sheet, 5 numbered moments in 5 columns, read left to right. TOP ROW "POSES": the werewolf and pistols only, no effects, plain light gray background, simple floor line. BOTTOM ROW "EFFECTS": the same moments with the same numbers and names, with the effects, dark navy background, dark studded floor. A light gray blocky player-sized dummy stands where the shots hit. Same werewolf, same size, same camera in every panel: side three-quarter view, facing right, full body visible. Short caption under each panel.

CHARACTER: the werewolf in the second attached picture (the part labeled "Painted wolf"): huge cobalt-blue wolf man, giant shoulders and arms, tiny waist, short bent legs, spiky mane, bushy tail, glowing lightning lines, glowing crystal in the chest, no clothes. About twice as tall as the dummy. WEAPON: the two single pistols at the top of the third attached picture (not the rifle), one in each hand, large enough for his hands. At rest they sit crossed like an X low on his back, above the tail.

THE MOVE, moment by moment, same order on both rows:
1 "Quick Draw": both hands snap behind his hips, grab the crossed pistols and whip them out past his sides, chest twisting. Effect: two short lightning streaks following the pistols.
2 "Charge": wide low stance, weight forward, both pistols pushed out side by side at the dummy, head low, jaws snarling. Effect: a ball of blue light swells at each muzzle, thin lines and small arcs pulled inward into it, chest crystal flaring.
3 "Lightning Fusillade": leaning into the recoil, back foot braced, arms jolting, mane blown back, firing fast. Effect: a huge fan of many separate beams of pure lightning energy pouring from the two muzzles.
4 "Hits": still firing, howling. Effect: the energy beams strike the dummy and the floor around it, small sharp spark bursts and short scorch marks, the dummy knocked back.
5 "Cool Down": stands up out of the recoil, spins both pistols back toward his lower back, one breath. Effect: thin smoke and a few dying arcs from the muzzles.

ENERGY BEAM DESIGN (take the soft flowing shape from the fourth attached picture, then add lightning): each shot is a beam of pure energy, a long soft streak of light with no casing, no metal, no hard tip and no outline, twice as long and thick as the player's beams, about 4 to 6 times the dummy's height. Separate from the gun, fading to thin ends, with different lengths and thicknesses, slightly different angles and clear gaps between them. Pale white-blue center fading to strong blue, then dark blue soft glow. Inside each one a jagged white lightning core, a few small arcs on the edges and a forked back end.

SIZE: the werewolf's muzzle balls, energy beams, storm, sparks and scorch marks are twice as big as the player's in the first picture. Add one extra wide panel at the bottom titled "SIZE COMPARISON": moment 3 of the player and of the werewolf side by side, same scale, same camera, same dummy.

GUIDES on the top row: thick red arrow for the path of the pistols, thin blue arrow for body movement, small dots under planted feet, a thin curved line of action.

EFFECTS, from back to front: dark navy layer following the same shape, cobalt blue body, thin near-white hot core, a few fine sparks. Glow only around the core.

STRIP at the bottom titled "PARTICLES": muzzle ball, Energy Beam, hit spark, scorch mark and smoke shown separately, plus a colour palette: 0A1230 navy, 1A2BFF deep cobalt, 2F7BFF blue, B5D4FF white-blue.

TIMELINE at the very bottom: a simple bar with moment numbers: very fast draw, short charge, long storm, short recovery.

STYLE: stylized anime game art, clean readable silhouettes, exaggerated poses, sharp edges, strong contrast. The whole body powers the move. Pistols gripped in his hands except while resting on his back.

AVOID: black outline, clothes or armor, holsters or straps, extra limbs, extra weapons, one single joined beam, thin plain zigzag bolts instead of thick energy beams, solid physical shots, metal, casings or hard tips, explosions bigger than the werewolf, gore, a different werewolf between panels, cropped feet or tail, rainbow colours, watermark, logos.
```

## Sheet 3, charged werewolf
Attach: the chosen Sheet 1, the chosen Sheet 2, `Models/Werewolf/Painted_Both.jpg`, `Models/ChargedPistols/Sheet.png`.

```
Make the charged version of the second attached Lightning Fusillade sheet (the werewolf). Keep the same layout, the same 5 moments and names, the same camera, poses, dummy and art style. Title it "Lightning Fusillade, Charged".
Changes only:
- The werewolf is the charged form from the third attached picture (the row labeled "Charged"): wild brighter mane, two lightning bolts rising from his shoulders, brighter body.
- He holds the charged pistols from the fourth attached picture.
- SIZE must be obvious at a glance: the muzzle balls, energy beams, storm, sparks and scorch marks are about one and a half times as big as the normal werewolf's and three times as big as the player's. The werewolf and dummy stay the same size.
- More energy beams, about three times as long as the player's, bright cyan with a nearly white core and forked back ends.
- Moment 4: small arcs also jump between nearby hit marks.
- Bottom panel "SIZE COMPARISON": moment 3 of the player (from the first attached picture), the werewolf (from the second) and the charged werewolf side by side, same scale, same camera, same dummy.
- Colour palette: 0C1A4A navy, 1747FF blue, 19D3FF cyan, C9F7FF white-cyan.
AVOID: everything avoided before, a charged storm that looks the same size as the normal one, and no change to the poses.
```
