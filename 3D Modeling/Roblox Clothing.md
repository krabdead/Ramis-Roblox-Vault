# Roblox Clothing

Research 2026-12-23. Our characters are **R6**. Nothing built.
Tags: [S#] source · [mine] suggestion · [check] unconfirmed.

## Kinds
| Kind | What it is | Fits R6? |
|---|---|---|
| Classic Shirt / Pants | a flat template image painted onto the body | yes, per a community UV guide for R6 and R15 [S4]; the docs page says "Block Avatar" and never names R6 [S1] |
| T-shirt | one square image on the front of the torso | yes [mine, not stated in docs] |
| Layered clothing | 3D mesh that wraps the body using inner and outer cages (`WrapLayer`) | **no.** Roblox's spec says it must be bound to an R15 rig [S5]; DevForum posters say it does not work on R6 [S6] |
| Rigid accessory | a mesh welded at one attachment | yes |

## Classic template sizes [S1]
Torso front and back 128x128, sides of torso, arms, legs 64x128, top and bottom of torso 128x64, of limbs 64x64. Use Roblox's template files. In Studio: add a Shirt or Pants object and set `ShirtTemplate` / `PantsTemplate`.

## Layered clothing steps (video) [S3]
In Blender with an add-on for cages (RBX Tools, not installed): copy a cage, trim it, push it out slightly (about 0.015), sculpt folds, stay under 4,000 triangles, unwrap with seams where real clothes have them.

## For us [mine]
- Cloth look: **classic shirt and pants**, painted in our cel style ([[Texturing]]); cheap and R6 safe.
- Volume (hoods, pauldrons, capes, belts): **rigid parts** ([[Armor]]).
- Do not plan layered clothing while characters are R6. Test one classic shirt on our R6 rig before painting a set.
- Skins = a new image or a tint, not a new mesh.

## Checked in the second pass
- Layered accessories: one mesh, 4,000 triangles at most, cages named `<Name>_InnerCage` and `<Name>_OuterCage`, only the outer one adjusted. [S5]
- On R6, a clothing-looking mesh can instead be shaped to the body and welded on. [S6]
- Uploading a classic item to the Marketplace costs 80 Robux. [S1]

## Painting a shaded shirt [S7]
Stills only (the video has on-screen text and music): work on the template grid with layers; lay flat base colour per face; add shadow with a black layer set to Overlay or a blend mode; paint folds as light and dark strokes radiating from the collar; keep an outline layer separate.
[mine] For our cel style use two or three hard shadow tones instead of the soft airbrushed folds, and keep the lines lined up across neighbouring template faces.

## Sources
- [S1] [Classic clothing docs](https://create.roblox.com/docs/art/accessories/classic-clothing)
- [S2] [Layered clothing docs](https://create.roblox.com/docs/avatar/accessories/layered-clothing)
- [S3] [Video: layered clothing tutorial 2026](https://www.youtube.com/watch?v=t2oo2j88Qt8) (captions, first part, not watched)
- [S4] [DevForum: UV map references for R15 and R6](https://devforum.roblox.com/t/1760371)
- [S5] [Layered clothing specifications](https://create.roblox.com/docs/art/accessories/clothing-specifications)
- [S6] [DevForum: layered clothing on R6](https://devforum.roblox.com/t/layered-clothing-on-r6-characters/2844228)
- [S7] [Video: advanced shirt shading](https://www.youtube.com/watch?v=CX2AA6qxlLI) (stills only)

Related: [[Armor]], [[3D Modeling]]
