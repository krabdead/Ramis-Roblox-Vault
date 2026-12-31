# VFX Style

The look every effect should match. Read this before any effects task. Part of [[VFX]].
Tags: [rami] what rami said or sent · [watched] what we saw in frames · [read] article or page text · [mine] our conclusion, confirm with rami.

## Core and Extra: every effect, every device (rami, 2026-12-24)
rami: "i want the vfx to be good for best graphics and low graphics" and "i want it to be like this for every vfx in the game."
- **Every effect has two parts.**
  - **Core:** the main shape, one strong impact and one soft smoke. It always shows, and it must look whole and good by itself on weak laptops and phones.
  - **Extra:** more embers, richer smoke, glow, floor pieces and ground light. It is for strong devices.
- **Each player's device picks** from its graphics setting and frame rate. In a crowd, it drops far players' Extras first, never the player's own Core.
- **Both parts are real objects in Studio**, in a Core folder and an Extra folder. The server does nothing for it.
- **Damage and hits are the same on every level.** Only the look changes.
- **Status:** the shared picker is built with the scythe first and is not finished yet.

## Reference picture [rami]
The cover of LX Studios' "Combat VFX Pack, 26 anime effects" (picture saved in the project folder). Rami called it the main style example.
Link to the pack's showcase: https://www.youtube.com/watch?v=krxuAB4NCoE [rami, watched]

