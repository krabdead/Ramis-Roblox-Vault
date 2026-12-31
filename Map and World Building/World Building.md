# World Building

Map, terrain and props for Roblox in our style. Research 2026-12-23; no map built.
Tags: [S#] source · [mine] suggestion.

## Order [S1, mine]
1. Reference pictures: one for **shape**, one for **style**. [S1]
2. Map plan on paper: spawn town, areas by player level, boss and raid places, landmarks visible from far.
3. Grey blockout with simple parts; walk it with a character; check room to move and fight.
4. Terrain shape, then detail. Curve things; nothing in nature is straight. [S1]
5. Hide the edge of the world with cliffs and far scenery. [S1]
6. Lighting last, tested on a phone.

## Terrain choice [mine]
| Option | For | Against |
|---|---|---|
| Roblox Terrain | fast, large, built-in water | its materials look unlike our flat cel paint |
| Mesh or part terrain from our kit | matches the style | more work, more care for parts |
Decided (rami, 2026-12-25 ("yes but i dont want to use roblox terrain"): the map is put together in Studio from separate pieces made in Blender, with NO Roblox Terrain.) Likely answer no longer applies: no Roblox Terrain at all. Ground, hills and water are pieces and parts in Studio. Older text below kept for the record. **Test a small scene both ways; rami picks.** One video argues against Terrain but had no usable captions, so its reasons are unchecked.

## Performance (Roblox docs) [S2, S3]
- StreamingEnabled on. Suggested: ModelStreamingBehavior Improved, StreamOutBehavior Opportunistic, min radius 64, target 1024, integrity PauseOutsideLoadedArea.
- Upload each mesh once and duplicate it, so copies batch into one draw call. Do not import whole maps as unique meshes.
- LevelOfDetail SLIM for distant models; RenderFidelity Automatic or Performance.
- CollisionFidelity Box for small parts; no CanCollide, CanTouch or CanQuery on decoration; anchor it.
- CastShadow off on small or distant parts; few lights; avoid stacked transparency.
- Textures: 512 at most for most, 256 for small; one texture tinted by SurfaceAppearance.Color for variants.

## At 100,000+ players [mine]
They are spread over many servers, often with separate places per region or raid. Each server holds one map; streaming keeps each phone's memory low. Guild and leaderboard data are outside the map design. Not load tested.

## Making a map readable and worth walking [S4, S5]
- Five things players use to build a mental map: **paths, edges, districts, nodes, landmarks**. Roads lead to places; rivers and cliffs separate regions; each region has its own character; settlements sit along paths with a landmark near them. [S4]
- Keep at least two or three points of interest visible from most spots, each offering something different; do not put the same activity back to back; give each more than one way in. [S5]
- Breath of the Wild shows a new point of interest about every 40 seconds. [S5] [mine] Our R6 run speed and server size set our own spacing; measure it in the blockout.
- Capping how far you can see helps both mystery and performance. [S5]

## Stylized trees and bushes [S6]
- Paint a white cluster of leaf shapes on a transparent PNG; put it on a plane; copy and rotate the plane into a round clump.
- Soft lighting: copy the normals from a sphere onto the clump (Blender Data Transfer), so the top reads light and the underside dark. Make face directions consistent.
- In Studio: SurfaceAppearance with the texture as ColorMap, AlphaMode Transparency, DoubleSided on, a white RoughnessMap to remove shine, colour set by tint.
- Dark outlines on leaf edges come from the transparent pixels' colour; the video fixes it with a third-party program (PixelFix). Do not install it without rami's OK.
- [mine] Transparent leaf cards overlap a lot, which costs phones. Keep clumps small, use few planes, and test.

## Sources (video captions only, not watched)
- [S1] [Environmental art building tutorial](https://www.youtube.com/watch?v=-DoOf32pkPo) (first part)
- [S2] [Roblox: improve performance](https://create.roblox.com/docs/performance-optimization/improve)
- [S3] [Roblox: instance streaming](https://create.roblox.com/docs/workspace/streaming)
- [S4] [Realism and legibility in open world level design](https://gamedeveloper.com/design/realism-and-legibility-in-open-world-level-design)
- [S5] [The points-of-interest diversity rule](https://medium.com/my-games-company/how-to-make-an-exciting-open-world-the-pois-diversity-rule-90de6d748eac)
- [S6] [Video: stylized trees and assets](https://www.youtube.com/watch?v=0_lkryX-CgM) (captions and stills)

Related: [[Structures]], map building
