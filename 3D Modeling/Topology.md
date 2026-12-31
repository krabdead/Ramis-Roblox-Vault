# Topology

Quad topology and clean meshes. Research 2026-12-23. Nothing here has been tested on our models.
Tags: [S#] source · [mine] our idea, test it · [ours] already true in our files.

## The idea
- **Work in quads**, deliver triangles. Quads make loops, clean weights and UV strips easy. The game draws triangles, so our budgets count triangles.
- **Triangulate yourself before export** (Triangulate modifier, or Ctrl+T), so the diagonals you weighted are the ones in game. [mine]
- Triangles are fine in rigid or hidden places; no n-gons on anything that bends. [S1, S2]
- Roblox: 20,000 triangles per mesh, watertight, no zero thickness, quads where possible. [S3]

## Words
- **Edge loop:** a ring of edges round a limb, mouth or eye.
- **Pole:** a vertex with 3 or 5+ edges. Needed to turn loops.

## Rules
- Loops run around the direction of bending. Quads about even and near square. [S1]
- **Poles:** few; 3 and 5 only, avoid 6+. Put them on flat or hidden places (armpit, between legs), never on the inside of a joint, a mouth corner or a knee corner. [S1, S2, S4]
- **Joints:** elbow and knee 3 loops (centre on the pivot), shoulder and hip 4+, ankle 2, knuckle 2. Closer loops on the inside of the bend, wider outside. [S2, S4]
- Add loops only where a full bend test collapses. [S2]
- **Mouth:** rings round the opening, joined to lines from nose to mouth corner. **Eyes:** rings round the socket, enough for lid thickness. [S2]
- **Tail or tentacle:** 2 to 3 loops per bone, 8 to 10 sides. [mine]
- **Silhouette first:** spend triangles where the outline is seen; flat areas get few. [S4, mine]
- **Blades and rigid gear:** triangles are fine; add a small bevel or a supporting loop only on edges that catch light. [mine]

## Where we are
Our creatures are built as a distance field, meshed by OpenVDB and thinned with Decimate, not quads [ours, [[Creature Workflow]]]. It worked for the hellhound because the shading comes from the field and the look hides it. The cost: joints fold less cleanly (the sleep pose needed helper bones), and UVs come out fragmented.

## Three ways to get quads [mine]
| Way | For | Cost |
|---|---|---|
| Build from loops (tubes for legs, tail, neck, joined to the body) | new creatures and armour | more script or hand work, best deformation |
| AutoRemesher then check | rocks, static props, a first pass | loops do not follow joints; MIT, installed, only tested on a cube ([[3D Tools]]) |
| Keep sculpt and Decimate | non-bending props | cheapest, no quads |

AutoRemesher options seen: `--target-quads`, `--edge-scaling`, `--sharp-edge`, `--smooth-normal`, `--adaptivity`, `--anisotropy` (the page does not explain them). [S5]
`--target-quads 4000` gives about 8,000 triangles.

**Suggested test [mine, needs rami's yes]:** one hellhound front leg made three ways (today's decimated, AutoRemesher, hand loops), bent to the sleep pose, pictures side by side.

**Tested on the [[Lightning Werewolf]] (2026-12-29):** planned rings shot onto the clay gave 20 crushed edges in a full bend, AutoRemesher plus cut grooves gave 149. Never cut grooves into skin that bends.
**For animated creatures I'd pick loop-built limbs**, keeping the sculpted field for head and fur clumps. rami decides.

## Retopology by hand (Blender)
Set the budget, apply scale, then draw the new mesh over the sculpt with snapping and a Shrinkwrap modifier; block loops at shoulders, hips and joints first, then fill. Keep Mirror on. [S4]

## Deeper pass: low-poly character topology (videos, captions only)
- Model the rest pose as an **A pose**, not a T pose: the shoulder sits in the middle of its range, so it deforms better both up and down. [V1]
- Put a loop wherever a limb or neck joins the body. [V1]
- Elbows and knees: one edge alone collapses; use about 3 edges (more on the outer side of the bend). A small triangle plus square on the inner side stops volume loss in very low poly. [V1]
- Fingers lose volume without the extra edges too. [V1]
- Face: one loop round the face and jaw, loops round eyes and mouth; very low poly faces can stay a simple rounded grid. [V1]
- Work in quads to see the flow; triangles are how you end loops and save polygons, especially in hidden spots (mouth inside, lower back). [V2]
- Automatic retopology is fine for quick work; strict budgets and good joints usually mean doing it by hand. [V2]
- Blender tools named: RetopoFlow (add-on, not installed). [V2]

For us: the hellhound has no A pose question, but **riders and armour use R6**, which has no bending joints.

- [V1] [Full Guide to Game Ready Topology](https://www.youtube.com/watch?v=VwNUMIrFCEA) (captions to 17,000 characters, not watched; its diagrams were not seen)
- [V2] [Intro to Topology for Game Characters](https://www.youtube.com/watch?v=gLIKFCFxnIM) (first part of captions, not watched)

## Second pass: diagrams seen in the video stills [V1]
- **Loop map for an animated body:** rings at the shoulders (two or three side by side), a chest-and-back loop, one torso ring, leg-and-hip loops that run diagonally round each thigh, and rings at wrists and ankles.
- **Low-poly elbow:** join the verts on the inner side at the pivot (they are not needed there), and keep the outer edges spread so the elbow keeps its point when bent.
- **Five face loops:** eye "mask", eye socket and lids, nose to chin, lips, jawline.
- Polycount: two loops angled toward each other at the joint hold a low-poly elbow better; where the joint bone sits matters as much as the loops [F1]. Extra loops do not stop twist collapse ("candy wrapper"); avoid holding big twists [F2].

- [F1] [Polycount: topology factions](https://polycount.com/discussion/comment/2075936)
- [F2] [Polycount: low poly joints](https://polycount.com/discussion/comment/1354546)

## Test before rigging is called good
- [ ] Bend each joint to its furthest pose, side and front view
- [ ] No pinch, collapse or self-overlap
- [ ] No n-gons; no thin slivers in bending areas
- [ ] Count triangles (no outline shell on new models, [[Texturing#Standard look]])

## At 100,000+ players
Triangles cost each player's device, not the server. What counts is how many are on screen in one server: keep crowd enemies far under the hero budget, and reuse the same mesh. Not load tested.

## Sources
- [S1] [3D Artist's Handbook, topology](https://sidney-eliot.github.io/3d-artists-handbook/theory/topology-and-retopology)
- [S2] [Topology for animation tips](https://3dmodelingservice.com/topology-tips-for-animation/)
- [S3] [Roblox mesh specifications](https://create.roblox.com/docs/art/modeling/specifications)
- [S4] [Retopology in Blender (QuickPoly)](https://quickpoly.com/blog/retopology-in-blender-turn-a-dense-sculpt-into-a-game-ready-mesh)
- [S5] [AutoRemesher](https://github.com/huxingyi/autoremesher)

Related: [[UV Unwrapping]], [[Style Modeling]], [[3D Tools]]
