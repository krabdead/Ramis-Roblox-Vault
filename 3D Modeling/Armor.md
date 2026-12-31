# Armor

3D armor in our style, on R6. Research 2026-12-23; nothing built.
Tags: [S#] source · [mine] suggestion · [check] unconfirmed.

## Build approach [mine]
R6 has six rigid boxes and no elbows or knees, so armor can be **rigid pieces, one per body part**, welded on: helm (Head), chest and back and belt (Torso), pauldron and gauntlet (each arm), greave and boot (each leg). No rigging or cages needed.
- One piece spanning two parts will tear apart when they move. Keep each piece on one part.
- Leave gaps at shoulders and hips; check against walk, run, jump and the scythe clips, which twist the torso.
- The scythe rests on the back: back pieces and capes must leave room ([[Scythes]]).

## Budgets
- Rigid accessories: **4,000 triangles at most** (Roblox's own spec) and Marketplace textures up to 2048 [S2]; game MeshParts may go to 20,000, far more than needed.
- Aim [mine]: 500 to 1,500 per piece, **4,000 to 6,000 for a full set**.
- One texture per set (512, or 1024 for top tiers). Spend triangles on the outline. [S1]
- Quads while modelling, then count after triangulating. [S1]

## Style [mine]
Thick curved plates that overlap like the hound's fur clumps, rounded edges, one glow spot set, painted shadows under each plate. Helm and shoulders carry the silhouette; they tell sets apart. 

## Tiers [mine]
Low tiers: cloth and leather, no glow. Middle: plates, one accent. High: bigger silhouette, glow mask, later a small [[Aura VFX]].

## At scale [mine]
Armor is seen on every player at once. Reuse the same mesh ids across players, keep the piece count per character low (parts add draw and weld cost), and simplify far away. Not load tested.

## How others attach armor [S3]
One Accessory per piece: a handle part whose attachment matches one on the character, the other parts welded to it (not anchored, not nested), equipped with `Humanoid:AddAccessory`. A DevForum answer says Dungeon Quest works this way.

## Readability [S4]
Settle the big silhouette zoomed out before details. Put dense detail where the eye should go (chest, shoulders) and leave calves and forearms calm. Small details must not break the big shape.

## Fit sizes [S2]
The same spec page limits size by body type; its "Classic" column (closest to blocky) allows a back item of 10 x 7 x 4.5 studs and a waist item of 4 x 3.5 x 7. These apply to Marketplace items, not to parts our own game welds on. [mine for the last sentence]

## A creator's R6 armor method [S5]
Captions of the first part, plus stills.
- Draw or find a reference and split it into **six parts**: head, torso (with the waist), two arms, two legs (boots belong to the leg).
- Start each part as a cube scaled to just fit the limb; "keep it streamlined".
- Mirror modifier; bevel with 1 or 2 segments (2 for smoothness without waste); shade smooth; delete the hidden bottom faces; merge by distance.
- Depth comes from **layering**: overlapping flaps, a crease that juts out, a second shoulder layer. Without it a piece looks plain.
- Stills: flat grey forms built over the blocky body with the reference drawing beside it.
[mine] This matches our rigid-piece plan. Our style adds thicker, curved overlaps.

## Sources
- [S1] [Accessory performance guide (Nilo, third party)](https://nilo.io/articles/roblox-accessory-performance-requirements)
- [S2] [Rigid accessory specifications](https://create.roblox.com/docs/avatar/rigid-accessories/specifications)
- [S3] [DevForum: armors like in Dungeon Quest](https://devforum.roblox.com/t/850640)
- [S4] [80.lv: shape language and readability](https://80.lv/articles/character-design-shape-language-and-readability/)
- [S5] [Video: making Roblox armor in Blender](https://www.youtube.com/watch?v=NpZGeRab2Q0) (captions part, stills)

Related: [[Roblox Clothing]], [[Style Modeling]], [[Weapon Workflow]]
