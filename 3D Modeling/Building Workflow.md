# Building Workflow

**Status (rami, 2026-12-25: "yes good"): approved workflow. NOTHING MADE YET.** Each building starts only when rami says go at the sheet step.

For houses, shops, walls, castles and other buildings on the map (map building). Pieces made in Blender, assembled, then placed in Studio.

## Skills, remesh and checks (every building, must)
- **Must, every step:** ponytail.
- **Must, build:** prop-artist; lowpoly-style; stylized-style.
- **Must, Depth Anything:** step 4, Depth Anything V2 small on the sheet.
- **Must, UV:** uv-workflow, then xatlas (`tools/3d/py`), after the build and before paint.
- **Must, paint:** texture-workflow ([[Texturing#Standard look]]); stylized-style.
- **Must, Studio:** roblox-studio-workflow.
- **Not used:** AutoRemesher (walls are flat and sharp, so no remesher); creature-artist (not creatures); roblox-characters (the size check beside an R6 player is done by eye, not by this skill); rigging and animation (no moving parts planned).
- **Triangle limit:** 500 per piece, and 20,000 per whole building. The hard limit of 20,000 per model applies too.
- **With the gray building:** the list of what each skill changed, fitting skills not used and why, and a wireframe.

## Steps
1. **Plan the place:** which buildings, how big, and which ones players can enter.
2. **Grid first:** every piece fits one fixed size, so all pieces snap together. Doors and ceilings are sized for a player with a big weapon and the camera.
3. **Sheet:** one prompt per kingdom style, following the Sheet prompt rules in [[3D Modeling]]. The sheet shows the finished building from every side, plus the single pieces: wall, corner, window, door, roof, floor and stairs. rami makes it and says go.
4. **Palette:** about 3 options from the sheet, rami picks one. Depth Anything V2 on the sheet (fixed step).
5. **Gray blocks in Studio first:** real objects. rami walks through them and checks the size before anything is modeled.
6. **Model the pieces in Blender:** about 10 to 15 pieces per kingdom. Walls are flat and sharp.
7. **Triangles:** up to 500 per piece, and up to 20,000 per whole building.
8. **rami approves the gray building,** assembled from the pieces, with the counts, the skill list with fitting unused skills, and a wireframe.
9. **UV and paint:** uv-workflow, then xatlas, then texture-workflow. One shared texture per kingdom.
10. **rami approves the painted building** on a page to turn.
11. **Studio** with roblox-studio-workflow: real objects, simple collisions, and no outline shell. Checked on a phone.

Special buildings such as castles use the same pieces, plus a few unique ones.

## Open
- The number of pieces per kingdom (10 to 15) is a starting point.
