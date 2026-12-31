# Mane Sculpting

Study of 2026-12-29 after the failed practice mane (rami: "you didnt learn anything its cut off", "train on sculpting"). **The recipe is not tested on a model yet.** Only the Blender tool table was run.

## What went wrong in Fur_Test_2
- Locks end in flat level cuts and sit in rows, like roof tiles.
- The mane is a narrow strip. The sheet's mane is one wide mass that reaches the shoulders.
- Locks are straight, hard cones, each lit on its own.

## The sheet's mane, measured from the back view
Unit E = distance between the two ear tips.
- Widest about 1.8 E, just above the shoulder tops. Length about 2 E, ending in one V point in the middle of the back.
- Lower half about 1.3 E wide, tapering to the point.
- About 5 short pointed tufts down each side edge, pointing out and down.
- Inside: three nested V shapes of lighter tips. They are mostly paint, not separate plates.
- Shoulder fur is its own thing: small tufts along the shoulder outline.

## Real example looked at
[Werewolf Stylized Animated, by imitate](https://sketchfab.com/3d-models/werewolf-stylized-animated-16cefdf83e5e457eb6e53f1fbd97edb5) (turned in the viewer, front and back): fur is low clumps melted into one body mass, only tips break the outline, the fur detail is painted strokes. No separate cones.

## Order of work (large to small) [S1, S2]
Silhouette and volume first, then the main chunks, then flow inside them, then crevices. No detail before the shape is right. Smooth curves, no copies of one lock, no mirror-perfect look.

Use our own distance field (`sculpt.py`), so no new tool is needed.
1. **Outline.** Write the back-view outline as points in E (above) and a side thickness: thickest at the neck, thinning to the point. Render the flat black shape beside the sheet. Fix until it matches.
2. **Main mass.** One closed cushion over neck and upper back that fills about 80% of the outline and lies on the body.
3. **Flow.** One crown point between the ears. Every lock runs from it down and outward. No lock lies level.
4. **Large locks (about 11: 5 a side and the bottom point).** Centre line is a C or S curve. Flat lens section with a centre ridge; outer tufts 0.6 to 0.8 as thick as wide (rami rejected flat fur before). Radius falls smoothly to a point at the tip. Root starts inside the mass, joined with a wide smooth blend; tip end with a small blend.
5. **Medium forms.** Two V-shaped rows as shallow raised ridges on the mass, not overlapping plates.
6. **Small tufts (10 to 15)** only on the outline. Sizes about 1 : 0.6 : 0.35.
7. **Grooves.** Smooth-subtract thin curves between locks: deepest toward the tip, fading out before the root.
8. **Gray check** with the list below, before any paint.
9. **Low-poly.** AutoRemesher as usual, with sharp edges kept, then pull each tip vertex back to the exact curve end. If tips still go blunt, ask rami before skipping the remesh (vault rule). Guess for the budget: 3,500 to 4,000 triangles a mane, inside 20,000 for the whole wolf. Count the real mane first.
10. **Bake** the dense mesh onto the low one (normal map, AO as a paint mask). Cycles selected-to-active runs headless. Keep the cage extrusion small and check that one lock does not print onto another.
11. **Shade as one mass:** Data Transfer normals from a smooth proxy. Check in Studio that import keeps them (not tested).
12. **Paint:** one dark mass, nested V strokes of light tips, thin dark lines in grooves, the lightning channel down the middle.
13. **Charged twin:** same locks in the same order, lifted and longer, so the swap and the mane bones still work.

## Common mistakes and fixes
| Mistake | Fix |
|---|---|
| Flat cut ends. Likely cause, not confirmed: the tip is thinner than the voxel, or a cut plane trims it | Keep tip radius at least 1.5 voxels while meshing, then pull the tip vertex to the curve end; check any trim |
| Roof tiles | Roots inside one mass; stagger tip heights; no rows |
| Narrow strip | Match the black outline first |
| Hard straight cones, crystal | Curve every lock; taper smoothly; merge roots; one shading for the mass |
| Pinecone (too short and thick) | Longer locks, three sizes |
| Messy | Fewer, larger locks; rotate and check all sides [S1] |

## Checklist before anyone sees a mane
- [ ] Black outline from the back beside the sheet: about 1.8 E wide, 2 E long, ends in one point
- [ ] Every tip ends in a point, no flat cut (check from six views)
- [ ] Every lock bends: its middle is at least 10% of its length off the straight line [our number]
- [ ] No two neighbors with the same size, angle and tip height
- [ ] No lock root or edge of a base visible; `check_holes.py` passes
- [ ] Side view: lies along the back, thickest at the neck
- [ ] Still reads as one mane at 15 and 40 studs
- [ ] Triangle count written down; charged twin has the same locks
- [ ] Fresh blind reviewer, old beside new: "hair or crystal?"

## Muscles, shoulders, hands (same order: block, build, refine)
Our own method, no strong source found for it.
- **Muscles:** one tapered shape per muscle, from where it starts to where it ends. Small blend inside a group. Carve a crease curve at group borders (sharp at one end, fading at the other). Flatten planes with a smooth plane cut.
- **Shoulders:** trapezius slope from the neck, deltoid as a teardrop that points into the upper arm, fur tufts only on the outline.
- **Hands:** rounded box palm, one knuckle ridge, three segments a finger with slightly squared section and wider joints, a thumb pad mass, claws as separate cones. Swell fingers before AutoRemesher, as before.

## Sculpting by script: what runs in background Blender
Run 2026-12-29 on a plain sphere, Blender 5.1.2 Python module in the cloud (rami has 5.1.1; not run on the PC).
| Method | Result |
|---|---|
| Voxel remesh (operator and modifier) | works |
| Metaballs to mesh | works |
| Geometry Nodes: mesh to SDF grid and back | works |
| Multires subdivide, Displace modifier | works |
| QuadriFlow remesh | works |
| Bevel curve with profile and taper (locks) | works |
| Data Transfer of custom normals | works |
| Cycles bake, dense to low | works |
| `sculpt.brush_stroke` | fails: needs a 3D view |
| `sculpt.mesh_filter` | crashed Blender |

So: shape with fields, curves and modifiers, not brushes. Tools that need a brush in hand are out.

## At 100,000+ players
A mane is mesh and textures on each player's device; the server does nothing extra. Keep the triangle budget and share maps. Not load tested.

## Sources
- [S1] [80.lv: Sculpting stylized hair (Dan Eder)](https://80.lv/articles/guide-sculpting-stylized-hair-in-zbrush)
- [S2] [Pablander: Sculpting stylised hair](https://www.pablander.academy/tutorials/sculpting-stylised-hair-in-zbrush)
- [Roblox mesh specifications](https://create.roblox.com/docs/art/modeling/specifications)

Related: [[Creature Workflow]], [[Lightning Werewolf]], [[Topology]]
