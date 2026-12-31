# Anime Items Research

**Paused (rami, 2026-12-24):** on hold until the scythe is finished.

Overview for the anime-style character items: armor, clothes, hair, faces and accessories (rings and the like). Research 2026-12-24, by the research thread on Haiku 5.5. **Nothing built, nothing changed in Studio, nothing bought or downloaded.**
Tags: [S#] source · [mine] our suggestion · [seen] from stills or captions we looked at · [check] unconfirmed.

Read first: Game Style, [[Creature Style]], [[Style Modeling]], [[Research Workflow]].

## Video examples rami sent (first, as rami asked)
Only stills were taken, close together, from the desktop browser. Captions were not read for these. Treat them as style examples, not facts about the games.
- **Armor, The Forge (rami named the game as the armor example, see below)**. Not yet seen; see the group notes.
- [New ROBLOX Armour (short 0ObHsMzlyv4)](https://www.youtube.com/shorts/0ObHsMzlyv4) [seen, 1 still]: a torso armor shown alone on a purple gradient. Stacked ribbed shoulder plates with fin-like ridges, dark gunmetal with worn scratched edges, a chest plate with a grated mesh panel, a teal inner collar. A hard, chunky look: the shoulders carry the silhouette, the chest holds the detail. Good for our rigid-piece armor ([[Armor]]).
- [From Patched Clothes to Guard Armor (short eC7NiH4VuIM)](https://www.youtube.com/shorts/eC7NiH4VuIM) [seen, 2 stills]: the same character, first in worn clothes (patched shirt and trousers, brown patches, layered rags), then in guard armor (a helmet with a blue plume, blue and white plates, gold trim, a cape or sash). It shows a clear tier jump, from cloth to plate, with the same body. Matches our tier plan in [[Armor]].
- [Stop making bad Roblox clothes, do this instead (short bT8HZ17E3I8)](https://www.youtube.com/shorts/bT8HZ17E3I8) [seen, 1 still]: a Blender tutorial on a standard R6 body, the six-block base. Clothes method for R6 (Anime Clothes).
- [Making Dragon Ball SSJ3 Hair in Roblox (short zKBTpFIq_g8)](https://www.youtube.com/shorts/zKBTpFIq_g8) [seen, 1 still]: a Blender tutorial on a standard R6 body. The head is a rounded block and the hair is a separate blocky spike shape stuck out from the back of the head. Hair method for R6 (Anime Hair).
- [Making Sung Jin-woo's outfit in Blender (short N5hp-qRqgYU)](https://www.youtube.com/shorts/N5hp-qRqgYU) [seen, 1 still, Blender tutorial, not The Forge]: a Roblox dev builds a Solo Leveling outfit. The still shows a chest piece made from a subdivided block with rounded edges and a side plate. Method example for rigid pieces ([[Armor]]).

## What rami should know (short)
- The style that matches our hellhound standard: chunky plates, rounded edges, flat colour and a clear dark outline. The stills above fit that (chunky shoulders, flat metal, dark edges). Not checked: how much outline there is.
- **Characters are R6** (decided by rami, 2026-12-24). The docs notes below are about R15-only features that do not carry over.  The official docs we fetched cover layered accessories and face accessories only with R15 rigs. Rigid accessories are not tied to a rig in the docs page we read, but the page never names R6. See [[Roblox Clothing]] and [[Armor]].

## Groups
- [[Anime Armor]] (The Forge main example, the armor videos)
- Anime Clothes
- Anime Hair
- Anime Faces
- Anime Accessories (rings)

## At 100,000+ players [mine + docs]
Official docs give example numbers only, not limits for avatars: a baseline device "below 1,000 draw calls and 1,000,000 triangles" is an example, not a rule. Roblox names `Workspace.EnableSLIMAvatars` and the `SLIM` level of detail for crowds. Keep it low: reuse one mesh and one texture per item across players, keep the piece count per character low, and use SLIM far away. Not load tested. See the Performance section of each group note.

## Open choices for rami
1. Armor look: plates with glow (high tiers) or cloth first?
2. Hair: chunky anime spikes as one rigid piece per style, or layered? (Not researched well yet, see Anime Hair.)
3. Rings: oversized and glowing, or inventory-only? (See Anime Accessories.)

## Sources
- [S1] [Rigid accessory specifications](https://create.roblox.com/docs/avatar/rigid-accessories/specifications) (fetched 2026-12-24 through the cache: triangles, texture size, Classic size table)
- [S2] [Layered accessories](https://create.roblox.com/docs/avatar/layered-accessories) (fetched: no R6 or R15 statement)
- [S3] [Create face accessories](https://create.roblox.com/docs/avatar/facial-animation/creating-face-accessories) (fetched: R15 rigs only)
- [S4] [Design for performance](https://create.roblox.com/docs/performance-optimization/design) (fetched: example numbers, SLIM avatars, reuse meshes)
- [S5] [The Forge armor recipes (ProGameGuides)](https://progameguides.com/roblox/the-forge-best-armor-recipe-ores-runes-traits/) (fetched: stats only)
- [S6] [All 15 armors in The Forge (NerdSchalk)](https://nerdschalk.com/all-15-armors-in-the-forge-roblox/) (fetched: the 5 families, no looks)
- Video stills: all five shorts above, one or two stills each. Captions not read.

Related: [[3D Modeling]], Game Style, [[Armor]], [[Roblox Clothing]]

## Second pass (2026-12-24, coordinator's check)
Seven videos from rami, all looked at from stills (captions not read). Per video: what it shows, its kind, what we take from it.
| # | Short | Shows | Kind | What we take |
|---|---|---|---|---|
| 1 | [0ObHsMzlyv4](https://www.youtube.com/shorts/0ObHsMzlyv4) | torso armor on a purple backdrop: stacked ribbed shoulders, dark metal, grated chest panel | armor (chest + shoulders) | plates with ridges carry the silhouette; one detail panel |
| 2 | [eC7NiH4VuIM](https://www.youtube.com/shorts/eC7NiH4VuIM) | same character, worn patched clothes → guard armor with blue plume, trim and cape | clothes → armor tiers | the tier jump is in silhouette and colour, not detail |
| 3 | [N5hp-qRqgYU](https://www.youtube.com/shorts/N5hp-qRqgYU) | Blender build of a Solo Leveling outfit, subdivided block with rounded edges | method (armor/clothes) | block, round edges, add plates |
| 4 | [bT8HZ17E3I8](https://www.youtube.com/shorts/bT8HZ17E3I8) | clothes built on the standard six-block R6 body | clothes (R6 method) | R6 base is the test body |
| 5 | [zKBTpFIq_g8](https://www.youtube.com/shorts/zKBTpFIq_g8) | Dragon Ball SSJ3 hair in Blender on the R6 head: rounded head, blocky spike shapes at the back | hair | spikes as a few simple blocks |
| 6 | [2RpT2H5IsJE](https://www.youtube.com/shorts/2RpT2H5IsJE) | "Making Roblox Accessories for Robux": a rounded hood with pointed ears on a cylinder neck | head accessory (hood/ears) | hood-and-ears as one rigid head piece |
| 7 | [T-Yj2HhSbNs](https://www.youtube.com/shorts/T-Yj2HhSbNs) | five grey samurai helmet sculpts (mask faces, horn or wing crests, side straps), titled "BW Terrain & Forge" | helmet sculpts | helmet shape language; [check] it is not the Roblox game |

**Gear slots (checked the vault):** no slot list exists yet. [[Inventory]] has only equip rules (items are data, only equipable items go on the hotbar) and rarities (Common to Exclusive). [[Progression and Crafting]] has 6 gear tiers, forged +0 to +10. So item kinds should be: helmet, chest, legs, hair, face, hood, back (cape), shoulder, waist and small accessories, to be agreed with rami.

**Open:** rings, earrings, necklaces, masks, belts, scarves and capes: see Anime Accessories.
