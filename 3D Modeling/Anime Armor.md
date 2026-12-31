# Anime Armor

**Paused (rami, 2026-12-24):** on hold until the scythe is finished.

Research 2026-12-24. Main example: **The Forge** (Roblox), named by rami. Nothing built, nothing copied.
Tags: [S#] source · [seen] stills · [mine] suggestion · [check] unconfirmed.

## The Forge: what we know
- Armor is made in pieces: **helmet, chestplate, leggings**. Each piece covers one body part: head, torso, legs. This matches [[Armor]]: one piece per body part. [S5]
- The game lists **15 pieces in five families**: Light, Medium, Samurai, Knight, Dark Knight, each with a helmet, chestplate and leggings. The family grouping is from the page, not a game name. [S6]
- Tiers: light keeps you agile with less protection, medium balances, heavy protects more and is slower. [S6]
- Stats in the game (defense, vitality, movement, dodge, burn) come from the recipes, not the look. [S5]
- A Winter Update "Viking-inspired heavy armor" set is **purely cosmetic**. [S5]
- **Not checked:** colours, shapes, outlines, glow, and which pieces have helmets that cover hair. The Samurai pages on the guide sites link screenshots we did not open.
- Videos: rami's shorts [seen] are the best look we have, see [[Anime Items Research]]. A search for The Forge armor showcase videos did not load in the desktop browser, so no video of the game itself yet.

## Look to copy from the stills [seen + mine]
- Chunky, stacked **shoulder plates with ridges** (the 0ObHsMzlyv4 torso): the shoulders carry the silhouette.
- Flat dark metal with scratches at the edges, and one lighter panel (a mesh grate, or a glowing crest) for the detail.
- Tiers jump in silhouette and colour, not in detail: cloth → plate with a plume and trim ([[eC7NiH4VuIM]] style).
- One accent colour per set (the blue and gold guard set).

## Pieces for R6 [mine]
R6 has six rigid parts, so armor is rigid pieces, one per part ([[Armor]]):
- Helmet on Head: a shell plus a plume or crest. Keep it clear of the head's hair area (Anime Hair).
- Chest on Torso, with a back plate and a belt. Shoulder pauldrons on each arm, with the spiky ridges as separate small pieces so they stay in the big shape.
- Leg pieces on each leg; boots belong to the leg.
- Keep the scythe's back carry in mind: back pieces must not cover the hold ([[Scythes]]).

## Method [S7 from the Solo Leveling video, seen 1 still]
Start with a subdivided block, round the edges, then cut the plates. Stay on quads and count triangles after. Method and budgets are in [[Armor]] and [[Topology]].

## Budgets [docs, S1]
- Rigid accessory: one mesh, **4,000 triangles at most**, texture up to **2048** on Marketplace.
- Typical counts [mine, not a rule]: the count depends on how complex the item is. A simple plate can be a few hundred triangles, a detailed one several thousand. One texture of 512 or 1024 per set.
- Size check (Classic table): Back 10 × 7 × 4.5 studs, Waist 4 × 3.5 × 7, Shoulder 3 × 3 × 3. Keep big pieces inside these.

## Moving [mine]
Rigid pieces on R6 weld to one part, so they do not bend. Leave gaps at shoulders and hips. Check the walk, run, jump and scythe clips for clipping ([[Animation Craft]]).

## At 100,000+ players [mine + docs]
One mesh and one texture per set, reused by all players. Few pieces per character (each adds cost). Use SLIM far away (`Workspace.EnableSLIMAvatars`). Not load tested.

## Sources
- [S1] [Rigid accessory specifications](https://create.roblox.com/docs/avatar/rigid-accessories/specifications)
- [S4] [Design for performance](https://create.roblox.com/docs/performance-optimization/design)
- [S5] [The Forge armor recipes (ProGameGuides)](https://progameguides.com/roblox/the-forge-best-armor-recipe-ores-runes-traits/)
- [S6] [All 15 armors in The Forge (NerdSchalk)](https://nerdschalk.com/all-15-armors-in-the-forge-roblox/)
- [S7] [Making Sung Jin-woo's outfit in Blender (short)](https://www.youtube.com/shorts/N5hp-qRqgYU) (1 still)

Related: [[Armor]], [[Anime Items Research]], [[Roblox Clothing]], Anime Hair

## Second pass (2026-12-24): The Forge sets
Sources: [BloxInformer The Forge armor](https://bloxinformer.com/wikis/the-forge/armor/) and [PCGamesN](https://www.pcgamesn.com/the-forge/armor). Both give pieces, craft chance and stats, **no looks**. Looks are unverified.
- **Light** tier: Light set (helmet 1/1, chest 1/3, legs 1/2 chance); Ninja set (headgear, armor, leggings; island 4 only).
- **Medium** tier: Medium set (1/1, 1/3, 1/2); Samurai set (same chances); Viking set (each 1/4, cosmetic per [ProGameGuides](https://progameguides.com/roblox/the-forge-best-armor-recipe-ores-runes-traits/)); Rootguard set (each 1/2, island 4 only).
- **Rarity** here is the craft chance: the rarer sets have a lower chance (1/8 down from 1/1). Heavy tier is the strongest by stats, per the guides.
- Not in any text read: colours, outlines, glow, trim, layers, helmet vs hair. PCGamesN says Samurai is a rarer form of the Medium pool and Knight and Dark Knight rarer forms of Heavy. A YouTube search for Forge armor showcases did not load in the desktop browser.
- Helmet sculpt examples from rami's sixth-video set [seen, 1 still, T-Yj2HhSbNs]: grey samurai helmets with mask faces, horn or wing crests and side straps. Likely a sculpt pack, not the Roblox game [check].

## Method check (2026-12-24)
- Blender build from a block, rounded edges, plates added (the Solo Leveling short, [seen]).
- Roblox hard limits: rigid accessory **single mesh, 4,000 triangles, texture 2048 on Marketplace** [S1]. Everything below that is ours to choose by complexity.

## Group 1 video log (2026-12-24, third pass, watched from the desktop browser)
Stills only, captions read when on screen. Length from the Shorts player (not measured).
- **New Armor The Forge Showcase: Dreadhorn (Heavy Armor)** (youtube.com/shorts/pJb71slWFEs, by @erumachi, 11K views). Full set on a moving character, 4 stills over about 8 s. What I saw: a horned helmet with a glowing visor, a chest plate with a large diamond gem and layered ridges, a waist skirt of plates, shoulder pads with spikes, and leg plates with diamond-shaped knee caps. Colour changes between frames: blue glow in the first frame, purple in later ones, so the colour is an effect or a variant. Outline: a dark edge line on each plate. Layers: chest over waist, plates stacked. **R6 or R15: not settled**; the limbs in the stills are blocky and the joints are hidden by the armor.
- **The BEST ARMOR SET In The Forge** (youtube.com/shorts/j0wk2WFPeK4). UI only: the Forge shop panel shows the **Dreadturn Set** (Helmet, Chestplate, Leggings). Narration: "the new best armor set in the Forge." No character view, so no shape read.
- **the forge best armor / ore combination** (youtube.com/shorts/AnXxUwi0cYk, @DaoaBlox). A character in white and blue armor with horns and glowing blue gauntlet hands, in a snow scene. The frame is too low-res to read the shapes. Colour: pale ice-blue and white.

**Gaps:** only one video shows a character in full armor in motion. Five sets are not yet described from pictures. R6 or R15 not settled from motion. Longer Forge videos were not reached (the search page loads on the second or third try).

## Limits (2026-12-24, checked in Roblox docs; to be tested in Studio)
- **4,000 triangles, rigid accessory** [docs: Rigid accessory specifications]: "Rigid accessories can't exceed 4k triangles." No Marketplace qualifier on that page. Our pieces are plain meshes welded by our own code, not Marketplace accessories, so this may not apply. **To be tested in Studio.**
- **20,000 triangles, individual mesh** [docs: Modeling specifications]: "Individual meshes can not exceed 20,000 triangles." This is the limit for a mesh in general, the closer fit for our code-attached pieces. **To be tested in Studio.**
- **2048 × 2048 texture, Marketplace** [docs: Rigid accessory specifications]: scoped to Marketplace assets only.
