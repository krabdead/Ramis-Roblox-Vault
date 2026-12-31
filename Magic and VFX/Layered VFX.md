# Layered VFX

Effects made of several layers, 2D, 3D and mesh together, **mostly 2D** (rami). Research 2026-12-23; nothing built.
Tags: [S#] source · [mine] our idea, test it. See [[Roblox Particle System]] for what each piece can do.

## New: Detail, Warp and Alpha Erosion (Studio beta, announced 2026-12-04) [S1]
One ParticleEmitter can now do what took several:
- **Detail:** a second scrolling texture over the particle (flames with moving insides).
- **Warp:** a noise texture bends the UVs (flicker, flowing energy). Red and green channels carry the offset; strength 1 = 0.1 UV.
- **AlphaErosion:** the particle dissolves away over its life instead of just fading.
- Properties can be scripted. Roblox says batching is unchanged, particle vertex data doubles, and you pay only for the parts you turn on.
- **Catch: beta. Published games show the particles without these effects.** Don't depend on it yet; check the thread before any VFX build.

## The layer stack (2D first) [mine, from S2, S3, S4]
| Layer | Made with | Timing | Job |
|---|---|---|---|
| 1 Wind-up | 2D particles pulled inward, faint | before the hit | warns |
| 2 Flash | 1 billboard particle | 1 to 3 frames | the moment |
| 3 Main shape | 2D slash or burst, 2 to 4 emitters: dark back, colour body, small bright edge | peak in first quarter | says what it is |
| 4 Mesh accent | ring, crescent or spikes (MeshPart), tweened size and transparency | with layer 3 | volume when seen from the side |
| 5 Ground | flat ring particle (perpendicular), crack, chips | just after | weight |
| 6 Leftovers | sparks, smoke, motes | to the end | dissolve out |
| 7 Screen | camera shake, hit pause | at the hit | feel |

Keep about 70 to 80% of the visible effect 2D. A mesh only where a flat card would look thin from another angle.

## 2D craft [S2]
- Layer order by ZOffset; steps of 0.001 are enough.
- Speed 0.01, not 0, for perpendicular particles.
- Flipbooks: 2x2, 4x4, 8x8 grids, OneShot for bursts; a transparent PNG. Phones may turn them off, so make the first frame look fine alone ([[Roblox Particle System]]). [S5]
- LightEmission 1 removes black backgrounds in textures. [S4]
- Two copies offset half a lifetime give a steady glow without popping. [S4]

## Mesh VFX [S6, S7]
- **Tween** size, transparency, rotation of a textured mesh (cheapest).
- **Dissolve** by stepping through textures on the same mesh: a noise mask baked in Blender into a sequence. [S6]
- Rocks and debris: pooled parts tweened up from a ray hit. [S7]

## Scale
Every client draws only what is near; one small event per cast. Budgets in [[Combat VFX]] apply to the whole stack, not per layer. Not load tested.

## Second pass: what the frames show
Stills sampled across each video, read with the captions. No video was played through.
- **Slash [S2]:** one dark crescent first; then a bright saturated body with a dark edge; then thin bright streaks and small separate sparks. The layers are separate emitters added one at a time.
- **Mesh dissolve [S6]:** a textured blade or crystal mesh made in Blender with a node setup for the dissolve mask, shown in Studio with a bright glowing edge at the cut end.
- **Gameplay clarity [S3] (Riot's style guide, explained by a Riot VFX artist):** every effect has a primary shape (the edge of the hit area) and secondary dressing inside or behind it (a missile's head, then its trail). The drawn area must match the real hit area, and ground-level shapes read the same from any camera angle. Effects should get out fast.
- **Scale of importance [S3]**, read off the slide:

| Effect | How loud |
|---|---|
| Idle particle | low opacity, blurry shapes, subtle movement |
| Basic attack | small |
| Defensive spell | low saturation and opacity, blurry, subtle |
| Damage spell | high saturation and opacity, clear silhouette |
| Game changer | also high value range, intense movement |
| Ultimate | highest saturation and value range, large, impactful animation |

- [mine] Use that table as our budget: M1 swings sit at "basic attack", Styth heavy moves at "damage spell".

## 2D first with a little depth: Blightbound [S8]
A shipped game that keeps a hand-painted 2D look and adds depth like this:
- Flat art plus frame-by-frame animation is the base.
- Planes crossed or tilted at angles, so the effect does not vanish from the side.
- One mesh where the range must read: a flat ground circle gets a short vertical cylinder with a scrolling swirl, visible over grass and stones.
- Animate the tilt of a flat graphic so it feels spatial; let small particles leave its plane.
- Attach things to moving bones (knives stuck in a limb).
[mine] This is the closest model for rami's "2D, 3D and mesh, mostly 2D".

## Textures for the layers [S9]
Kinds to stock: simple shapes, noise, decals, flipbooks. Krita (free) covers most painting; free generators and packs exist, listed by VFX artist Simon Trümpler, whose advice is not to paint every common texture yourself. Check each licence. A still shows a soft white burst with streaks painted on black, ready for LightEmission.

## A stylized flame in Blender [S10]
Pull the top of a smoothed sphere into a flame shape; wobble it with a moving noise displacement; colour it white at the base to red at the tip; let a second noise, moving faster, eat away the top; add a larger copy for embers. Stills also show thin radial lines round a ring as an impact accent. Roblox cannot run that shader: render it to a flipbook, or scroll textures on a mesh. [mine]

## Phases
Wind-up, climax, fall off; decide the length of each. Faster than a heartbeat reads as aggressive, slower as healing. [S11]

## Timing read from close stills
Stills taken a few hundredths of a second apart. Video seeking is not frame exact and uploads may be slowed or edited, so treat the numbers as rough.
- **Slash [T1]:** about 0.1 s after nothing, a full bright crescent; about 0.1 s later a star flash with one long horizontal streak over it; then dim scraps; gone roughly 0.4 to 0.5 s after it appeared. The big shape comes first and the flash peaks just after.
- **Fireball [T2]:** the flying fire with a dark trail shows for about a second; the hit leaves a glowing crack mark that stays about 3 s and fades while everything else is already gone.
- [mine] Start values to test: slash visible 0.35 s, flash 0.05 s, ground mark 2 s. The client draws them; server timing is unaffected.

## Sources (videos: stills and captions for S2, S3, S4, S6; captions only for S5)
- [S1] [DevForum: Detail, Warp, Alpha Erosion beta](https://devforum.roblox.com/t/5016333)
- [S2] [Video: Slash VFX](https://www.youtube.com/watch?v=zlKdwujvP2A)
- [S3] [Video: VFX principles, gameplay](https://www.youtube.com/watch?v=BOE8osaPzOY)
- [S4] [Video: Aura VFX in 1 hour](https://www.youtube.com/watch?v=u2o-wHKDlpw)
- [S5] [Video: flipbook particles](https://www.youtube.com/watch?v=TdU0A8etl1o)
- [S6] [Video: 3D mesh VFX dissolve](https://www.youtube.com/watch?v=rlqE9oG-DdU) (first part)
- [S7] [DevForum: rock effects](https://devforum.roblox.com/t/1457410)
- [S8] [Game Developer: 2D and 3D VFX in Blightbound](https://www.gamedeveloper.com/art/vfx-breakdown-combining-2d-and-3d-in-blightbound)
- [S9] [Video: VFX texture creation](https://www.youtube.com/watch?v=dMthnzpR-eU) (captions part, stills)
- [S10] [Video: stylized 2D VFX in Blender](https://www.youtube.com/watch?v=ooF_vBB41xw) (captions part, stills)
- [S11] [VFX Apprentice: timing](https://www.vfxapprentice.com/blog/the-soul-of-effects-what-is-timing-in-vfx)
- [T1] [Video: slash VFX clip](https://www.youtube.com/watch?v=icDA5Bjlvas) (close stills)
- [T2] [Video: stylized fireball clip](https://www.youtube.com/watch?v=ImkNgUl3vE8) (stills)

Related: [[VFX]], [[Magic VFX]], [[Aura VFX]], [[Combat VFX]]

Deep dive on slashes: [[Slash VFX]].
