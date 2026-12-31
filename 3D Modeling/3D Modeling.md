# 3D Modeling

Main node for models.

Environment pieces (trees, rocks, plants, props): [[Environment Asset Workflow]].
Buildings (houses, shops, walls, castles): [[Building Workflow]].
Armor sets (hard plates, forged or dropped): [[Armor Workflow]].
NPCs (bandits, shopkeepers, villagers): [[NPC Workflow]]. Items (materials, food, potions, ores, keys): [[Item Workflow]].

## Skills, remesh and checks (every model, rami 2026-12-25)
- **Must, every model (rami, 2026-12-25):** Depth Anything V2 on the sheet (fixed step); AutoRemesher on the parts that bend or were sculpted; xatlas with uv-workflow after the remesh and before paint. Order: Depth Anything, model, AutoRemesher, gray approval, xatlas, paint.
- Each installed skill is invoked when its stage starts (modeling, remesh, UV, texturing), by its exact name ([[3D Modeling]], the skills table).
- **UV, after the remesh and before paint:** uv-workflow skill, then xatlas (`tools/3d/py`, run with the full Python path, see [[3D Tools]]) for the automatic unwrap. xatlas is tested only on a two-triangle quad so far.
- The triangle count is checked before the shape is shown to rami. **Hard limit: 20,000 triangles per finished model, in every 3D model workflow** (rami, 2026-12-25). Where a workflow already has a lower limit, the lower one applies.
- With the shape rami gets: a list of what each skill changed, fitting skills not used and why, and a wireframe picture.

