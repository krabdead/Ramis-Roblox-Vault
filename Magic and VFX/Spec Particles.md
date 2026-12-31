# Spec particles: short recipe (Magic And Weapons, 2026-12-24)

Research only. Nothing built or changed in Studio.

**Tags:** [SEEN] read on screen in a Twist VFX video, values rough because the panel is small. [SAID] from the narration or transcript. [DOCS] Roblox property reference or Roblox tutorial. [DEVFORUM] forum post, not staff. [GUESS] my own, untested in Studio.

## What a spec is
- Artists call these "spec" or "OffCentered Spec" (Twist VFX emitter name, [SEEN]). They are small bright specks, off-centre in a still texture, used as embers in the explosion. [SEEN, SAID]
- The Twist slash video uses a star-shaped speck instead ("Star146"). We want dots, not stars.

## Settings
Values in the Seen column come from the Twist explosion video (OffCentered Spec 79, 5:19 to 6:00) unless noted. Colours follow rami's palette.

| Property | Value for us | Source |
|---|---|---|
| Texture | one still speck, small soft dot, off-centre in its image, not a flipbook | SEEN (off-centre); rami (no flipbook) |
| Layers | black behind; dark crimson; crimson #DC2240; light crimson; near-white core on top. One emitter per layer | rami (palette); layer order from our notes |
| Color | per layer, from the palette above. Dark crimson and light crimson shades are GUESS | rami; GUESS for shades |
| LightEmission | 1 on crimson and core layers, 0 on black | SEEN near 0 on the spec, unclear; GUESS for crimson |
| LightInfluence | 0 | SEEN (near 0) |
| Brightness | about 20 | SEEN (roughly) |
| Orientation | FacingCamera | SEEN |
| Size | NumberSequence falling in a straight line from start to end. Start about 1 stud and fall to near 0 is GUESS | SEEN (shape); SAID: start "a bit too big", so it was lowered |
| Lifetime | 0.4 to 1.0 s, randomised | SEEN 0.4 to 1.1 (roughly); Star146 0.4 to 0.5 |
| Emit count | 5 to 10 per hit, one burst, no Rate | SEEN (Zonito Count 5 to 10) |
| Speed | 2 to 8 studs/s | GUESS (not read on screen) |
| Drag | about 10 | SEEN (roughly); DOCS tutorial sparks use 10 too |
| Acceleration | 0, -5, 0 (slight downward pull) | SEEN (roughly) |
| SpreadAngle | 180, 180 | SEEN (roughly); DOCS tutorial sparks use the same |
| Rotation | -180 to 180 | GUESS (not read on screen) |
| RotSpeed | small | GUESS |
| Transparency | low at start, rising to 1 by the end | SAID ("fade out"); curve shape not read, values GUESS |
| EmissionDirection | Back, along the slash | SEEN on Star146 |
| ShapeInOut | Outward | SEEN |
| ShapeStyle | Volume | SEEN |
| ZOffset | about -0.5 on the spec emitter; layers stacked 0.001 to 0.1 apart | SEEN (roughly); Twist step 6 (0.001) |
| LockedToPart | off | SEEN |
| TimeScale, VelocityInheritance | 1, 0 | SEEN |

## Timing and placement
- Emit from the animation frame where the blade starts the swing, same as the slash layers. [SAID, Twist steps 20 to 21]
- Put the emitter on a small Part with an Attachment under the slash, placed along the blade path. [SAID, slash video at 22:01]
- Impact: one short Emit burst at the contact point, 5 to 10 specks, no Rate. [GUESS]

## Keeping it clean
- Dots only, no thin streaks (rami). Small size, short lifetime, few per hit.
- Start at 5 per hit and raise by eye in Studio. [GUESS]

## Written tutorial: Roblox "use particles for explosions" [DOCS]
Electric spark effect: texture rbxassetid://6101261905, lifetime 0.2 to 0.6, speed 20 to 40, drag 10, spread 180, 100 per burst. Our specks should be slower and fewer.

## Spark values from forum replies [DEVFORUM]
- Thread 2185403, reply by koi1299: colour 255, 248, 155; size 0.188 at 0 s to 0.0625 at 1 s; lifetime 0.1 to 0.25; speed 3; spread 90 and 45; rotation 70 to 90; VelocityParallel. Acceleration negative Y for gravity (no number).
- Thread 909188, reply by laindecat: Part and Trail, not a ParticleEmitter. Not directly usable.

## Cost
- [DOCS] Roblox does not list performance numbers for these properties.
- [DEVFORUM, one poster's measurement] Rate did not change frame time. The live particle count and large or overlapping transparent particles did. Lifetime made no measurable difference.
- [DEVFORUM, anecdote] A high-detail texture at high rate dropped FPS close to the camera. Keep textures small and the count low.
- Design for 100,000 or more players: each client makes its own specks from one server event per attack. The server sends no particle objects, so server load does not grow with specks. [GUESS]
- On phones: halve the emit count and drop the black layer. [GUESS]

## Still guesses (not read on screen)
- Speed, Rotation, RotSpeed, the start Size value, and the Transparency curve. The Twist explosion video at 5:19 to 6:14 is too small to read them. They need a test in Studio.
- Everything marked GUESS.

## Sources
- Twist VFX, Stylized Explosion VFX Tutorial (OffCentered Spec 79): https://www.youtube.com/watch?v=J8uIGox3xfU
- Twist VFX, How to Make Slash VFX (Star146, 22:01 to 24:00): https://www.youtube.com/watch?v=zlKdwujvP2A
- Roblox docs, use particles for explosions: https://create.roblox.com/docs/tutorials/use-case-tutorials/vfx/use-particles-for-explosions
- Roblox docs, ParticleEmitter reference: https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter
- DevForum, sparks: https://devforum.roblox.com/t/how-to-create-more-realistic-looking-emitter-particle-sparks/2185403
- DevForum, emitter performance: https://devforum.roblox.com/t/improve-the-performance-of-particleemitters/3547121
- Our notes: impact-ground-vfx-research.md, slash-tutorial-twist-vfx.md
