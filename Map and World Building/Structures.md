# Structures

Buildings and world structures in our model style. Research 2026-12-23; nothing built.
Tags: [S#] source · [mine] suggestion.

## Carrying the model style over [mine, from [[Creature Style]] and [[Style Modeling]]]
| Trait | On a building |
|---|---|
| Smooth chunky shapes | thick walls, beams, rounded stone blocks; bevelled edges; no thin sticks |
| Curves and points | curved roofs with upturned tips, horns on gates |
| One repeated clump | roof tiles or stone blocks in big overlapping layers, like the fur clumps |
| Flat cel colour | 3 values per material, shadow shapes painted under eaves and in joints |
| One accent glow | windows, runes, lanterns |
| Readable silhouette | tell a shop, smith or guild hall apart by roof shape alone |

Crimson and black stay for the hound and scythe families or a region; each area gets its own accent.

## Build modular [S1]
- A kit of pieces on a fixed grid (wall, corner, door, window, roof, stairs, pillar) with pivots placed for snapping. Set the grid from the R6 player's size; door about 8 studs high, walls 16 [mine, test].
- Textures: tileable for walls and ground; shared sheets per material; windows, doors and glow parts together so they share one emissive map.
- Reuse pieces for new looks; players do not notice.

## Stylized painted surfaces [S2]
One creator paints a brush-stroke texture outside Studio (a grey version, tinted in Studio) and layers it on simple parts, with shapes made in Blender. Matches our painted look.

## Kit rules from Skyrim and Roblox [S3, S4]
- Pick one footprint; sub-kits use multiples of it or loops will not close. [S3]
- Snap as large as possible so mistakes show. [S3]
- Keep pieces inside the footprint; put the pivot at ground level and settle it early, since changing it means fixing every placed copy. [S3]
- Stress test: loop the kit, stack it, build odd rooms. Fix the grid rather than adding patch pieces. [S3]
- Break repetition: variants numbered 01/02, tint and trim swaps, grime decals, props. [S3, S4]
- Roblox's sample kit snaps at 7.5 studs and 45 degrees, pivots at a consistent lower corner. [S4]

[mine] Start at a 7.5 or 8 stud grid and check it with the R6 character before modelling many pieces.

## One trim sheet per building family [S5]
A video builds a whole stylized house from a single material:
- Decide every part first (planks, metal, windows, flags, plants, glow bits) and lay them on one square sheet; adding parts late means rearranging it.
- Give the most texture space to what is seen most (walls, planks).
- Make repeating strips tileable and sculpt them with tiling on; bake the sculpts down to flat planes, then paint. A colour-ID map per piece makes the painting masks.
- Build walls, pillars, windows, doors, roof and stairs from strips of that sheet, keeping pieces a similar width so they snap.
Stills show the sheet itself: chunky roof shingles and planks with painted cracks, each a separate strip.
[mine] Fits us well: one sheet per area, one texture in memory for many buildings.

## Critique a stylized building drew on Polycount [S6]
Too many straight lines (bend them); add secondary details such as chimneys or carved heads; make it obvious what the building is; vary planks and posts instead of copies; avoid very dark or very bright colours; meshes should join the way a real building would.

## Block out with a character [S7]
Stills from a house tutorial: a character figure stands beside the grey blockout from the start, and timber frames are added as separate simple beams before any texture.

## Sources (videos: captions only, not watched)
- [S1] [Modular 3D Assets Tips](https://www.youtube.com/watch?v=UFzhgpyx3uM)
- [S2] [Stylized tutorial for Roblox Studio](https://www.youtube.com/watch?v=YG-IZoKAaQI)
- [S3] [Skyrim's modular level design](https://gamedeveloper.com/design/skyrim-s-modular-approach-to-level-design)
- [S4] [Roblox: assemble modular environments](https://create.roblox.com/docs/tutorials/use-case-tutorials/modeling/assemble-modular-environments)
- [S5] [Video: large models from one material](https://www.youtube.com/watch?v=INSWBAWP0_Q) (captions and stills)
- [S6] [Polycount: stylized building critique](https://forums.polycount.com/t/stylized-building/160505)
- [S7] [Video: stylized house in Blender](https://www.youtube.com/watch?v=isMOTRJ-EIU) (stills only, no captions)

Related: [[World Building]], [[Texturing]]
