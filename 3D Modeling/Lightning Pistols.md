# Lightning Pistols

**Status: both forms, the joining, and the player's moves and draw built in Blender 2026-12-24. rami's feedback on size, rifle hold and wobble worked in on 2026-12-25, waiting for rami's look.** Not in Studio. No effects, attacks or code yet.

**Ponytail:** the simplest way that fully delivers what rami asked for, at the quality, look and depth rami asked for.

## Concept (rami, 2026-12-24)
- One weapon with **two full forms**, not a rifle that shows up for one move.
- **Pistol form** (dual pistols): fast, close to mid range, many quick shots while moving. *Suggestion, not confirmed.*
- **Rifle form** (made from the two pistols): slow, long range, heavy charged lightning shots. *Suggestion, not confirmed.*
- **Each form has its own M1 and M2.** (rami: "each form as a diffirent m1 and m2".)
- **The transformation does no damage, but has effects.** (rami.)

## Look (rami, 2026-12-24)
- Colours: dark blue and white.
- Glowing blue, with lighting. The glow is lightning, in the same style as the rest of the game ([[VFX Style]]).

## Model (2026-12-24)
- Page: (private viewer link removed)rtifact/MBN8Nrdm1RCSZaNLG5CYD3
- Files: `Models\LightningPistols`. Run order: `build_pistols.py` (models, bones, clip, exports), `pictures.py` (check pictures; `-- join` checks the clip), `hold_player.py`, `make_page_data.js`.
- Pistol 2.4 studs long, rifle 4.6. The first version (3.5 and 6.6) was too big (rami). The sizes in the script are the old ones, `SIZE = .7` in `build_pistols.py` shrinks everything at the end; the other files follow it by themselves. Origin at the (rear) grip.
- Triangles with outline: pistol 9,316, rifle 18,940, joining model 25,276 (it holds both whole pistols and the new pieces).
- Glow lines, the lightning between the barrels and the crystals are separate meshes. The lightning is a still shape for now.
- One set of piece functions builds both forms, so the rifle is the same two pistols.

### Different from the sheet
- The front grip is the front pistol's own grip, slid forward. It is a little bigger than on the sheet.
- The rifle is about 0.2 studs shorter behind the rear crystal, because the sheet stretches the rear pistol there.
- The stock's pad and end are a little thinner, so they fit inside the pistol.
- The barrels have a thin seam, where they slide into themselves.

### Joining clip: `Pistols_Join`, 1 s, 60 fps
Backwards it splits the rifle again. Nothing scales or fades, because Roblox bones only move and turn: every piece that goes away ends up inside the body.
1. 0 to 0.3 s: the pistols move from side by side to one behind the other.
2. 0.2 to 0.5 s: front pistol: guard, hammer and back plate fold in, its grip slides forward, clamps slide back. Rear pistol: barrels slide into themselves, its cheek plates sink and show the clamps.
3. 0.6 s: they hit and lock. The middle crystal comes out from inside.
4. 0.63 to 0.88 s: the stock slides out of the rear pistol piece by piece. Then the lightning comes back.
These choices are Claude's, rami has not judged them. The clip moves only the weapon. In his hands the small pieces play the same clip, and the hands move the two pistols.

### With the player (waiting for rami's look)
**rami's feedback (2026-12-24):** "fix the sizing for the guns and make a better holding animation for the rifle and fix the running that the rifle and the pistols are wobbli". Done 2026-12-25:
- Size: see above.
- Rifle hold: standing, he stands side-on, stock at the right shoulder, and the rifle points straight ahead. Moving and in the air, only the chest turns 40 degrees, the legs keep the approved run, and the rifle points ahead instead of across the chest.
- Wobble: the chest twists and nods about 34 degrees in the approved run, and the guns copied all of it. Now they hang on a calm chest (`steady()` in `hold_player.py`): the average chest of the loop, with only 15% of its turning. The arms swing about half as much. The legs are unchanged. Time Katana had the same cause.
- Muzzle swing off its middle now, in the run: rifle 1.3 degrees, pistols 4.8, on the waist 4.4. `hold_player.py` prints it.

