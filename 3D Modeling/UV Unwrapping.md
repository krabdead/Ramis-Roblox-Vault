# UV Unwrapping

Research 2026-12-23. Nothing here has been tested on our models. Videos were read as captions plus, in the second pass, sampled still frames; none was played through.
Tags: [S#] source · [mine] our idea, test it · [ours] already true in our files · [check] not confirmed.

## Roblox rules
One UV set, everything inside 0 to 1, overlaps allowed, UV textures up to 1024 listed. [S1]

## Order of work [mine]
1. Freeze the shape and triangle count. Changing them breaks UVs.
2. Delete hidden faces. Apply scale.
3. Mark seams. 4. Unwrap. 5. Check stretch with a checker texture. 6. Set sizes. 7. Pack. 8. Bake a test and look from far.

## Seams
- Hide them: underside, inner legs, back edge of blades, under fur clumps and wraps, where colour changes anyway. [mine]
- A few extra seams are better than stretching. [S2]
- Never down the middle of a face. [mine]
- In flat cel paint a seam is invisible if both sides have the same flat colour. It shows where a gradient or line crosses it. [mine]

## Unwrap methods in Blender [S3]
| Method | Use for |
|---|---|
| Unwrap, Angle Based | organic bodies with marked seams |
| Unwrap, Minimum Stretch (SLIM) | when Angle Based stretches |
| Follow Active Quads | strips: handles, straps, chains, wraps. Needs quads; straighten the first face |
| Smart UV Project | quick, many islands. Used on the hellhound [ours], fine there because paint was computed from 3D positions |
| xatlas [S4] | automatic charts and packing |

**xatlas vs hand seams [mine]:** xatlas is right when the texture is painted by script or baked from 3D, so seam places hardly matter. It does not let you choose seams or make left and right share one area. For hand-drawn lines, mirrored halves or gradients, mark seams in Blender instead. [[3D Tools]] says to use xatlas; keep that for scripted paint and ask rami before changing the rule.

## Straighten and orient [mine]
- Make stripes straight: handles, blades, wraps, trim as rectangles. Straight edges do not show jagged pixels. Guilty Gear draws its inner lines this way. [S5]
- "Up" on the model = up in the texture, so gradients are simple.
- Live Unwrap with pinned points straightens a seam. [S2]

## Texel density
Pixels per stud = texture size x (island size in UV) / (size in studs).
- Roblox's suggested sizes work out to about 26 to 51 px per stud (256 for 5 studs, 512 for 10 or 20). [S1, my sum]
- Aim about 50 on weapons and pets, 25 to 40 on mounts and bosses. [mine]
- Faces and weapon heads may get 1.5x. Undersides 0.5x. Otherwise even (streaming works better that way). [S6, mine]
- In Blender: Average Islands Scale, then scale focal islands up, then Pack. [ours on hellhound for the first step]

## Padding (stops bleeding)
- Cause: smaller mip versions of the texture mix neighbouring islands. [S7]
- Forum advice differs (16 to 32 px bake margin, or about 4 px gaps at 512). [S7]
- Pick [mine]: at 1024, 8 px between islands and 8 px bake dilation; at 512, 4 px. Flood the empty space with the nearest colour, never black.
- As a pack margin fraction: 8/1024 = 0.008. The hellhound used 0.004 (about 4 px at 1024) [ours]; look for seam lines at distance.

## Sharing space
- Mirror symmetric halves onto one area (hellhound does) [ours]. Not across markings, text or a one-sided scar.
- Repeated pieces (teeth, claws, chain links, spikes) stack on one island.
- Flat single colours can all point at tiny colour swatches in one strip (hellhound eyes, teeth, claws) [ours].

## xatlas notes
`vmapping, indices, uvs = xatlas.parametrize(verts, faces)` [ours]. For padding and size use `xatlas.Atlas()`, `add_mesh`, `generate(chart_options, pack_options)`; `atlas.utilization` reports how full it is. [S8] Python field names (checked in the binding's source [S10]): `padding`, `resolution`, `texels_per_unit`, `bilinear`, `rotate_charts`, `bruteForce`, `blockAlign`; charts: `max_cost`, `max_iterations`, `normal_seam_weight` (above 1000 fully respects hard-edge seams). `vmapping` splits vertices: carry weights and normals across through it.

## Deeper pass: a full game-ready unwrap (video, captions only) [V1]
1. Apply scale and rotation on every object.
2. Put a colour-grid checker on everything.
3. Seams on hidden places and sharp edges, where real objects would have a joint. Open tubes with one straight seam.
4. Symmetrize, unwrap (Conformal most of the time), turn on the stretch overlay, add seams where it shows.
5. Align islands upright; make hidden islands smaller.
6. One texel density for all (the free Texel Density Checker add-on; not installed here).
7. Pack with **rotation off** so orientation survives. They got 61% used by packing and 69% after hand moving.
8. Repeated parts (bolts): stack them, unless the repeat would be obvious.

On DevForum: keep UVs slightly inside the texture edge; on the very edge they wrap and show a thin line. [F1]

- [V1] [How I UV Unwrap for Game Ready Models](https://www.youtube.com/watch?v=Lcjg3gWPrJc) (captions read to 13,000 characters, not watched)
- [F1] [DevForum: mesh texture edge bleed](https://devforum.roblox.com/t/mesh-texture-edge-bleed/3044362)

## Second pass: seen in video stills and on Polycount
- The valve video's checker shows what "done" looks like: squares the same size on every part, upright; pipes cut into straight strips, caps as discs. [V1]
- UVs should be readable by a person: upright, parts grouped. Padding matters because the texture gets shrunk. [F2]
- When a mesh cannot fill the sheet, pack by hand and flip tapered pieces against each other rather than adding seams. [F3]
- **xatlas options, from its own header** [S9]: ChartOptions `maxIterations`, `maxCost`, `normalSeamWeight`; PackOptions `padding`, `resolution`, `texelsPerUnit`, `bilinear`, `rotateCharts`, `bruteForce`.

- [F2] [Polycount: UV layout](https://polycount.com/discussion/237161/uv-layout)
- [F3] [Polycount: filling UV space vs texel density](https://polycount.com/discussion/231919/filling-uv-space-vs-texel-density)
- [S10] [xatlas-python options source](https://github.com/mworchel/xatlas-python/blob/main/src/options.cpp)
- [S9] [xatlas.h](https://github.com/jpcy/xatlas/blob/master/source/xatlas/xatlas.h)

## Checklist
- [ ] Checker squares look even and square
- [ ] No overlaps except intended
- [ ] Gaps meet the padding rule
- [ ] Seams hidden from the player's camera
- [ ] At least 70% of the sheet used [mine]

## Sources
- [S1] [Roblox texture specifications](https://create.roblox.com/docs/art/modeling/texture-specifications)
- [S2] [Blender Studio UV guide](https://studio.blender.org/blog/a-uv-unwrapping-guide)
- [S3] [Blender manual, UV operators](https://docs.blender.org/manual/en/latest/modeling/meshes/editing/uv.html)
- [S4] [xatlas](https://github.com/jpcy/xatlas)
- [S5] [Guilty Gear Xrd slides](https://www.ggxrd.com/Motomura_Junya_GuiltyGearXrd.pdf)
- [S6] [Roblox texture streaming](https://devforum.roblox.com/t/introducing-texture-streaming/4144855)
- [S7] [Forum: texture bleeding](https://devforum.roblox.com/t/texture-bleeding-importing-from-blender-to-roblox/4750687)
- [S8] [xatlas-python](https://github.com/mworchel/xatlas-python)

Related: [[Texturing]], [[Topology]], [[3D Tools]]
