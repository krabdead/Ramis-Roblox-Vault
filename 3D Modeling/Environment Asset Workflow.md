# Environment Asset Workflow

**Status (rami, 2026-12-25: "set up some 3d workflows first is enviroment asset", "good"): approved workflow. NOTHING MADE YET.** Each kit starts only when rami says go at the sheet step.

For environment pieces: trees, rocks, plants and props. Used for the map (map building). Research: research/environment-assets.md (project files).

Style: smooth stylized shapes, anime colors with PBR maps, thin drawn lines, no black outline ([[Texturing#Standard look]]), big clean shapes. No block-built maps (rami, 2026-12-25).

## Skills, remesh and checks (every kit, must)
- **Must, every step:** ponytail.
- **Must, build:** prop-artist; lowpoly-style; stylized-style.
- **Must, remesh:** AutoRemesher, only for round, sculpted shapes such as trunks (an app in `tools/3d/autoremesher`, not a skill).
- **Must, Depth Anything:** step 4, Depth Anything V2 small on the sheet.
- **Must, UV:** uv-workflow, then xatlas (`tools/3d/py`), after the remesh and before paint.
- **Must, paint:** texture-workflow ([[Texturing#Standard look]]); stylized-style.
- **Must, Studio:** roblox-studio-workflow.
- **Not used:** creature-artist (not creatures); roblox-characters (no R6 parts here, except the size check beside the R6 player in step 2); rigging and animation (unless a piece moves, which is not planned yet).
- **Triangle limit:** the step-6 numbers below, and the hard limit of 20,000 per model still applies.
- **With the gray kit:** the list of what each skill changed, fitting skills not used and why, and a wireframe.

## Steps
1. **List the kit:** 5 to 10 pieces per area. Turning, scaling and recoloring gives the variety. The kit list per area is in the research file.
2. **Sheets:** two sheets per kit, 4 pieces each (rami, 2026-12-25: the plan in [[Environment Kits]]). Claude writes the prompts, following the Sheet prompt rules in [[3D Modeling]]. Every piece from the front, side and top, next to an R6 player. rami makes them and says go. Nothing is modeled before that.
3. **Palette:** about 3 options from the sheet, rami picks one. Versions such as summer and snow are planned here.
4. **Depth Anything V2** on the sheet (fixed step).
5. **Model in Blender:** ponytail, prop-artist, lowpoly-style and stylized-style. AutoRemesher only for round, sculpted shapes such as trunks.
6. **Triangle limits** (starting numbers, checked in the test scene):
   - plants and flowers: 200
   - rocks and small props: 500
   - trees: 1,500
   - landmarks: 10,000
   - The 20,000 hard limit still applies.
7. **rami approves the gray kit:** all pieces together, the counts, the skill list with fitting unused skills, and a wireframe.
8. **UV and paint:** uv-workflow, then xatlas, then texture-workflow. One shared texture per kit.
9. **Lines:** thin lines painted between parts on every piece, no outline shell ([[Texturing#Standard look]]).
10. **rami approves the painted kit** on a page to turn.
11. **Studio test scene** with roblox-studio-workflow: about 200 pieces. Each mesh is uploaded once and duplicated. Collision is Box or Hull. LOD stays automatic. Speed is checked on a phone and a weak PC. Every piece is a real object in the Explorer.
12. **rami's yes,** then the kit is ready for the map.

## Free models
Use free models only as blockout placeholders, or after a full script scan and a license check ([[3D Modeling]] and the research file, section 5). Our own kit is used for landmarks, the center kingdom and hell.

## Style (rami, 2026-12-25: "i want it to be in our style")
Every kit is in the game's own style: smooth stylized shapes, anime colors with PBR maps, thin drawn lines, no black outline, big clean shapes. See [[Environment Kits]] for the 8 kits.

## Open
- The kit list per area is a starting point. Test it in the gray blockout.
- Triangle numbers in step 6 are starting numbers, not sourced.