rami asked (2026-12-24): "make it fit with the player and animations", and "a draw animation for the pistols they sit on the wiest and then the player crosses his arms and pulls them".
- All 60 fps, made by `hold_player.py`. Names start with `AN_R6_`. Three sets: `Waist...` (put away, hands free), `Pistols...`, `Rifle...`. Each has Idle, Walk, Run, JumpR/L, FallR/L, LandR/L.
- Legs and body come from the approved movement set (`movement-anims\preview\data.js`), like Time Katana. If that set changes, run `hold_player.py` again. Pistols: the approved arm swing, calmer and a little wider. Rifle: the chest's own twist at 15%, both hands on the grips.
- `AN_R6_Draw`, 0.95 s: arms cross, each hand takes the pistol from the other side at 0.27 s, guns swing out and round to the front. Backwards it puts them away. No belt or holsters (rami took the katana's belt off).
- `AN_R6_Join`, 1 s: the left hand never lets go. The front pistol's own grip slides forward under it and becomes the front grip. They lock at 0.60 s. Backwards it splits the rifle.
- Draw and joining also work while he walks: legs and body keep the walk, arms and guns play the clip.
- Bones: `GunR`, `GunL` on the hands, `WaistR`, `WaistL` on the torso. The guns follow the waist until 0.27 s of the draw, then the hands: one joint swap each in Studio. The whole rifle hangs on `GunR`.
- Claude's picks, not rami's yet: the holds, the exact size, the draw's path.

### Checked
- Joined model against the clean rifle from 7 sides: only the edges of the front grip differ. New pieces hidden at the start: about 50 stray pixels.
- Loops close exactly. Draw and joining start and end on the standing poses.
- In the hands, no gun goes into him, except 0.11 studs into the right leg for a moment in one rifle landing and up to 0.06 into the chest in the runs. On the waist, guns touch him by at most 0.1 studs.
- An R6 arm is too short to reach the other hip: in the draw the arms slide up to 1 stud out of the shoulders for about 0.2 s. In the joining 0.55 studs, in the rifle jump 0.61.
- Page: draw, put away, join, split, walk, run, jump, weapon only, phone width.
- Not tested: Studio import, a real phone.

### Don'ts
- Don't aim the pistols with the hand at the middle of the grip. The fist covers the crystal. Hold it 0.36 studs lower.
- Don't fix a long gun to the moving chest. Small twists become a big wobble at the muzzle. Use `steady()`.

## Open
- **Switching:** suggested by the coordinator, not confirmed. The player switches with a key whenever they want, with a short cooldown, and stays in that form until they switch back. The other option is that the rifle lasts a few seconds, like a power-up. rami to choose.
- The transformation's effects: not yet described.
- The M1 and M2 for each form: not yet described.

## Reference sheet

The sheet was made and sent by rami. Its prompt is not saved in the vault yet.

## Charged pistols (for the charged [[Lightning Werewolf]])
rami, 2026-12-29: "Also make pistols for the charged". Prompt written, waiting for rami's sheet and go. Same length and same grip as the normal ones, so his hands and moves still fit. Until then the charged werewolf holds the normal pistols in charged colors. Give Gemini the old sheet together with this prompt.

```
Weapon reference sheet of a pair of "charged" lightning pistols for an anime action game, 3D model turnaround. This is the powered-up form of the dual pistols in the attached picture: the same weapon, broken open by lightning. Keep the same overall length, the same grip, trigger and trigger guard in the same place. The same pistol in every view with identical design and proportions, laid out cleanly with space between views, plain light gray background, wide 16:9.

VIEWS: large left side view, large right side view (mirrored twin pistol), front view, back view, top view, three-quarter view. Close-ups of the open barrels, the crystal and the back fin.

BARRELS: the upper and lower barrel are spread wider apart than before, like open jaws, with sharp fang-shaped tips. One thick solid lightning bolt with clean zigzag edges runs between them.

BODY: the armor plates have slid apart and stand up like raised wolf fur, three plates on each side with pointed ends that sweep backward. Bright lightning shows in the gaps between the plates. The round crystal in the middle is bigger and held by four short claws.

BACK FIN: the single white blade on top has become two sharp zigzag lightning blades, one long and one short, swept backward.

GRIP: same dark wrapped grip as in the attached picture, with a small pointed end cap.

COLORS: cobalt blue plates (#1B3A9C), dark navy core (#0C1A4A), light blue edges (#3F6BE8), glowing lightning in bright cyan (#19D3FF) with a nearly white core (#C9F7FF). Glow only on the bolt, the gaps, the crystal and the edges of the two blades.

STYLE: stylized anime, smooth chunky readable shapes, clean cel-shaded paint, no black outer outline, only thin lines between parts in a darker shade of each colour, crisp silhouette, large simple details that read from far away.

AVOID: characters, hands, rifle, holsters, extra weapons, text or labels, realistic scratches, noise, tiny filigree, motion effects, glow clouds, sparks, cropped views, perspective distortion.
```

## Related
[[Weapon Workflow]] · [[Weapon Types]] · [[VFX Style]] · [[Moveset Framework]] · [[3D Modeling]]