## Skills for every model
**Use every installed skill that fits the step.** Before each step of any model (weapon, creature or prop), load the skills that match it. Blender skills build and animate; Roblox skills work in Studio. Installed list and install notes are below in [[#Claude skills (installed 2026-12-23)]].
- **Every 3D model uses the installed 3D skills** (rami, 2026-12-25: "every 3d model uses the skills"). Each workflow lists the fitting skills as **must** steps. A must is skipped only after asking rami (rule 13).
- **Every model is made in our style** (rami, 2026-12-25: "use our style"): anime colors with PBR maps and thin drawn lines, no black outline ([[Texturing#Standard look]]), big clean shapes, not messy. The reference is the time katana and the lightning pistols. See [[Style Modeling]].
- `animation`: rigged movement: idle, walk, run, jump, fall and attacks.
- `rigging`: armatures, bones and weight painting before animation.
- `creature-artist`: creatures with believable anatomy and movement.
- `prop-artist`: hand-held and hero props, furniture and tools.
- `lowpoly-style`: readable silhouettes and few polygons.
- `stylized-style`: shape language, colour harmony and the cel look.
- `uv-workflow`: seams and UV packing before paint.
- `texture-workflow`: atlases and map baking. Use it for our PBR maps, with the look in [[Texturing#Standard look]].
- `roblox-characters`: R6 rig and grip in Roblox.
- `roblox-luau`: scripts in Studio.
- `roblox-studio-workflow`: Studio placing, preview and testing.
- `roblox-ui`: UI and icons.
- `roblox-networking`, `roblox-datastores`, `roblox-physics`, `roblox-simulator-economy`: game systems, not model steps.
- `watch`: video research, not building.

## Sheet prompt rules (every reference sheet, rami 2026-12-25)
rami: the Frost Bear came back standing like a human in three views. Every sheet prompt must say these things:
- **Pose for every single view**, not once for all. Four-legged animals: "standing on ALL FOUR legs, all four paws flat on the ground, front legs carrying weight, never upright like a human" in the side, front, back and top view.
- **Wings:** the same opening in every view. **Long bodies:** completely straight. **Tail:** the same position in every view.
- **Exact counts** (legs, eyes, horns, tail segments) and which side is bigger.
- **Direction of fins and similar parts** (upright or flat).
- **Size:** the height in R6 characters, and that it must be drawn that big.
- **No text or labels, plain light gray background, no perspective.**

## Depth Anything step (fixed, rami 2026-12-25: "i wanted it added to the workflow")
Runs right after rami's sheet and go, before building. Not for flat pictures such as faces.
1. **Run Depth Anything** on the sheet's clear views, one picture per view (front, side, head or detail close-ups). Save the depth pictures with the model's files.
2. **Read them** to see how far each shape stands out: muscles, plates, brow, jaw, edges.
3. **Outline and proportions come from the sheet itself**, laid behind the model in Blender from every view.
4. **Build clean shapes by hand.** Do not turn the depth picture directly into a mesh: it gets lumpy.
5. **Before rami sees the model**, lay renders over the sheet and list every difference. The final report says whether Depth Anything was used.

**Installed (Models/Scythe, found 2026-12-25):** `DepthTool` (runtime and `model_quantized.onnx`, Depth Anything V2 small). Run it on a sheet saved as `Sheet.png` in `Models/Scythe` with `blender -b --factory-startup --python depth_sculpt.py` (script `depth_sculpt.py`). Other characters: copy the script and change the sheet path. If this install is missing on another machine, write "not used" in the report.

## Skills by stage (fixed step, rami 2026-12-25)
Before each stage, invoke the installed skills that fit and follow them, including their quality checks. **Our style wins** where a skill pushes toward realism or small details. The final report names the skills that were really invoked. ponytail is used on every stage.
| Stage | Skills |
|---|---|
| Idea and sheet | ponytail; creature-artist (creatures); prop-artist (weapons); stylized-style |
| Depth Anything | ponytail (see the step above) |
| Build | creature-artist or prop-artist; lowpoly-style; stylized-style; roblox-characters for the R6 fit |
| Shape check | stylized-style |
| UV | uv-workflow, then xatlas (`tools/3d/py`) for the unwrap; after remesh, before paint |
| Paint | texture-workflow ([[Texturing#Standard look]]); stylized-style |
| Rig and animate | rigging; animation |
| Studio | roblox-studio-workflow; roblox-characters |
Each skill is **invoked when its stage starts**, and the final report says what it changed on the model. UV: uv-workflow (installed). Texture: texture-workflow (installed; [[Texturing#Standard look]]). Remesh: AutoRemesher (app in tools/3d/autoremesher, not a skill).
Note: the coordinator's list included roblox-blender-modeling. It is **not** in the installed list above, so it is not used until found on the computer. Checked against the vault's install list (2026-12-23), not by a new install.

## Color palette (fixed step, rami 2026-12-25)
After rami sends the sheet and says go, and before anything is painted:
- Claude makes **about three palettes** from the sheet's colors, as swatches with the hex code and the part each color is for: main color, its shadow, second material, details, glow and lines. Each palette has a recommendation.
- rami picks or mixes. If the sheet's colors are wrong, rami says so, and the palettes follow rami's words instead of the sheet.
- Only the picked palette is used for painting, and it is saved in the model's note.

Every creature uses [[Creature Style]] and is made with [[Creature Workflow]].

Every weapon is made with [[Weapon Workflow]]. How they move: [[Weapon Animations]]. Being hit: [[Hit Reactions]].

Every worn item (armor, clothes, hoodies, hair, faces, rings and accessories) is made with [[Clothing Workflow]]. Its sheet prompt is [[Clothing Reference Sheet Template]].

Always read [[3D Tools]] first: Blender skills, xatlas and AutoRemesher are used for all 3D work. gltfpack is installed but not used (rami, 2026-12-25).

## Planned
- 3D item icons (rami's plan). The icons in [[Inventory]] now are 2D test placeholders.
- Weapons: Time Katana (first model built 2026-12-24, waiting for rami), [[Lightning Pistols]] (both forms, the joining, player moves and draw built 2026-12-24, waiting for rami)
- Lightning Werewolf (normal and charged form): [[Lightning Werewolf]] (`v16` painted with all basic moves; new gray base `v17` in work, 2026-12-29)
- Pets
- Mounts



## Hellhound (version 4: look and animations approved by rami 2026-12-23)
His own choices (2026-12-23): fierce adult wolf (version 3 was too cute), thicker body, he likes the colours, anime style like [[Creature Style]], real 3D fur, mouth, teeth and eyes, up to 20,000 triangles. Rigged and animated in Blender. He will add eye particles later in Studio.
- **Version 5 (2026-12-23, waiting for rami's look)** is the newest: same body, new mouth and teeth, new colours, clean ears and face (scar removed, rami listed it as a bug), new gallop, fuller tail, head truly on the tail, clear breathing. Files are the ones below with `v5` in the name. 19,776 triangles, 42 bones, 7 meshes. Sleep is now 5 s, Run 0.67 s. **Matching speeds: Walk 4.7, Run 25.0 studs a second.**
- **Version 5 colours, set B, picked by rami 2026-12-23** (near-black burgundy markings that match a lighter crimson fur):
  - Fur: `7a0f26` deep shadow, `ae1530` shadow, `dc2240` body, `ee4257` highlight, `8f1229` inside the ears.
  - Dark markings: `1a050c`, `250811`, `330b18`, `4b1425`. Nose `16040a` with shine `5c1d30`, claws `22070f`.
  - Eyes: `ff3a54`, top `c00f30`, bottom `ff6276`, glint `fff4f5`, pupil `17030a`, socket `2a050d`, rim `14030a`.
  - The other sets are in `Models\Hellhound\Color\Round2`, the older colours in `Old_Color`.
- Version 4 files in `Models\Hellhound`: `Hellhound_v4_Rigged.blend` (everything), `Hellhound_v4_Rigged.fbx` (model and bones), `Hellhound_v4_Animations\` (one FBX per clip, because Roblox reads one track per file), `Hellhound_v4_Color.png`, `Hellhound_v4_Jaw.png`.
- Rebuild, only in a background Blender: `build_hellhound_v4.py` (model, about 2.5 minutes), then `rig_hellhound_v4.py` (bones and clips, 20 seconds).
- 19,724 triangles in 4 meshes, outline included. 39 bones, at most 4 on one vertex, nothing on the root.
- Clips, 30 frames a second, all in place: Idle 4 s, Walk 2 s, Run 0.6 s, Sleep 4 s (these loop); LieDown 3 s and WakeUp 4.5 s (play once). They join without a jump: Idle, LieDown, Sleep, WakeUp, Idle.
- Paws do not slide when he moves at **4.7 studs a second (Walk)** and **27.2 studs a second (Run)**. For another speed, change the clip's playback speed by the same ratio.
- Breathing uses rib bones that slide, because Roblox bones do not scale. Eyelids slide too.
- When he sleeps, some chest fur goes up to 1 stud into the ground.
- Versions 2 and 3 are kept.
- Viewer: (private viewer link removed)rtifact/3G4u9TCsRpQkvRBefDtLfP
- Not in Roblox Studio yet, not tested on a phone. Studio is on hold: rami said "wait before studio" (2026-12-23).
- How he was made, step by step: [[Creature Workflow#How the hellhound was made]].

Related: [[UI]], [[VFX]], Game Design

## Blender tool
2026-12-23: MCP for Blender (https://github.com/ahujasid/mcp-for-blender) lets Claude work in Blender 5.1. Add-on updated to 2.11 (old copy kept as `blender_mcp.py.bak`), usage data turned off. Live connection checked 2026-12-23 (Blender 5.1.1).
To use it: open Blender, press N in the 3D view, MCP for Blender tab, start the server.

## Claude skills (installed 2026-12-23)
16 skills in `Swords And Magic\.claude\skills` (delete a folder to remove it). Loaded by new sessions started in the `Swords And Magic` folder, not by cloud threads. An already running session needs a restart, or can read the `SKILL.md` files directly.
- 3D (8), from https://github.com/arjun988/blender-skills at 7b6c2b12: lowpoly-style, stylized-style, creature-artist, prop-artist, uv-workflow, texture-workflow, rigging, animation. Shared notes in `references`.
- Roblox (8), from https://github.com/gamedev-skills/awesome-gamedev-agent-skills at 2edd54a2: roblox-luau, roblox-datastores, roblox-ui, roblox-characters, roblox-networking, roblox-physics, roblox-simulator-economy, roblox-studio-workflow. The economy calculator needs Lune, which is not installed.
- Where a skill disagrees with current Roblox docs, follow the docs. Their triangle budgets are generic; check the Roblox mesh limits.

Research notes: [[Texturing]], [[UV Unwrapping]], [[Topology]], [[Style Modeling]], [[Animation Craft]], [[Roblox Clothing]], [[Armor]].

## Anime items research (2026-12-24)
- [[Anime Items Research]]: overview of armor, clothes, hair, faces and accessories for R6 anime items. Groups: [[Anime Armor]], Anime Clothes, Anime Hair, Anime Faces, Anime Accessories.