## Chosen style (rami, 2026-12-24): the main VFX style
rami chose the clean scythe hit 1 slash as the style for the whole game: "i want that this will be the style of our vfx". The picture on top is the reference (slash B from https://www.youtube.com/shorts/Jofly_dREks), and ours is below it.


- **One clean, strong shape.** Nothing messy: no loose bits around it, no thin wind streaks. At most a few pieces breaking off the tail.
- **Colour from inside to outside:** a small white-hot core, a saturated main colour, a dark version of it, and a black torn flame-like rim. The main colour changes per magic or weapon (crimson for the scythe).
- **Never flat.** Soft gradients and streaks that follow the motion.
- **Beams** make the glowing shape, locked to the weapon. **Particles** make the torn edges and breaking pieces.
- **Slash build (rami, 2026-12-24):** slashes are built with **flipbooks and beams**, with **depth layers, colour layers and glows** (rami: "make the slash with flip books and beams", "remember the layering and the color layering", "and the glows"). The earlier 10-layer slash felt flat to rami, so it is being rebuilt this way. See [[Slash VFX]].
- **Tutorial notes:** the Twist VFX slash tutorial research is in [[Slash Tutorial (Twist VFX)]] (research only, nothing built).
- **Whole, not hollow, but not complicated** (rami, 2026-12-24: "i want it to feel whole and not hollow but not too complicated"). Effects should feel full, without becoming busy. Suggested by the coordinator, not confirmed: a few big, solid layers that move together, rather than many small effects.
- **Scythe hits: no dark screen edges** (rami, 2026-12-24: "remove the screen edges").
- **Flipbooks for embers, aura, dust and smoke** (rami, 2026-12-24: "use flip books for the embar the aura the dust ... also smoke flipbooks"). **Specs can be still pictures**; they do not have to be flipbooks (rami).
- **Spec particle recipe:** [[Spec Particles]] (source tags kept).
- **Impact, ground, explosion and wind research:** [[Impact, Ground and Explosion Research]] (recipes kept with their source tags and open items; research only, nothing tested in Studio).
- **It cools** from white-hot to dark over time, and is eaten from the tail, instead of fading all at once.
- **It lies in the path of the motion**, wraps around the character, and lights the floor.
- **Timing:** everything starts on the exact animation frame. Impacts and cracks use the same layers.
- **Check:** compare side by side with the reference before showing rami.
- **Speed:** the full version for your own hits, lighter ones for others, with limits per device. Measured on hit 1: 20 swinging effects went from 56 to 31 ms per frame in Studio. No phone test yet.
- **Worked example:** the scythe's exact layers and settings are in [[Slash VFX]], sent by the scythe thread.

## Background effects (rami, 2026-12-24)
rami wants the background effects in the same style: smoke, wind charge, embers, dust, floor glow and screen effects. They stay behind the main shape and are quieter than it: darker, softer, in a few larger shapes, so a hit feels full but stays clean.

## Shared look
- **Shapes:** bold, readable forms: a crescent arc, crystal spikes, a fan of streaks, a column, a ring, a wave. One big shape at a time. [watched]
- **Edges:** a hot, bright edge on the main shape, with a few thin streaks. Sharp, not blurry. [watched]
- **Colour:** each move has one main hue (green, magenta, gold, cyan, blue, red-orange), with a near-white core and dark rubble for contrast. Keep to 3 colours plus one hot edge. [watched, mine]
- **Glow:** keep glow in one layer. Stacked additive glow washes out to white. [mine, see [[Combat VFX]]]
- **Layers:** every effect is several layers (dark layer, main colour, bright core, streaks or sparks, smoke or dust, debris or ground mark). The layers start and fade at slightly different times. [watched, rami]
- **Meshes:** 3D meshes where flat particles can't give the shape (crystals, spikes, crescents, rings, rocks). Few, simple, reused, mesh count checked. Modeling runs on Opus 5.6. [watched, rami]
- **Debris:** crystal pieces and dark rubble chips that burst, land, and fade. Few pieces, pooled. [watched, see [[Craters]]]
- **Motion:** sharp and fast at the peak, then quick fade. Wind-up is quiet. [mine, [S-staples] in [[Spell Kinds]]]
- **Timing:** peak in the first quarter of the effect, under 1.5 s, fades by transparency, never pops. [mine, see [[Combat VFX]]]

## Do
- One clear main shape per effect, readable from one still.
- One main hue per element, with a bright core.
- Fade by transparency. Pool shards, emitters and beams.
- Use 3D meshes where the shape needs them; keep them few, simple and reused. Check the count. [watched: the 1,903-mesh Short]
- Give each tier more layers, not more particles ([[Magic VFX]]).

## Don't
- No pure black or pure white.
- No stacked glow layers.
- No long-lasting effects (keep under 1.5 s).
- No many tiny meshes or per-effect scripts.
- No effect that only reads in motion; it must read in one still.

## Colour rule [rami]
- Colours can be any colour, chosen by the situation.
- Dark layer [rami, watched in https://www.youtube.com/shorts/IhE0kPr8CQ4]: a dark, smoky layer sits behind the bright colour and follows the same shape, so it reads on any ground. Rami's words: "a dark layer i mean what you see in this video".
- Rami's clarification: the effect does not have to be a trail. The dark layer applies to any effect shape (shard, column, wave, ring, aura), not only trails.
- Each weapon or spell takes its colour from its own theme and the situation. A weapon's own palette is kept in its own notes (for example [[Combat VFX]]).
- [mine] Pick one main hue per move, add a dark body or rim, and keep a bright core. Test each one against the ground colour in Studio.

## Sources
- Rami's picture and showcase: https://www.youtube.com/watch?v=krxuAB4NCoE [rami, watched]
- Rock debris: https://www.youtube.com/watch?v=mAF78P2GKPE [watched]
- Mesh-count warning: https://www.youtube.com/shorts/ohXjTrf-TiU [watched]
- Purple arc trail, the dark-layer reference: https://www.youtube.com/shorts/IhE0kPr8CQ4 [rami, watched]
- Tsunami ultimate: https://www.youtube.com/watch?v=P0Y36d222B4 [watched]
- Gear 5 transformation: https://www.youtube.com/shorts/ppCI6CxaCPE [watched]
- Fire aura: https://www.youtube.com/shorts/H-fbIQWF9Bo [watched]
- Articles: [[Spell Kinds]] sources (80.lv) [read]

Related: [[Showcase Study]], [[Spell Kinds]], [[Magic VFX]], [[Combat VFX]], [[VFX]]
