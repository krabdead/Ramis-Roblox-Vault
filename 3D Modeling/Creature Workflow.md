# Creature Workflow

**Rule (rami, 2026-12-25, project rule 10):** all animations are made in Blender, then brought into Studio as clips. Code plays them; it does not make them. Chains and other hanging parts are rigged and animated in Blender too. Only effect motion (particles, tweens, camera shake) may run in code.

The steps for making every creature, based on how the hellhound is being made (2026-12-23).

## Skills, remesh and checks (every creature, must)
- **Must, every model (rami, 2026-12-25):** Depth Anything V2 on the sheet (fixed step); AutoRemesher on the parts that bend or were sculpted; xatlas with uv-workflow after the remesh and before paint. Order: Depth Anything, model, AutoRemesher, gray approval, xatlas, paint.
- **Must, every stage:** ponytail.
- **Must, idea and build:** creature-artist; lowpoly-style (readable silhouette, few polygons); stylized-style (shape, cel look).
- **Must, remesh:** AutoRemesher for the bending or sculpted parts (an app in `tools/3d/autoremesher`, not a skill; not proven on a creature yet).
- **Must, Depth Anything:** step 3a, Depth Anything V2 small (fixed).
- **Must, UV:** uv-workflow, then xatlas (the UV step under paint).
- **Must, shape check and paint:** stylized-style; texture-workflow ([[Texturing#Standard look]]).
- **Must, rig and animate:** rigging (step 9); the animation skill in [[Creature Animation Workflow]] (step 10).
- **Must, Studio:** roblox-studio-workflow (step 11).
- **Triangle limit:** 20,000 per creature, checked before the gray shape.
- **With the gray shape:** the list of what each skill changed, fitting skills not used and why, and a wireframe of the bending parts.

1. **Idea (first step, before anything else):** rami describes the creature. Claude writes the reference-sheet prompt first, in the [[Creature Style]]. **Gate (rule 11, rami 2026-12-24):** Claude writes the reference-sheet prompt first. Nothing else starts before rami makes and sends the sheet, and no design or modeling starts before rami says go.
2. **Reference sheet:** front, side, back and top views (the prompt must follow [[3D Modeling#Sheet prompt rules (every reference sheet, rami 2026-12-25)|Sheet prompt rules]]), plus head, open mouth, paw and tail details, on plain grey. rami makes and picks it, and sends it. The design and modeling start only after rami says go.
3. **Plan:** Claude explains size, triangle budget, parts and look, then waits for rami's yes. Confirm the budget for each creature (the hellhound's is up to 20,000 triangles in total).
3a. **Depth Anything (fixed step, see [[3D Modeling]]):** run it on the sheet's clear views, read the depth pictures, take outline and proportions from the sheet, build clean shapes by hand, and check renders over the sheet before rami sees the model.
4. **Build:** on Opus 5.6 with the installed 3D skills, in a separate background Blender, saving a new version after each step. Building in rami's open window crashed it once.
5. **Shape first:** compare an untextured grey render with the style picture and the sheet before painting. rami sees the gray, unpainted shape next to the sheet and says yes before it gets painted (rami, 2026-12-25: "yes").
  - **Order (werewolf, 2026-12-29):** sculpt the whole creature in gray, then make the light game version, then paint. Fur is part of the body mass, not separate pieces stuck on (they looked cut off or like ice).
  - **Fix one part at a time** next to the sheet, at the same angle, and keep a change only if it is closer (one part at a time gained almost 3 points, everything at once under 1). Look at the picture next to the sheet before calling it better.
  - **Don't polish the gray for many rounds.** Fine detail shrinks in the light version, so move on to paint.
  - **What rami gets with the gray shape** (rami, 2026-12-25, NEW):
    - a list of what each skill really changed on the model;
    - any installed skill that fits but was not used, and why;
    - a **wireframe picture of the bending parts**, so rami can check the topology.
  - The same skill list comes again with the painted version, for the UV and texturing skills. *(Proven on hellhound v4, 2026-12-23.)*
6. **Real geometry** for fur clumps, ears, claws, mouth, teeth, tongue and eyes. The jaw is separate so it can move. The eyes stay part of the body, and their glow comes from particles in Studio. *(Proven on hellhound v4, 2026-12-23.)*
  - **Fur:** one mass with a jagged edge, fewer and bigger locks, dark roots and light only at the outer tips. Many separate spikes look like scales.
7. **Paint** clean cel-shaded colours made for the model. Projecting the sheet's art onto it looked messy. *(Proven on hellhound v4, 2026-12-23.)*
8. **Review:** show rami the 3D viewer page. Fix and update the same page until rami approves.
  - **Reviewers:** fresh each round, five of them: pro animator, creature artist, anime RPG player, pro modeler and a VFX professional who judges effects in motion. All get the same pictures (every picture rami gave, dense frames, six sides, wireframe, texture sheets) and the brief only: no earlier scores, no target. Save every version.
  - **rami's feedback during a review round:** finish the round, then change the model.
> 2026-12-23: rami approved hellhound v4's look. It is the [[Creature Style#Style standard: hellhound v4|style standard]].

9. **Rig** in Blender, once rami likes the look. *(Proven in Blender on hellhound v4, 2026-12-23.)* Steps 9 and 10 follow [[Creature Animation Workflow]].
10. **Animate** in Blender, check with numbers and pictures, then put a button for each clip on the viewer page. See [[Creature Animation Workflow]]. *(Proven in Blender on hellhound v4, 2026-12-23: "i like it a lot".)*
11. **Studio:** import, add particles, test on a phone and with many on screen. *(Not done for any creature. On hold: on 2026-12-23 rami said "wait before studio".)*
12. **Update the vault.**

How each step was really done is under [[#How the hellhound was made]].

For creature effects, read [[Roblox Particle System]] first. A browser preview is not final until seen in Studio.

## Color palette (fixed step, rami 2026-12-25)
After rami sends the sheet and says go, and before anything is painted:
- Claude makes **about three palettes** from the sheet's colors, as swatches with the hex code and the part each color is for: main color, its shadow, second material, details, glow and lines. Each palette has a recommendation.
- rami picks or mixes. If the sheet's colors are wrong, rami says so, and the palettes follow rami's words instead of the sheet.
- Only the picked palette is used for painting, and it is saved in the model's note.

## Review lessons (read before you start)
From the ratings of the [[Lightning Werewolf]] (2026-12-29): fresh reviewers score 0 to 100 (pro animator, creature artist, anime RPG player, pro modeler). Add to this list after every round. Moves: [[Creature Animation Workflow#Review lessons]].

**What cost points, the look**
- One mid blue everywhere. From far away the pose is lost. Set three values before any detail: pale chest, belly and muzzle, mid body, near-black hands, feet and back.
- Things of the same value on top of each other (blue pistols on blue legs). What he holds must be darker or lighter than what is behind it.
- Hard, square borders of a pale area ("a bib"), blurry abs, black holes between the abs. Borders are ragged and taper like on the sheet; paint muscles as two clear tones.
- Fur in big pieces of one size reads as crystal or armor. Mix big, medium and small, curve the tips, sink the roots, lay it along the body.
- Small hips and thin thighs under a huge chest.
- Things that float: what hangs on him needs a holder that can be seen.
- Dark fur in bright light goes gray and brown. Keep some blue in the darkest color.
- No clean edge loops at shoulder, elbow and knee. A plain remesh does not make them. Plan loops at the joints before the remesh. Many small UV islands cost points too.
- Weapons put away that hang beside the body. rami saw it too: "The guns are floating". They must lie on the body, and the holder must touch both.
- Bolts that stand on plain blocks. They should grow out of the fur.
- A second form that is one bright mass. It needs dark parts too.

**What raised the score**
| Change | Artist | Player |
|---|---|---|
| Only better moves, same look | 71 to 69 | 69 to 71 |
| Three values, one brush tail, three fur sizes, snarl, light clamps for the pistols | 69 to 74 | 71 to 73 |

| Many small fixes, round two (`v14`) | 74 to 74 | 73 to 74 |
| Many small fixes, round three (`v15`) | 74 to 74 | 74 to 71 |

**Small fixes stop paying.** Two rounds of them gave no rise. What is left needs a new base: hand-made edge loops, large UV islands with baked fur, legs with calf and hock, fur in soft layers. Do those first next time.

New reviewers differ by 2 or 3 points without any change, so a small step is not proof.

**From the start next time**
- Put the gray model next to the sheet and compare: hips against shoulders, leg length, where pale begins and ends.
- Look at him small (15 and 40 studs away) before any detail.
- After every remesh check each finger and toe with a ray from beyond its tip, and check for holes. A new face count can drop one.
- Decide where the weapons rest before the skeleton: on the body, within reach of both hands, clear of tail and mane.
- Ask for a rating after the gray shape and after the first paint, not only at the end. A new shape at the end costs a new rig check of every clip.
- **What reviewers say about a gray base** (`v17`, all four the same): equal tufts with flat roots look like scales or a pinecone; a tail that is a smooth tube with spikes at the end; thin tangled back bolts; shins like posts; a dark dent at the ribs; claws set on the fingertip like a cap. Cure: three sizes, long clumps that follow the limb, tail clumps that all bend to one tip, one thick bolt with one fork, calf high and heel sharp.

## Creature study: fur, muscles, hands (2026-12-29)
**Mane and sculpting, deeper (2026-12-29, after the failed practice mane):** read [[Mane Sculpting]] first. Whole body (hands, muscles, head, legs, baking): [[Creature Sculpting]].
rami: a training arc for better creatures ("Just do it"). Research and a look at the wolf's pictures. **Nothing here is tested on a model yet.** Tags: [seen] our pictures, [S] source, [mine] idea.

**Mane and tail that look like ice** [seen]: straight faceted cones, each lit on its own, white tips everywhere. The sheet has one dark mass, a jagged outline and a few inner V lines.
1. Design the mass outline first, then locks: roots merged, C and S curves, one flow, big/medium/small, light tips only on the outer edge. Layer clumps and vary flow, width and thickness [S1].
2. Shade the mass as one: Blender Data Transfer of custom normals from a smooth proxy onto the clumps [mine, common for stylized foliage]. Editing normals to remove unwanted shading is how Guilty Gear Xrd does it [S2]. Check the Roblox import keeps them.
3. Keep fur as closed geometry. Roblox wants watertight meshes with volume, so no flat hair cards [S3].

**Body fur:** pointed, hard-edged two-tone strokes along a painted flow direction, mostly at tone borders and the outline; flat areas stay empty [mine].

**Muscles and clean look:** flat tones with sharp borders drawn by hand from the sheet, thin dark lines, no soft computed shade. Guilty Gear keeps detail out of textures and lets the artist decide shadow shapes [S2]; Roblox has no custom toon shader, so paint it into the color map.

**Hands and feet** [mine, no strong source found]: build from planes (palm box, one knuckle wedge, three finger segments, thumb mass; paw pads and split toes). Check the gray silhouette at 15 studs.

**Roblox limits** (checked 2026-12-29): 20,000 triangles a mesh, watertight, 4 bones a vertex, one material a mesh [S3, S4]; texture maps 1024, normal maps OpenGL [S4]; AlphaMode Transparency exists for cutouts [S5].

**Practice, one small piece each, old against new side by side, fresh blind reviewer:** (1) neck mane: "hair or crystal?"; (2) shoulder strokes: readable at 15 studs, no noise at 40; (3) chest and abs in flat tones; (4) one hand in gray; (5) one piece in Studio day and night (needs rami's yes).

At 100,000+ players: all of this is mesh and texture on each player's device, no server work; share maps. Not load tested.

Sources: [S1] [Blender Studio, stylized hair](https://studio.blender.org/training/stylized-character-workflow/5d3a1c874980f083715e40f4/) (comment tips) · [S2] [Guilty Gear Xrd slides](https://www.ggxrd.com/Motomura_Junya_GuiltyGearXrd.pdf) · [S3] [Roblox mesh specs](https://create.roblox.com/docs/art/modeling/specifications) · [S4] [Texture specs](https://create.roblox.com/docs/art/modeling/texture-specifications) · [S5] [SurfaceAppearance](https://create.roblox.com/docs/art/modeling/surface-appearance)

### Sculpt lessons from the werewolf (2026-12-29)
- Muscles: lay each one on the calm body with a set lift. Free tubes look like sausages.
- Then flatten: smooth the face directions, not the points. Soft bumps turn into planes with crisp borders.
- Finger joints long and low. Round ones look like beads. A claw starts past the finger end and gets a rim of skin.
- Heel: a wedge with a cord up into the calf, never a ball.
- Short fur: few big locks, thin at the root and sunk into the skin, all one way. Loose small tufts look like blobs.
- On a steep surface a lock hangs free. Make it follow the skin.
- Rows of equal locks look like a pinecone or a lizard crown. Mix three clear sizes.
- Charged fur: straight, longer, standing up. Small zigzags look like worms.
- Tail tip: long locks that meet in a point, no bare cone.
- xatlas: limit the island size (`max_chart_area`), big folded islands stretch the paint.

### Light version, paint and fur lessons from the werewolf (2026-12-29)
- **Light version from a sculpt:** thin the skin only where fur hides it, build every lock again as a clean 6-sided tuft on its own middle line (saved while sculpting), keep claws and teeth as they are. Both forms stay under 20,000 triangles.
- **Bake:** test an empty pixel by the length of its normal, not by color. Blur the soft shadow map a little. Clumps that melt together in the sculpt must be painted from the light mesh, else the bake draws an edge that is not there.
- **Fur look:** one dark mass, light only at the outer ends. Light on every lock reads as crystals. Smooth the map that says which lock a pixel belongs to, else the paint gets saw-tooth edges.
- **Short fur (arm, shoulder):** short fat tufts look like scales. Use fewer, long flat blades that lie along the limb and lift only at the end.
- **Fur and ears:** never push finished fur off an ear, the locks fold inside out and Roblox shows holes. Cut the ear's space out of the thick clay fur first, also the way it takes when it lies back. Then thin the fur.
- **Run `check_holes.py` after every new mesh**, also after small steps. The folded locks were in the wolf that the reviewers scored, and no picture in Blender showed it.
- **Look at the sheet before you add fur.** The wolf's sheet has bare arms with bolts and one row of spikes on the back edge. Two versions with full arm fur were wasted.
- **Check hands against his own head and trunk in every move**, not only against pistols and tail. When he curls up, the snout comes down on the hands. Let a script try many hand spots and count hits, then pick by look.
- **Fur is part of the body clay.** Lumps set on top look glued on.
- Bolts next to the middle line need their own place on the sheet; a mirrored bolt turns into a diamond.
- Lines inside belly muscles become slits. Use round pads and one thin middle line.
- **Automatic weights:** hands that hang near the feet pull the toes. Take finger and hand weights off every leg point.
- **Paint does not lift a weak shape much.** Gray 71, painted 74. Fix the shape first.

## Don'ts
**Look**
- Don't project or stretch the reference art onto the model.
- Don't leave blurry, smeared or muddy textures.
- Don't use blocky, faceted or voxel shapes, or realistic detail.
- Don't fake fur, mouth, teeth, eyes, claws or ears with texture.
- Don't use single hair strands or lots of tiny tufts.
- Don't leave ears or the view from behind unchecked.
- Don't copy existing characters such as Eevee. Take the style only.
- Don't make an enemy cute. Version 3's big round eyes and soft face were rejected; version 4 has narrow angled eyes, a heavy brow, a longer muzzle and a smaller head.
- Don't let the brow become a thick ridge standing off the skull. It looks like horns.
- Don't take the shading direction from the thinned-out triangles. It gave speckled, wavy shadows. Take it from the sculpt.
- Don't let red drift to orange. Keep green lower than or equal to blue in every red, highlights too. Version 4's `cc392f` and `ea6446` read as orange.
- Don't let small fur shadows fall on the face, or dark zigzags inside the ears. They read as scars and dirt.
- Don't paint thin fur tips from the inside. They pick up the colour of their far side. Come from outside, along the skin normal.

**Process**
- Don't build before rami says yes to the plan.
- Don't rig or animate before rami approves the model.
- Don't paint before the grey shape looks right.
- Don't build in rami's open Blender window.
- Don't overwrite earlier versions.
- Don't use paid tools without asking.
- Don't model on anything but Opus 5.6.
- Don't judge a clip from one angle. The sleeping head looked fine from the front but missed the tail by 2 to 3 studs; the view from above showed it.
- Don't land paws in pairs in a run. Each paw needs its own moment: left hind, right hind, right front, left front, then all in the air.
- Don't stream the tail out dead straight. It looks flat even when its volume is right. Give it an S curve and a wave that runs to the tip.
- Don't let the knees swing straight up into the belly. Swing them outward and lift the hind paws less.
- Don't fold paws up into the fur, and don't drag them far out to clear it either. In the hellhound's sleep the first got a paw stuck, the second stretched his legs (rami caught both). Keep front paws close together under the chin, elbow and wrist folded, leg at about 60% of its length.
- Don't check only overlap after moving a leg. Check overlap (`PAWS`), skin stretch and reach (`PULL`) and the picture, for every leg on every frame.
- Don't trust the eye for "resting on". Measure the gap on every frame.
- Don't treat a preview build as final. `PREVIEW=1` overwrites the real files with low-quality ones, so finish with a full build.
- Don't write into a `.blend` file rami may have open.

**Roblox**
- Don't go over the agreed triangle budget. Roblox's own limit is [20,000 per mesh](https://create.roblox.com/docs/art/modeling/specifications).
- Don't rely on Blender-only shaders. Paint the look into the texture.
- Don't make the eyes a separate glowing part. Particles in Studio do the glow.
- Don't call it finished before testing in Studio and on a phone.
- Don't scale bones. Breathing and eyelids use bones that slide.
- Don't put weight on the root bone, or more than 4 bones on one vertex.
- Don't put several clips in one FBX. Roblox reads one animation track per file.
- Don't leave `use_deform` off on the jaw, eye, lid and rib bones after the automatic weights. Blender then ignores them, and those parts stay still.

## How the hellhound was made
Written 2026-12-23 from the real scripts, so another Claude can repeat it. Everything is in `Swords And Magic\Models\Hellhound`.

### Order of rami's reviews
1. Reference sheet from rami. First asked for low-poly and cel-shaded, no rig yet, up to 20,000 triangles.
2. Version 2: the textures looked "mid", the ears and back were wrong, and the fur had to be real, not a texture.
3. rami picked anime style and sent the sculpt picture. Also: a real mouth, teeth and eyes; adult, a little cuter.
4. Version 3: likes the colours. Shading problems, face and eyes too cute, wants him thicker. Asked for the rig and clips.
5. Version 4 look: approved. It became the [[Creature Style#Style standard: hellhound v4|style standard]].
6. Animations (run was added on the way): "i like it a lot note the work flow and everything".

Lesson: get the style picture and the "cute or fierce" answer before building. Most of the rework came from those two.

### Scripts
Run from the Hellhound folder in a background Blender 5.1, never in rami's window:
- `blender -b --factory-startup --python build_hellhound_v4.py` makes the model (about 2.5 minutes; `PREVIEW=1` about 50 seconds, low quality).
- `blender -b --factory-startup --python rig_hellhound_v4.py` makes the bones, clips, checks and exports (about 20 seconds).
- `LOOK=Sleep:0,60:otq` before the rig command only draws those frames to `look_Sleep.png` and exports nothing. Views: q three-quarter, s side, t top, f front, o other side, b back, h head close-up.

For a new creature: copy both scripts under a new name, then change the shapes, paint rules, bone positions and clip numbers. 1 Blender unit is 1 stud. The creature faces -Y with its feet at height 0.

### Sculpt
1. The shape is a **distance field**: rounded balls and tapered tubes that melt together, for one half only (+X).
2. Order: body, legs, paws and toes, tail, head, then fur in layers, then ears, nose, mouth and eye sockets.
3. **Fur clumps** are flattened, curved, tapered tubes that sit on the surface and lift at the tip. Each layer sits on the one below, so they overlap evenly: ruff, chest, cheeks, spine, flanks, haunches, tail, head tuft.
5. Mirror the half. Delete faces lying on the centre line first, or they double up.
6. Teeth, claws, eyes, irises, eyelids and the scar are small separate shapes joined into the same mesh.

### Triangle budget (19,724 of 20,000)
| Part | Triangles |
|---|---|
| Body, with eyes, lids, upper teeth, claws, scar | 9,426 |
| Body outline | 8,234 |
| Lower jaw, with tongue and lower teeth | 1,104 |
| Jaw outline | 960 |

This is the hellhound as built, with an outline shell. New creatures have no shell ([[Texturing#Standard look]]).

**Rule (rami, 2026-12-25):** the budget is **20,000 triangles for the whole creature** (the hard limit for every 3D model workflow). The count is checked before the gray shape is shown to rami.

### Normals and outline
- **Normals** come from the distance field, saved as custom normals, so light rolls smoothly over few triangles.
- **Outline (hellhound only; new creatures use [[Texturing#Standard look]]):** a copy of the skin pushed out 0.06 studs (jaw 0.045) and turned inside out, in dark ink colour. It uses the same weights as the skin, so it bends with it. It pulls in around the eyes so no ink covers them.

### Texture painting
- One 1024 picture for the body and one 512 for the jaw, painted by code, drawn at double size and shrunk. Both sides of the body share the same half.
- **UV step (new, rami 2026-12-25 "use xatlas in the workflow"):** uv-workflow skill, then xatlas (`tools/3d/py`) after the remesh and before paint. Not tested on a creature yet.
- UVs (hellhound, proven): Smart UV Project, packed in 86% of the picture. The strip beside it holds the eye, iris, lid, tooth, claw, scar and gum colours.
- **Colour:** each spot gets one "how lit" number from the sculpt's direction, minus shadow from nearby fur. It is cut into flat steps: 4 reds or 4 charcoals. The brightest step is only on the face and paws.
- Markings (back stripe, sock zigzags, tail tip, face stripe, brow) are rules based on position.

### Eyes, lids and jaw
- Each eye is a carved socket with three thin curved layers: eyeball, iris, eyelid.
- The **iris** slides sideways and up or down to look around.
- The **eyelid** is modelled shut. When open it hides behind the brow, then slides out and down. The iris sinks 0.1 stud when the lid is nearly shut, so no orange shows through.
- The **lower jaw** is its own mesh with its origin on the hinge, and rides one bone.

### Rig, clips, checks, export and viewer
Moved to [[Creature Animation Workflow]] (section "Proven on the hellhound"), so nothing is kept twice. It holds the bones, weights, clips, what version 5 changed, the pass values, the export settings and the viewer page.


Related: [[3D Modeling]], [[Creature Style]]
