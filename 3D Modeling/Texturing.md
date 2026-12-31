# Texturing

How to texture our models. rami marked this **important**. Research 2026-12-23: nothing here has been built or tested.
Tags: [S#] source (bottom) · [mine] our idea or pick, test it · [ours] already true in our files · [check] not confirmed.

## Standard look
- **Anime colors plus PBR maps** on a SurfaceAppearance:
  - **Color map:** painted anime colors.
  - **Roughness map:** soft shine.
  - **Normal map:** soft depth (Roblox reads the OpenGL format only).
  - **Emissive map:** only where something glows.
- **No metalness by default.** Gold and other metals are painted, because real metal takes the anime look out.
- **Triangles:** the 20,000 ceiling per finished model stays. A lower limit in a workflow still applies.
- **Skill:** texture-workflow for the maps and baking, with this recipe for the look.
- **At 100,000+ players:** maps are drawn on each player's device, so the server does no work. More maps use more memory on the device, so share textures between copies and check on a phone. Not load tested.

## Short answer [mine]
Keep what worked on the hellhound (flat cel colours painted by code, shadow shapes from the sculpt), and add:
1. **Baked masks** (AO, height, part ID) as inputs to the paint script.
2. **One emissive mask** so eyes, cracks and blade edges glow from the same mesh.
3. **A test sheet in Studio** before choosing TextureID or SurfaceAppearance.
4. **A fixed palette file** shared by every model.

## Roblox facts
| Fact | Value | Source |
|---|---|---|
| Upload formats | png, jpg, tga, bmp | [S1] |
| Largest standalone texture | 4096; UV textures up to 1024 (the page lists both limits) | [S1] |
| Suggested size by object | 5x5 studs: 256 · 10x10: 512 · 20x20: 1024 | [S1] |
| UVs | one set, inside 0 to 1, overlaps allowed | [S1] |
| Materials | one per mesh | [S1] |
| SurfaceAppearance maps | colour (RGB), normal (OpenGL only), roughness, metalness, emissive mask (grey) | [S1, S2] |
| Emissive | mask sets strength only; colour comes from ColorMap x EmissiveTint. Scripts can change EmissiveStrength and EmissiveTint live. Glows like Neon, lights nothing around it. Too strong turns white | [S3] |
| Texture streaming | automatic on MeshPart and SurfaceAppearance: low quality first, sharper when memory allows. Favour separate textures unless atlased ones are seen together, and keep texel density even | [S4] |

Notes:
- Emissive: a black area in the colour map will not glow unless tinted or lightened. [S3]
- [check] Whether marketplace (avatar) items accept emissive now: there is a later "Full Release" post we did not open. Our in-game items don't need it.
- [check] Current ColorMap tint / TintMask behaviour. It would let skins recolour one mesh without new textures. Read [S2] and the TintMask post before planning skins.

## How others get the anime look
- **Guilty Gear Xrd** [S5]: almost no detail in textures. Two flat lookup textures give the lit and shadow colour; vertex colour pushes the shadow threshold; inner lines come from UVs laid on straight lines in the texture; normals edited by hand. It needs a custom shader, which Roblox does not give us, so only the ideas carry over: **flat colours, shadow shapes decided by the artist, detail in the mesh.**
- **Hand painted, usual order** [S6, S7]: flat base colours, then occlusion/shadow, then highlights on forms that stick out, then mid tones, then detail. Check with no lighting and with game lighting.
- **Baked-map layering** [S8]: values first in grey (AO multiply, top/front light, cavity at about 30%), then colour with gradient maps (cooler darks, warmer lights), then a little hand edge highlight.

## Deeper pass: what people who paint actually do
From video captions (speech only; the pictures were not watched) and DevForum posts.

**Painting order, agreed across videos** [V1, V2, V3]
1. Flat base colour per material, from a saved palette (midtones, highlights, dark shadows picked before painting).
2. Each material on its own layer or face mask, so paint cannot spill.
3. Shadows: **form shadow and contact shadow only, no cast shadows**, darkest in corners and ridges, blended outward; keep contrast modest so game lights still work. [V2]
4. Small hue shifts inside a material so it is not one dead colour. [V2]
5. Shapes are painted, not modelled: plank lines, cracks, plates: paint the line, then a light edge above it. [V2]
6. Highlights and a thin line art pass last.

**Anime character, Roblox + Substance Painter** [V3]
- One gentle darker-to-lighter gradient from the bottom, made from a baked **position** map. Matches our height gradient.
- Shadows are hard-edged shapes drawn with a hard brush, sharpened with the eraser.
- A very thin dark line wherever two parts meet, so it does not read as one mesh from far away. Test its width from a distance.
- UVs: give parts that need detail more space and hidden parts less.

**Blender tools** [V2]: texture paint works with a layer add-on (Ucupaint: layers, masks, baked edge-detect map as the base for edge highlights and crevice shadow); view transform **Standard** so colours are true; add UV bleed if seams show. Ucupaint is not installed; ask rami before adding it.

**Painted cel shadows with noise** [V4]: a Blender shader that breaks the cel edge into brush strokes. It is a Blender material, so for Roblox it would have to be **baked to the texture**. Optional.

**"Arcane" painterly detail** [V5]: thin ornaments as flat strips with no thickness. Our Roblox rule wants no zero-thickness parts, so do this in paint, not geometry.

**Keeping the flat look in Roblox** (DevForum, user advice, untested)
- Roblox has one shader; no true cel shading. [F1, F2]
- For a flat, unlit look: emissive mask over the skin at low strength, custom flat normals, and a high roughness so light has little effect. Bright textures bloom, so dim them (one user: white at 160,160,160 looks white without bloom). [F2]
- Flat normals taken from a plane break when a part turns upside down. Not for moving parts. [F3]
- Lighting-wide "cel" tricks with fog settings are called a glitch by posters and vary between devices. Don't use. [F1]
- UVs touching the very edge of the texture make a thin line on the mesh: keep a margin. [F4]

## Second pass: what the frames show (stills sampled across each video, plus captions)
- **Shield** (Ucupaint video, 8 stills): the order is visible. Flat orange-brown silhouette of one colour; then wood and metal separated by masks; then plank lines and darker patches; then grey metal with cracks and bolts; last, blood and edge light in final view. The result reads well mostly through **large value blocks** (warm wood against cool grey metal) and dark lines with a light edge. [V2]
- **Roblox anime character** (6 stills): broad flat colours, a few hard-edged darker shapes, thin dark part lines, one clean light band. Almost no soft shading. [V3]
- **Sword** (6 stills): blade is grey with a soft value gradient and painted light cracks and edge lines; handle flat orange with darker diamond shapes. A very small number of strokes still reads. [V6]

**Polycount**
- A soft brush makes painted wood look mushy, and without a chosen light direction the piece reads wrong. Paint one or two details, then copy and vary them. [F5]
- Keep UV islands upright and grouped so a person can read them, and leave padding so the texture survives being shrunk. [F6]
- Posters point to Valve's Dota 2 texture guide for value and colour rules; I could not load its text.

## Our recipe (per model) [mine]
1. **Finish shape and UVs first** ([[UV Unwrapping]]). Painting before that gets thrown away.
2. **Bake helper maps** in Blender (Cycles, bake to image): AO, object-space height, part ID. Padding 8 to 16 px.
3. **Paint by script**, in layers, drawn at 2x and shrunk (as the hellhound does [ours]):
   1. Flat base colour per part, from the part ID.
   2. Form shadow: one "how lit" number from the sculpt normals, cut into 3 or 4 hard steps [ours].
   3. Contact shadow: AO below a threshold drops one step. Hard edge, never a soft grey wash.
   4. Soft height gradient, small (about 10%): darker at the feet or handle end, lighter at head or blade.
   5. Highlight step only on focal areas (face, paws, blade edge).
   6. Markings, and the thin lines between parts (see [[#Standard look]]).
4. **Emissive mask:** white on eyes, cracks, edge; black elsewhere. Same UVs, same size.
5. **Look test:** render flat (no lights), then in Studio at noon, night and indoors.
6. **Small test:** shrink to 256 and view at game distance. If a shape turns to mush, make it bigger.

## Colour rules
- Three values per material, clearly apart, plus one highlight where wanted. [mine, matches hellhound [ours]]
- Shadows shift hue, not only darker. Ours: reds shadow toward burgundy. Never let reds drift orange: green ≤ blue ([[Creature Workflow#Don'ts]]) [ours].
- No pure black or white. Darkest about `1a050c` [ours].
- No photo noise, scratches or speckle ([[Weapon Workflow]] style rule) [ours].
- Most contrast goes to the face or the weapon head. [mine]

## Which Roblox object? Test before deciding [mine]
| Option | Gain | Risk |
|---|---|---|
| `MeshPart.TextureID` only | cheapest, one image | no emissive mask; glow needs separate Neon meshes (today's scythe plan) |
| `SurfaceAppearance` with ColorMap + EmissiveMask | glow without extra meshes, live pulsing by script | Roblox lights it as PBR; default roughness may look shiny or washed out [check] |
| SurfaceAppearance + low emissive over the whole skin (forum users suggest this [F2]) | keeps cel colours readable in dark places | flattens scene lighting; could glow oddly [check] |

**Decided 2026-12-28:** SurfaceAppearance with the maps in [[#Standard look]]. The test idea below is older.

**Test sheet:** the scythe three ways side by side, in day, night and a dark room, on a phone. rami picks. For cel paint try roughness map fully white and metalness black.

## Budgets [mine]
| Asset | Texture |
|---|---|
| Small item, ring, accessory | 256 |
| Weapon, pet | 512, or 1024 if long and seen close (scythe is 1024 [ours]) |
| Mount, boss | 1024 body; jaw 512 [ours] |
| Crowd enemy | 512, shared by all copies |

Left and right halves overlap on one area, except where markings differ.

## At 100,000+ players
Textures are drawn on each player's device, so the server does no work. What matters is one server's screen: **reuse the same texture asset** across copies, offer skins as a few shared textures or a tint (not one per player), and keep the number of different textures in view low. Not load tested.

## Checklist
- [ ] Reads at 256 and from 40 studs
- [ ] No seams visible; padding checked at far distance
- [ ] No orange reds, pure black or white
- [ ] Glow is mask or separate mesh, readable from far
- [ ] Seen in Studio in bright and dark, and on a phone

## Videos and posts used
V1, V4, V5: auto captions only. V2, V3, V6: captions plus stills sampled across the video. No video was played through.
- [V1] [Hand-Painted Textures for Roblox Game Dev](https://www.youtube.com/watch?v=GNHxIRWy9TU)
- [V2] [Complete Guide of Hand Painting Game Assets (Ucupaint)](https://www.youtube.com/watch?v=5nwoGU_ZmhY), first 19,000 caption characters
- [V3] [Handpainting Anime Character Texture, Roblox + Substance](https://www.youtube.com/watch?v=gOvm7XuI9Qo), excerpts of a 93 minute video
- [V4] [Painted Anime Cel Shadows](https://www.youtube.com/watch?v=XUredxyRLB0)
- [V5] [Make Any 3D Model Look Hand-Painted](https://www.youtube.com/watch?v=GEi7Ph10LCk)
- [F1] [DevForum: How To Cel Shading Effect](https://devforum.roblox.com/t/how-to-cel-shading-effect/1472627) (2021)
- [F2] [DevForum: mesh unaffected by light](https://devforum.roblox.com/t/make-a-mesh-part-unaffected-by-light-or-shadow/4927383) (2026)
- [F3] [DevForum: flat shading](https://devforum.roblox.com/t/help-w-making-flat-shading/4106572) (2025)
- [F4] [DevForum: mesh texture edge bleed](https://devforum.roblox.com/t/mesh-texture-edge-bleed/3044362) (2024)
- [V6] [Stylized Hand Painted Sword](https://www.youtube.com/watch?v=cU5zPGnbOwo)
- [F5] [Polycount: show your hand painted stuff](https://polycount.com/discussion/comment/2225195)
- [F6] [Polycount: UV layout](https://polycount.com/discussion/237161/uv-layout)
- TikTok: search needs a login, so none used here.

## Third pass: new sources
### Black outline as a second mesh [V7]
Research only. Not used on new models since 2026-12-28 (see [[#Standard look]]).
Seen in stills of a Roblox axe video (no captions, so steps are read from on-screen text): in Blender a modifier makes a slightly larger shell with **flipped normals**; give it a black material (or move its UVs onto a small black spot of the colour map); import both into Studio with "reverse inward pointing normals" **off**, or the outline is ruined. The same video recalculates the model's own normals first (Shift+N). The stills show the axe with a dark edge all round.
[mine] Worth one test on the scythe: it doubles that mesh's triangles, so use it on held weapons and bosses, not on crowds or map pieces.

### A painting order [F7, F8]
1. Flat mid colours, starting fairly bright; keep pure black for last touches. [F8]
2. Choose a light from above and set each face's value: warm light, cooler shadow, vary the hue. [F7]
3. Gradients inside faces and painted ambient occlusion, without soft brushes. [F7]
4. Cracks and details, lit the same way. [F7]
6. Colour variation (moss, rust, dirt), then adjustment or gradient-map layers. [F7, F8]
On small sheets (256 or less) photo textures turn to blur. [F8]

### Anime character texturing [V8]
Stills: a plain white model first, then flat colour, and **thin black lines painted along folds and segment edges**. Captions: give bigger UV space to the parts that need detail, reuse one island for identical pieces (two rope rings), use a second texture set for them.

## Sources
- [S1] [Texture specifications](https://create.roblox.com/docs/art/modeling/texture-specifications)
- [S2] [SurfaceAppearance](https://create.roblox.com/docs/reference/engine/classes/SurfaceAppearance)
- [S3] [Emissive masks announcement](https://devforum.roblox.com/t/emissive-masks-are-now-live-for-published-experiences/4357705)
- [S4] [Texture streaming announcement](https://devforum.roblox.com/t/introducing-texture-streaming/4144855)
- [S5] [Motomura, Guilty Gear Xrd slides](https://www.ggxrd.com/Motomura_Junya_GuiltyGearXrd.pdf)
- [S6] [Hand painting with Blender shaders (80.lv)](https://80.lv/articles/how-to-enhance-hand-painting-with-blender-shaders-for-stylized-character-art)
- [S7] [Hand painted texturing workflow (80.lv)](https://80.lv/articles/studying-hand-painted-texturing-workflow-for-stylized-art)
- [S8] [Stylized textures from baked maps (Sketchfab)](https://sketchfab.com/blogs/community/viking-shield-creating-stylized-textures-using-baked-maps)

Note: the installed `texture-workflow` skill is aimed at realistic PBR; use it for the maps, and go by [[#Standard look]] for the look.
- [V7] [Video: Roblox axe with anime shading and outlines](https://www.youtube.com/watch?v=1Ra56o5LIhY) (stills only)
- [V8] [Video: hand painting an anime character for Roblox](https://www.youtube.com/watch?v=gOvm7XuI9Qo) (captions part, stills)
- [F7] [80.lv: WoW diorama textures](https://80.lv/articles/002mrs-crafting-a-wow-diorama-textures-painting-lighting)
- [F8] [Polycount: crit my painting workflow](https://forums.polycount.com/t/crit-my-painting-workflow-please/25935) (2009)

Related: [[UV Unwrapping]], [[Creature Style]], [[Weapon Workflow]], [[3D Modeling]]
