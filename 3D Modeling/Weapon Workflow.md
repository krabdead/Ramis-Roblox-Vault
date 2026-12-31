# Weapon Workflow

**Ponytail:** the simplest way that fully delivers what rami asked for, at the quality, look and depth rami asked for.

**Read Game Style before starting any step.** Movement steps follow [[Animation Workflow]]. Moves as a whole follow [[Move Workflow]].

**Use every installed skill that fits the step.** The rule and skill list are in [[3D Modeling]].
**Slash style:** the scythe's slash is the main VFX style, [[VFX Style]] (rami, 2026-12-24), with its worked example in [[Slash VFX]]. The full weapon aura is in progress.

The steps for making every weapon (2026-12-23). The first weapon is the **crimson skull scythe**.

1. **Idea (first step, before anything else):** rami describes the weapon. Claude writes the reference-sheet prompt first, for Gemini (Nano Banana), using the template in the section below. rami makes the sheet and sends it. Nothing starts before the sheet arrives. The sheet prompt covers the project's style, palette and sheet layout: front, back, edge and three-quarter views, close-ups of details, flat views on one baseline, plain background.
2. **Reference sheet:** rami picks the sheet and sends it. The design and modeling start only after rami says go.
3. **Grey sculpt (the fixed Depth Anything step, see [[3D Modeling]]):** run Depth Anything V2 (small) on the sheet to get a depth picture. It shows which parts stick out, and it's a guide only, not a mesh.
4. **Build:** model in Blender on Opus 5.6 from both references, the colour sheet and the depth picture. Measure the outline from the front view. When the views disagree, the front view wins.
5. **Style:** same as the hellhound ([[Creature Style]]): smooth, chunky, stylized anime shapes, painted anime colors with PBR maps, thin drawn lines and no black outline ([[Texturing#Standard look]]), real geometry for details, no scratches or noise.
6. **Glow:** it must be prominent (rami) and readable from far away. Use a glow (emissive) map, not flat Neon meshes ([[Texturing#Standard look]]).
   - **Lightning and cracks:** build them into the shape: a real groove with a chipped lip, darker walls and a bright core. No drawn line and no even halo; on the dragon rami said that looked "sloppily put". Cut the groove into zones from guard to tip, so the light can run along the blade later.
7. **Moving parts:** a hanging chain has one bone per link and is rigged and animated in Blender, with its swing built into each idle, run and attack clip (rami, 2026-12-28).
8. **Size and grip:** check beside an R6 player, with grip markers. The scythe is two-handed, long and big (rami).
9. **Idle:** animate it on the R6 rig with every hand the weapon needs on the grip in every frame. See [[Scythes]].
10. **On the back and draw:** the weapon rests on the back so that the hand can really take it. The rest pose, the draw and the idle share the same start and end poses, so nothing jumps.
11. **Hold approval:** rami approves the weapon's hold on a preview page before any movement is made.
12. **Movement set:** idle, walk, run, jump and fall for this weapon, all synced. The legs share one step cycle for every weapon, so switching weapons keeps the rhythm. Each weapon type has its own upper body and hold. The weapon sways, bobs and follows through on the same beat as the body, and heavier weapons lean more and move slower. A preview page for rami comes before Studio, showing poses and timing only; effects are approved in Studio ([[VFX Workflow]]). See [[Weapon Animations]].
13. **Checks:** run the numbers below, then look at pictures from several sides.
14. **Review:** show it first as a private 3D page, with a switch between an R6 character holding it and the weapon alone. It goes to Studio only after rami says so.

## Triangle budget
- **rami's rule:** the triangle count depends on how complex the weapon is. There is no fixed number for every weapon. Every weapon still stays within the limit of 20,000 triangles per finished model ([[3D Modeling]]).
- **Working habit (not rami's rule):** before building, say the expected count and why. Use no more than the shape needs, so crowds and phones stay smooth.
- The scythe's own measured count is below.

## Working targets
- Origin at the main grip.

## First weapon: crimson skull scythe
Built 2026-12-23. **Waiting for rami's review.** Not in Studio.
- Page: (private viewer link removed)rtifact/DxVuCkgkT8EAVUao1btjpp
- Files: `Models\Scythe`. Run order: `depth_sculpt.py`, `build_scythe.py`, `pictures.py` (gray, then color), `anim_scythe.py`, `make_page_data.js`.
- Size: 10 studs tall, 7.5 wide (42 sheet pixels per stud). The hands are 3 studs apart.
- 7,844 triangles, 2,678 of them outline. 7 meshes, one 1024 texture.
- Glow colours: edge `#DC2240`, cracks and eyes `#FF3A54`.
- Chain: 6 links, 0.3 studs apart.
- Clips (30 fps): `AN_R6_ScytheIdle` 9 s loop, `AN_R6_ScytheOnBack` 3 s loop, `AN_R6_ScytheDraw` 1.5 s. Putting it away is the draw played backwards.
- Older versions: `Models\Scythe\Old_Idle_With_Spin` and `Models\Scythe\Old_Hold_Behind`.

### rami's choices
- Hold: **in front of the body** on a diagonal, left hand high, right hand at the hip, blade out to his left side (picked from two pictures).
- Idle: calm, no spin. The turn belongs in the draw, and not too much.
- On the back: diagonal and **upside down**, blade at the bottom, handle up at the shoulder.
- Hand wraps are modeled, not painted, with a loose end on each grip (rami likes the loose ends).
- The skull looks behind him, so its back needs shape too.
- M1 is not a true combo: hits 1 to 3 connect, then a gap before hit 4 (rami, 2026-12-23).
- M2 is a heavy attack that breaks blocks. No blocking in the game for now (rami, 2026-12-23).

### On the back
- The shaft leans 54 degrees from upright, skull at his right hip, upper grip behind his left shoulder. The blade curves up along his right side. With the blade the other way (across the legs) no tested angle was clear of the legs and floor.
- Draw: the left hand takes the upper grip at 0.37 s, the scythe turns once over his head and comes past his left shoulder to the front, the right hand lands at 1.13 s.

| Check | Result |
|---|---|
| Empty faces | 0 |
| Hands away from the shaft, once they hold it | 0.0 studs |
| Scythe through head, torso or legs, all clips | none |
| Scythe into the left arm | up to 0.44 studs next to the hand that swings it, in the draw |
| Arms into the torso | up to 0.22 studs in the idle, 0.32 in the draw |
| Lowest point above the floor | 0.30 idle, 0.38 on the back, 0.03 in the draw |
| Jumps between the clips | 0 |
| Legs swinging with it on the back | clear up to 40 degrees, 0.02 at 50, 0.14 at 60 |
| Chain through shaft or body on the page | none |

Not tested: Studio import, a real phone, more than one player.

## Hand wraps (method)
1. Wind a flat band around the shaft: 5 turns, 8 steps per turn, each turn 1.25 times as wide as the step to the next one, so they overlap.
2. Fit it with Blender's **Shrinkwrap** modifier onto the shaft (Nearest Surface Point, Above Surface), once for each long row of the band, with its own offset: 0.03 at the hidden edge, 0.073, 0.103 at the raised edge, 0.037 under it. Different heights stop the overlaps from flickering.
3. Wind a narrower strap the other way over it (2 turns, offset 0.131).
4. Add the loose end by hand, and keep it clear of spikes and of his back.
5. Paint the thin sides darker, so the folds read from far away.
- Screw and Solidify are the usual way for straight handles. This shaft bends, and Solidify doubles the triangles with hidden faces, so the band is wound by the script instead.

## Studio plan
Not built. It needs rami's yes first.
- Each player's own device plays the chain's Blender clips, only for scythes near the camera. No physics parts and nothing sent over the network, so the number of players in the whole game (100,000+) adds no server work.
- Glow meshes become Neon with flat colours.
- Join the outline into the body to have fewer meshes.

## Attacks
Move set, timings and method: [[Scythes]]. Moves as a whole: [[Move Workflow]]. Combined move sheets: [[Scythe M1 and M2 Combined Prompt]]. The enemy's hit sheets: [[Scythe M1 and M2 Enemy Hit Prompts]]. The enemy's clips in `Models/Scythe/anim_enemy.py` and the reactions: [[Hit Reactions]].

- M1 is not a true combo: hits 1 to 3 connect, then a gap before hit 4 lets the enemy act. For now, NPCs take the full combo, while players and bosses get the escape (rami).
- M2 is a heavy attack that breaks blocks. There is no blocking in the game for now (rami).

## Don'ts
- Don't let the scythe swing by itself while the body stands still. rami said the hold looks weird. The whole body moves with it.
- Don't model the skull from memory. The first one looked like a monkey. Follow the depth picture: narrow chin, clear fangs, ridge on the back.
- Don't let the character turn during a draw. rami saw it as a spin. He faces the same way in the back pose, the draw and the idle (the calm sway of the idle turns him up to 10 degrees), and the 3D page keeps the camera on one side.
- Give the test character a face and say which side is showing. Without it, nobody can tell front from back.
- Don't hold the scythe with the blade curving over the holder. rami said it feels flipped. At rest the blade points out and down, away from him, and the skull faces behind him, toward the player's camera (changed 2026-12-23, waiting for rami's look).
- Don't let a hand leave a two-handed weapon in a flourish. While drawing, one hand is fine. Once it's drawn, both stay on.
- Don't paint glow by distance from the middle only. It put red eyes on the back of the skull.
- Don't use strong bloom on crimson without a red tint. It turns pink.
- Don't look up bones by name in the web page without the original name. The loader renames them.
- Don't build and render in one long Blender run. Split them, one Blender at a time.

Related: [[Weapon Animations]], [[Hit Reactions]], [[3D Modeling]], [[Creature Style]]

## Color palette (fixed step, rami 2026-12-25)
After rami sends the sheet and says go, and before anything is painted:
- Claude makes **about three palettes** from the sheet's colors, as swatches with the hex code and the part each color is for: main color, its shadow, second material, details, glow and lines. Each palette has a recommendation.
- rami picks or mixes. If the sheet's colors are wrong, rami says so, and the palettes follow rami's words instead of the sheet.
- Only the picked palette is used for painting, and it is saved in the model's note.

## Skills, remesh and checks (every model, rami 2026-12-25)
- **Must, every model (rami, 2026-12-25):** Depth Anything V2 on the sheet (fixed step); AutoRemesher on the parts that bend or were sculpted; xatlas with uv-workflow after the remesh and before paint. Order: Depth Anything, model, AutoRemesher, gray approval, xatlas, paint.
- Each installed skill is invoked when its stage starts (modeling, remesh, UV, texturing), by its exact name ([[3D Modeling]], the skills table).
- **UV, after the remesh and before paint:** uv-workflow skill, then xatlas (`tools/3d/py`, run with the full Python path, see [[3D Tools]]) for the automatic unwrap. xatlas is tested only on a two-triangle quad so far.
- **Must, per stage:** ponytail (every stage); prop-artist (build, a hero prop); lowpoly-style (build); stylized-style (shape check and paint); roblox-characters (grip, size and hold, steps 8 and 11); texture-workflow (paint, [[Texturing#Standard look]]); rigging (moving parts, the chain in step 7); roblox-studio-workflow (Studio plan). Depth Anything (step 3) is also a must.
- **Not used:** creature-artist (a weapon is not a creature). The animation skill belongs in [[Weapon Animations]] (step 12).
- The triangle count is checked before the shape is shown to rami. Limit: rami's rule, the count depends on how complex the weapon is (see Triangle budget above). **Hard limit: 20,000 per finished weapon.**
- With the shape rami gets: a list of what each skill changed, fitting skills not used and why, and a wireframe picture.

## Reference-sheet prompt (first step)
**Gate (rule 11, rami 2026-12-24):** Claude writes the reference-sheet prompt first. Nothing else starts before rami makes and sends the sheet, and no design or modeling starts before rami says go.

Use the same sections for every weapon: VIEWS, the main parts (blade, hilt, grip, pommel or head), COLORS, STYLE, AVOID. The example below is the time katana (2026-12-24), a good model for the next weapon. Give the sheet a wide 16:9 shape.

```
Weapon reference sheet of a single fantasy "time katana" for an anime action game, 3D model turnaround. The same katana shown in every view with identical design and proportions, laid out cleanly with space between views, plain light gray background.

VIEWS: large full-length front view, full-length back view, full-length edge-on view showing the thickness. Below them, close-ups of the clock guard from the front, the clock guard from the side, the grip and pommel, and the blade tip.

BLADE: long, elegant, gently curved, single-edged katana blade. Pearl white body, glowing golden-yellow cutting edge, a thin golden line running along the blade with small evenly spaced clock tick marks.

HILT: the guard is a round antique Roman clock face, white enamel dial with a thick polished gold rim. Four large raised gold Roman numerals: XII at the top, III at the right, VI at the bottom, IX at the left, with simple gold hour marks between them. Two ornate gold clock hands. The blade comes out through the center of the dial. A few chunky gold gears peek out from behind the rim. Long two-handed grip with white wrap in a katana diamond pattern over gold. The pommel is a small gold gear cap with a glowing yellow gem.

COLORS: only white, ivory, warm yellow and gold, with soft amber shadows. Glowing yellow only on the cutting edge, the blade line and the pommel gem.

STYLE: stylized anime, smooth chunky readable shapes, clean cel-shaded paint, no black outer outline, only thin lines between parts in a darker shade of each colour, crisp silhouette, large simple details that read from far away.

AVOID: characters, hands, scabbard, extra weapons, text or labels, realistic scratches, noise, tiny filigree, motion effects, cropped views, perspective distortion.
```

- Lesson (dragon greatsword): front and back faces on the same points lose one side and look see-through in Roblox. Check that every piece is closed, from all angles, before painting.

## Review lessons (read before you start)
From three review rounds on the werewolf's charged pistols (gray model, four fresh reviewers each: about 71, 73, 75). See [[Lightning Werewolf#Charged pistols]].
- **Fix what all reviewers name, not everything.** Each round named the same five faults in other words.
- **Barrel ends:** open shell with a thick rim, dark pocket, round barrel inside that points straight ahead. A ring stuck on a slanted face looks aimed at the floor.
- **Lightning and glow lines:** cut them into the plate (groove with dark walls, glow on its floor). Strips lying on top look like loose splinters.
- **Look at the front early.** A perfect side view can still be a box from the front. Lean the plates inward at the top and bottom.
- **Plate tips** end in a real point, not in a wide chisel edge.
- **Gem:** small flat centre, rings of even facets. A big flat centre looks like a bolt head. Slim claws, so the gem stays round.
- **Grip wrap:** one closed tube with bands that step in and out. Loose straps pushed through each other get ragged edges.
- **Raised rims** need a check on short edges, they fold over. Blender's face cutter can also drop a hole without a word: compare the area of the cut face with the outline.
