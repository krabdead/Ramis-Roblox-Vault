# Clothing Workflow

**Paused (rami, 2026-12-24):** on hold until the scythe is finished.

**Ponytail:** the simplest way that fully delivers what rami asked for, at the quality, look and depth rami asked for.


**Read Game Style before starting any step.** Then **use every installed skill that fits the step.** The rule and skill list are in [[3D Modeling]].

Face and eyes: see the face and eyes workflow in Anime Faces.

## Step 0: cloth or armor? (rami, 2026-12-25: "armor may be different from clothes because clothes are made of cloth and armor need to hold its shape")
Decide this first, for every part of the piece: **is it cloth or armor?**
- **Cloth** (hoodies, coats, pants, capes): soft folds, thick rounded edges, bends and swings with the body. All of "Our clothes style" applies.
- **Armor** (metal, bone, hard leather): holds its shape. Rigid plates, each fixed to one body part (torso, arm, leg or head) and moving with it as one piece, with no bending or stretching. Clean hard edges with a small bevel, big plates, and no cloth folds. Gaps or overlaps at the shoulders and hips let the arms and legs swing, with cloth or dark material below the gaps.
- **Mixed sets:** hard plates on top, cloth below. The plates move with their body part, the cloth with its own swing. Check that the plates do not cut through the cloth.
- Both use the same slots, and both can have stats. Both share the same look: anime colors with PBR maps, thin drawn lines and no black outline ([[Texturing#Standard look]]), big clean shapes.
- **Armor is a plan** until the first armor set is made. Armor steps: [[Armor Workflow]].

## Color palette (fixed step, rami 2026-12-25)
After rami sends the sheet and says go, and before anything is painted:
- Claude makes **about three palettes** from the sheet's colors, as swatches with the hex code and the part each color is for: main color, its shadow, second material, details, glow and lines. Each palette has a recommendation.
- rami picks or mixes. If the sheet's colors are wrong, rami says so, and the palettes follow rami's words instead of the sheet.
- Only the picked palette is used for painting, and it is saved in the model's note.

## Skills, remesh and checks (every model, rami 2026-12-25)
- **Must, every model (rami, 2026-12-25):** Depth Anything V2 on the sheet (fixed step); AutoRemesher on the parts that bend or were sculpted; xatlas with uv-workflow after the remesh and before paint. Order: Depth Anything, model, AutoRemesher, gray approval, xatlas, paint.
- Each installed skill is invoked when its stage starts (modeling, remesh, UV, texturing), by its exact name ([[3D Modeling]], the skills table).
- **UV, after the remesh and before paint:** uv-workflow skill, then xatlas (`tools/3d/py`, run with the full Python path, see [[3D Tools]]) for the automatic unwrap. xatlas is tested only on a two-triangle quad so far.
- **Must, per stage:** ponytail (every stage); lowpoly-style (build, readable shapes); stylized-style (shape check and paint); roblox-characters (R6 fit check, step 6); texture-workflow (paint, [[Texturing#Standard look]]); roblox-studio-workflow (Studio, step 9).
- **Armor pieces only:** prop-artist (hard plates that hold their shape).
- **Not used:** creature-artist (clothes are not creatures); rigging (cloth rides the R6 rig and has no bones of its own). The animation skill belongs in the animation workflows (movement checks, step 5).
- The triangle count is checked before the shape is shown to rami. Limit: no fixed target, and the Roblox limit is 4,000 triangles per rigid accessory mesh (see Triangles below). **Hard limit: 20,000 per finished model.**
- With the shape rami gets: a list of what each skill changed, fitting skills not used and why, and a wireframe picture.

## Our clothes style (rami, 2026-12-25: "update the clothes work flow to have this style of the clothes")
- **Straight shapes that follow the R6 blocks.** Hoods are pointed like a tent with straight sides, not round. A lowered hood is a soft roll on the back.
- **Slots:** helmet, chest, legs with boots, back, and two accessories. A chest piece with a hood blocks the helmet.

## The steps (rami's order, 2026-12-25)
0. **Cloth or armor?** Decide for each part (Step 0 above).
1. **Idea:** rami describes the piece and its slot.
2. **Prompt:** Claude writes the sheet prompt ([[Clothing Reference Sheet Template]]).
3. **Sheet and rami's go:** rami sends the picture and says go. Nothing is modeled before that.
4. **Model** in Blender, in our style above, with the expected triangle count.
5. **Movement:** test the walk, run, jump and the scythe, and check for clips and stretch.
6. **Checks** (below), on every new piece.
7. **Page:** show it on an R6 player, with a walk, a run and a side view.
8. **rami's approval.**
9. **Studio:** after the yes and a backup. Being tested now in Studio (not confirmed yet).

- **Hood up shows a fringe**, never a bald head. The hair under the hood is kept from the full hair.
- **No empty space behind the head.**
- **Long coats swing as one piece per leg**, so nothing stretches. Compare edge lengths with the standing pose.
- **No jumps between frames.** Measure the biggest change between two frames at 60 frames a second (`smoothness.py`), not from still pictures.
- **Look from the side as well as the front and back.**
- **Watch it at normal speed**, not only in stills.
- **Hide the body blocks under the clothes** (torso and hips under the hoodie, leg blocks under the pants).

Depth Anything (fixed step, see [[3D Modeling]]): run it on the sheet's clear views before building, and check renders over the sheet before rami sees the model. Not for flat faces.

## Steps (detail)
1. **Read the style.** Game Style, then [[Creature Style]] for the look. Load the skills that fit (see [[3D Modeling]]).
2. **Describe the item or set.** rami describes it. Pick its kind (armor, clothes, hair, face, accessory), its slot and its rarity. The gear slots are decided (rami, 2026-12-24): **helmet, chest, legs, back, and two accessory slots** (such as a ring or necklace). **Looks only, no stats:** hair and face. **Armor, with stats (not coded yet):** helmet, chest (a hoodie or shirt is a chest piece), legs (pants and boots are one piece), back and the two accessories (rami, 2026-12-25). These are not built yet ([[Inventory]]). Rarity is picked from the ten names in [[Inventory]]. Those names are the game's rarity. "Craft chance" (as in The Forge, [[Anime Armor]]) is only a reference for how rare a craft is, not the game's rarity.
3. **Write the reference-sheet prompt.** Claude writes rami one prompt from [[Clothing Reference Sheet Template]]: the item worn on a blocky R6 character, from the front, back, side and three-quarter, the item alone, detail close-ups, plain background. rami picks one picture and sends it.
4. **Explain the plan and wait for rami's yes** (project rule 2). Say how it is made (the method for its kind in the table below), the expected triangle count and why, and how it holds up at 100,000+ players. Mark any method that is still open.
5. **Build in Blender on Opus 5.6.** Chunky anime shapes, painted colours, thin drawn lines and no black outline ([[Texturing#Standard look]]), one piece per body part, because R6 limbs are straight. One texture per set. Say the expected triangle count before building, and use no more than the shape needs.
6. **Fit check on an R6 character.** A full helmet hides the hair (rami, 2026-12-24). Test idle, walk, run, jump, dash, and a weapon on the back and in the hands. Also check it with other items: a hood over hair, a helmet over hair, a chestplate over a shirt.
7. **Review.** rami sees it on a 3D page, worn and alone.
8. **Build in Studio** after rami's yes and a backup, as real objects that code clones and attaches (project rule 9). Glow and particles follow [[VFX Workflow]] and are judged in Studio.
9. **Inventory icon, then update the notes.** Update the item's note and [[3D Modeling]].

## Method by kind (R6)
Sources: [[Armor]], [[Roblox Clothing]], [[Anime Armor]], Anime Clothes, Anime Hair, Anime Faces, Anime Accessories. "Captions" means we read a video's captions, not watched it. "Stills" means we only looked at pictures from a video.

| Kind | Method and build steps | State |
|---|---|---|
| Armor (helmet, chest, legs, pauldrons) | Rigid pieces, one per body part, welded on. Build steps (captions of a creator's first part): start each part as a cube that just fits the limb, mirror, bevel with 1 or 2 segments, shade smooth, delete hidden bottom faces, merge by distance. Depth from layering: overlapping flaps and a second shoulder layer. Our style adds thicker, curved overlaps ([[Anime Armor]]: subdivided block, round edges, cut the plates, stay on quads). | Method from captions and stills. Roblox limits from docs (see Triangles). |
| Shirt and pants | Classic template painted in our cel style, two or three hard shadow tones, edge lines lined up across faces ([[Roblox Clothing]]). Template sizes from the docs. Build steps: the R6 six-block body is the base, and the trouser leg must be wider than the leg block (stills of a Blender short). | Template and sizes solid. Swing test open (Anime Clothes). |
| Hoodies and capes | Rigid pieces on Torso and Back, the Back piece kept inside the Back size box (10 × 7 × 4.5 studs). A hood is one rigid head piece with ears (seen in a short). | Suggestion. Capes open. **Hoodie with tails and a moving hood: worked in Blender 2026-12-25, see Anime Clothes.** |
| Hair | One mesh on Head, joined, inside the 3 × 5 × 3.5 box. Build steps from the DevForum strand method (2020): circle profile, path with the circle as bevel, taper ends, shape each strand to the head, lower curve resolution, join, decimate. Flat anime plan from a BlenderNation summary (video not seen): scalp cap, big locks as strands, spikes as a few simple blocks. | Open: no rigid R6 example found. Outline and locks not sourced. |
| Face | Face decal on Head, painted with flat anime eyes, mouth and brows. A small mesh only for big parts (brows, a fang, a scar), inside the 3 × 2 × 2 box. Expressions swap the decal. | Open: face docs cover R15 only. Test one decal on R6 in Studio first. |
| Rings | Rigid piece on a Shoulder or Front attachment, oversized, with one glow part. | Open: no source for rings. rami chooses (Anime Accessories). |
| Scarves, necklaces, masks, belts, capes (rest) | No method read. | Open: searches gave only guides and shops. |

Layered clothing (cage wrap) is not used while characters are R6 ([[Roblox Clothing]]).

## Triangles
There is no fixed target. The count depends on how complex the item is. Limits from the notes (Roblox docs): 4,000 triangles per rigid accessory mesh, texture up to 2048 on the Marketplace. To be tested in Studio.

## At 100,000+ players
Reuse one mesh and one texture per item, shared by every player. Keep the piece count per character low, since each piece adds cost. Use SLIM for far-away avatars (`Workspace.EnableSLIMAvatars`). Not load tested.

## Open choices for rami
- Armor look: plates with glow for high tiers, or cloth first?
- Hair: one rigid piece per style, or layered?
- Rings: oversized and glowing on the body, or inventory only?
- Face: decal only, or decal plus a mesh for big parts?

## Related
[[3D Modeling]] · [[Weapon Workflow]] · [[Armor]] · [[Roblox Clothing]] · [[Anime Items Research]] · [[Anime Armor]] · Anime Clothes · Anime Hair · Anime Faces · Anime Accessories · [[Clothing Reference Sheet Template]] · [[Inventory]]
