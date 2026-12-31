# Armor Workflow

**Status (rami, 2026-12-25): approved workflow, with one change: upgrades never change how armor looks. NOTHING MADE YET.** Each armor set starts only when rami says go at the sheet step.

For armor: hard pieces that hold their shape. Cloth or armor is decided first in [[Clothing Workflow]] (Step 0). Armor also comes from forging ([[Progression and Crafting]]), and from other sources.

## Skills, remesh and checks (every armor set, must)
- **Must, every step:** ponytail.
- **Must, build:** prop-artist; lowpoly-style; stylized-style.
- **Must, fit and movement:** roblox-characters (the R6 fit and the movement check).
- **Must, Depth Anything:** step 4, Depth Anything V2 small on the sheet.
- **Must, UV:** uv-workflow, then xatlas (`tools/3d/py`), after the remesh and before paint.
- **Must, paint:** texture-workflow ([[Texturing#Standard look]]); stylized-style.
- **Must, Studio:** roblox-studio-workflow.
- **AutoRemesher:** only for cloth or fur parts (an app in `tools/3d/autoremesher`, not a skill). Hard plates are built directly, never remeshed.
- **Not used:** creature-artist (armor is not a creature); rigging (each plate is fixed to one body part and moves with it).
- **Triangle limit:** Claude's starting numbers, not confirmed: up to 1,500 per piece, 5,000 per set, and up to 8,000 for a boss set. The hard limit of 20,000 per model applies too.
- **With the gray set:** the list of what each skill changed, fitting skills not used and why, and a wireframe.

## Steps
1. **Idea:** set name, creature or ore, and rarity.
2. **Slots,** as already decided: helmet, chest (with the arm plates), legs with boots, and back.
3. **Sheet,** following the Sheet prompt rules in [[3D Modeling]]: one sheet per set, on an R6 player with the arms slightly away from the body. Front, side and back views, each piece alone. A front view of the girls' version too. rami makes it and says go.
4. **Palette:** about 3 options, rami picks one. Then Depth Anything V2 on the sheet (fixed step).
5. **Model in Blender:** hard plates, each fixed to one body part, never bending. Chunky, anime colors, thin drawn lines, no black outline ([[Texturing#Standard look]]).
6. **Triangles:** starting numbers as above, checked before the shape is shown.
7. **rami approves the gray set** on a player, with the counts, the skill list with fitting unused skills, and a wireframe.
8. **UV and paint:** uv-workflow, then xatlas, then texture-workflow. One texture per set. Glowing parts are separate pieces.
9. **The look stays the same at every upgrade level, +0 to +10** (rami, 2026-12-25). Upgrades change stats only.
10. **Movement check:** walk, run, jump, dash, riding, every weapon, hair, hoods, and a weapon on the back. Nothing pokes through.
11. **rami approves the painted set** on a page to turn, with movement.
12. **Studio** with roblox-studio-workflow: real objects, plus an inventory icon.

## Open
- The triangle numbers are Claude's starting numbers, not confirmed.
