# Combat VFX

Reference-sheet prompt for the first special move: [[Scythe Special Move 1 Prompt]].
Reference-sheet prompt for the basic attacks (M1 and M2): [[Scythe M1 and M2 Prompt]].
Rami wants the scythe's aura and floating skulls in M1 and M2 (see [[Scythe M1 and M2 Prompt]]).

Layer plan and build rules for the crimson scythe's combat effects. Part of [[VFX]]. Research only, nothing built or tested in Studio.
Tags: [S#] = source (list at the bottom). [mine] = our idea or number, test it. [check] = not confirmed, test in Studio first.

## Corrections to our notes
- Highlight: the cap is 255 per client, and disabled Highlights count toward it. The old 31 limit is from 2022. [S5]
- UnreliableRemoteEvent: a payload over 1000 bytes is dropped, not split. [S7]
- A Trail showing nothing while its Attachments stand still is not confirmed on the docs page. [check, S3]
- Craters: a 5.6 s crater is long for a hit. A 3 s fade is enough for slam cracks. [mine]

## Build rules
- Peak early: the main moment is in the first quarter of the effect's life. [S11]
- Body in mid values, one hot edge, two or three flat colour steps. The brightest value is the impact flash only. Never pure black or pure white. [S11, S12]
- One glow layer per effect (LightEmission 1). Too many additive layers turn white. [S1]
- Under 1.5 s per effect. Hit-stop 0.04 to 0.06 s, never stacked. [S11, S19, mine]
- Fade by transparency, never pop. [S1]
- Pool everything: create each emitter, Part and Beam once and reuse. [mine]
- A slash is one smooth crescent, with a wide head and a narrow tail. [S15]
- Three stages per effect: wind-up (quiet), main moment (brightest, fastest), fading. [mine]

## Palette (coordinator's pick, easy to change, not rami's choice)
The scythe is crimson: 7a0f26, ae1530, dc2240 for the body, ff3a54 glow, 1a050c to 4b1425 darks. **[rami]** Effect colours are free and depend on the situation, and every effect has a dark layer.
Hot edge for the scythe: a very light crimson-pink in thin strips, starting value ffb3c1 [mine, test it].
The reference sheets and video use orange and yellow heat. We are not using that for now.

## Budgets [mine, to test]
- Per player: at most 3 emitters per move, 150 live particles for the whole set, effects end by 1.5 s.
- Per screen: 2 slams, 1 wheel, 4 hit sparks at once.
- Phones: half the rates, no cracks past one crater, no Highlight, no PointLight.
- Low-effects setting: halves rates, removes ground dust and cracks, skips camera shake and flipbooks.
- Distance: full effect within 150 studs, sparks and dust only within 300, nothing beyond.
- ParticleEmitter: 400 per second per emitter, 100 on mobile. Flipbooks max 30 fps. [S1]

## Move layers
**Move 1, wide slash (M1 hit 1):** wind-up 0.06 s ghost arc (4b1425). Main 0.10 s peak: crescent body 1.3 L (7a0f26 back, ae1530 body, dc2240 front), ff3a54 hot edge, 3 streaks. Contact: 6 to 8 bit hit spark. Fade 0.2 s. Hit-stop 0.04 s. Reference timing: grow 0.08 s, hold 0.15 s, fade 0.12 s.

**Move 2, diagonal back (M1 hit 2):** same crescent mirrored, a little thinner, 2 streaks, 4 to 6 bits, fade 0.18 s, hit-stop 0.04 s.

**Move 3, vault with spinning slash:** wind-up 0.35 s dark dust and an ff3a54 charge glow at the hands. Launch 0.1 s dust at the feet. Spin 0.35 s: three crescents in one ring turning 360 degrees in 0.3 s, with a 0.22 s blade trail. Landing 0.5 s: ring of 8 to 12 dust particles. Hit-stop 0.04 s on the first contact. Small camera shake 0.1 s, only if it hits.

**Move 4, overhead slam (the big one), times from impact:**
- Wind-up 0.4 s before impact: raised scythe, ghost arc above the head, charge glow at the blade tip, dust gathers at the feet.
- 0.00 to 0.05 s: impact flash (ff3a54 core, dc2240 ring). Hit-stop 0.06 s. Screen tint 2 render frames [mine, test it].
- Shockwave ring 0.00 to 0.25 s peak, 0.4 s total, radius 2 L. Edge ee4257, body dc2240, inside 1a050c. Grows fast then slow. [S12]
- Ground slash arcs 0.00 to 0.10 s, two arcs from the contact point.
- Cracks show at 0.05 s, fade over 3 s, radius 2 to 3 L, 1a050c with ff3a54 glow lines.
- Rubble 10 to 16 chips, up and down, despawn at 2 to 3 s, pooled.
- Dust 20 to 30 soft particles, 0.8 s, Drag, fewer on phones.
- Camera: medium shake 0.15 s at impact. [S17]
- Peak at 0.25 s, effect ends at 1.2 s.

**Move 5, kick and spinning wheel:** foot trail 0.15 s with a 0.05 s flash. Wheel out 0.45 s, 1.5 to 2 L across, 2 to 3 turns per second, hot part travels round the rim (LightEmission 1 on that layer only). Ground tear: dark stepped path with chips, about 10 per second, 0.6 s life. Apex 0.1 s with a rubble burst. Wheel back 0.45 s. Shrinks to about 70 percent at the far end. Each enemy hit gets a 0.03 s pause.

## Roblox build
- Beams and Trails need Attachments. Set FaceCamera on Beams or they vanish edge-on. [S2, S3]
- Beam texture scroll: `TextureSpeed` is not confirmed on the page we read. [check, S2]
- Trail with still Attachments: not confirmed on the docs page. [check, S3]
- Use Box or Disc shapes on ground dust. Sphere and Cylinder do not show on an Attachment. [S1]
- Flipbook slash: Grid4x4 at 512 px is plenty for a slash, 16 frames for a slam ring. Each effect needs a plain fallback without a flipbook for low-memory devices. [S1, S21, mine]
- Hit-stop: Roblox has no time-scale setting like Godot's. Pausing the two animation tracks is our idea, to check in AnimationTrack. [check, S18]
- Camera shake: our own small module. RbxCameraShaker was considered and not used. [S23]

## Network
- One UnreliableRemoteEvent per cast from the server to nearby players. Payload: move id, origin, direction, time, under 100 bytes. [S6, S7, mine]
- Limit casts per second per player on the server, because a boss fight can send many events at once. [mine]

## At 100,000+ players [mine]
- Every player's own computer draws effects. The server draws nothing.
- Each cast is one small event. Effects are drawn only for players who can see them, so distance limits cut the rest.
- Pooling and budgets keep each device steady, so the total scales with players, not with effects on screen.

## Checklist before an effect is done
- [ ] Can you tell the move from one still frame?
- [ ] Is the peak in the first quarter of the effect?
- [ ] Under 1.5 s?
- [ ] Three colours plus one hot edge, no pure black or white?
- [ ] Reads at lowest quality?
- [ ] Under budget, with a low-effects fallback?
- [ ] Sits on the contact point, not the body centre?

## Picks made for now (coordinator's, not rami's; easy to change)
1. Palette: the scythe is crimson, with the light crimson-pink hot edge above. Other effects use colours by situation, each with a dark layer.
2. Slam ring: a mesh ring (more control; the cost is checked against the budgets).
3. Camera shake: our own small module. RbxCameraShaker is not used, and nothing is downloaded.

Moves 1, 2 and 5 timings are to be updated from the reference video timings, when the research thread sends them.

## Video pass (2026-12-23, captions only, none watched)
**Roblox slash, how artists build it** [V1]
- A slash is several particle layers on one attachment: base colour slash, a dark one behind, a small bright one, a very faint one for softness. Layer order with tiny ZOffset steps (0.001 is enough).
- Lifetime about 0.2 to 0.3 s, Speed 0.01 (0 makes perpendicular particles vanish), LightInfluence 0, emit 1, use RotationSpeed (often above 360) for the sweep.
- Fade by adding a middle keypoint so it holds before fading.
- Then beams and meshes on top.

**Roblox basics** [V2]: play bursts with `Emit` at an animation event; cloned effects live in ReplicatedStorage.
That video has the server place the impact effects. **We keep drawing on each client** (our Network rules above).

**Value and clarity** [V3, V4] (Riot's League style guide, explained by an artist)
- Effects do not go to pure white or pure black; stacked additive layers blow out.
- Give big abilities the widest contrast, small hits less.
- Soft, small glow around the edge is enough.
- Each effect has a **primary shape** (shows the hit area, clear outer edge) and quieter secondary detail.
- Lingering effects hide gameplay: get in and out fast.

Second pass, from stills plus captions:
- Slash layering: dark back shape, saturated body with a dark edge, thin bright streaks, separate sparks. [V1]
- Loudness follows gameplay weight: a basic attack stays small; only big abilities get full saturation, size and motion. The drawn shape matches the real hit area. Table in [[Layered VFX]]. [V3]
- Particle settings shown: Rate, Lifetime, Speed, SpreadAngle, Acceleration, Size, Squash, Transparency, LightEmission (negative gives a dark outline). Fire with :Emit at an animation event instead of an always-on emitter. [V2]

- [V1] [How to Make Slash VFX](https://www.youtube.com/watch?v=zlKdwujvP2A) (part of 58 min)
- [V2] [How to ACTUALLY Use VFX in Roblox](https://www.youtube.com/watch?v=TkNZETIu0CM)
- [V3] [Artistic Principles of VFX: Gameplay](https://www.youtube.com/watch?v=BOE8osaPzOY) (part)
- [V4] [Artistic Principles of VFX: Value](https://www.youtube.com/watch?v=3DaBs-7oFhM) (part)

## Sources
- [S1] [ParticleEmitter docs](https://create.roblox.com/docs/effects/particle-emitters)
- [S2] [Beams docs](https://create.roblox.com/docs/effects/beams)
- [S3] [Trails docs](https://create.roblox.com/docs/effects/trails)
- [S4] [Highlighting docs](https://create.roblox.com/docs/effects/highlighting)
- [S5] [Highlight reference](https://create.roblox.com/docs/reference/engine/classes/Highlight)
- [S6] [UnreliableRemoteEvent reference](https://create.roblox.com/docs/reference/engine/classes/UnreliableRemoteEvent)
- [S7] [Introducing UnreliableRemoteEvents](https://devforum.roblox.com/t/introducing-unreliableremoteevents/2724155)
- [S8] [Design for performance](https://create.roblox.com/docs/performance-optimization/design)
- [S9] [Riot, Clarity in League](https://www.leagueoflegends.com/en-us/news/dev/clarity-in-league/)
- [S10] [Riot art education, Visual Effects](https://www.riotgames.com/ro/artedu/visual-effects)
- [S11] [10 League of Legends VFX design tips](https://www.vfxapprentice.com/blog/10-league-of-legends-vfx-design-tips)
- [S12] [VFX as game design tools](https://gamedeveloper.com/design/vfx-as-game-design-tools-the-ludology-of-vfx-in-god-of-war-ragnarok-and-halo-infinite)
- [S15] [Slash shape fundamentals](https://jasontomlee.itch.io/slashfx/devlog/629732/tutorial-2-slash-shape-fundamentals)
- [S16] [Demon Slayer visual grammar](https://jbsiraudin.github.io/blog/demon-slayer-visual-grammar)
- [S17] [The role of animations in hit effects](https://gamedeveloper.com/programming/the-role-of-animations-in-hit-effects)
- [S18] [GDQuest, Juicy attacks](https://gdquest.com/library/juicy_attack)
- [S19] [Capcom, Street Fighter V hit stop](https://game.capcom.com/cfn/sfv/column/131545?lang=en)
- [S21] [Animated slash effects with Blender](https://devforum.roblox.com/t/how-to-make-animated-slash-effects-with-only-blender/1794034)
- [S23] [RbxCameraShaker](https://github.com/Sleitnick/RbxCameraShaker) (considered, not used)
- [S24] [Highlight limit thread (2022, old 31)](https://devforum.roblox.com/t/raise-limit-on-the-number-of-active-highlights/2005711)

Related: [[VFX]], [[Roblox Particle System]], [[Light Beam]], [[Craters]], [[Scythes]]

## Built on the 3D page (early version, 2026-12-23, rami has not judged it)
Only on the scythe's 3D page (`Models/Scythe/viewer/index.html`), nothing in Studio. Several layers of one effect are drawn in one shader there; in Roblox each becomes its own emitter, Beam or MeshPart.
| Move | 2D layers | Mesh |
|---|---|---|
| Hits 1 and 2 | blade trail as a crescent (dark back, three crimson steps, streaks, hot edge), cut mark on the enemy along the blade's path, flash, sparks | none |
| Hit 3 | the same, dust and ring at the landing | three blades in one ring |
| Hit 4 | motes pulled to the blade tip, flash, ring, two ground arcs, cracks, dust, embers | shock wall, rock spikes, rubble |
| M2 | motes pulled to the foot, flash, wheel picture, torn ground | three kick rings, thin rim on the wheel so it shows from the front |
- A trail needs a pointed start and end (a new trail is otherwise a blunt square), and a smooth curve through points 1/30 s apart.
- The enemy flashes light pink, not white.
- **Second pass, same evening:** the slam reads when the rocks and the pit are dark and only cracks, edges and tips are bright; keep glow off the rocks and put the smoke outside the spikes. The slash trail lasts 0.4 s, the cut mark 0.38 s, and the flash comes 0.06 s after the hit, with one long horizontal streak.
- **Black outline test:** button "Black outline" on the page (off at first; rami has not decided). A shell about 0.075 studs thick on the scythe (0.03 of it is always there) and 0.09 on the characters. Average the normals at each corner first, or a box shell opens at its corners.
- **Speed:** 60 fps with the outline off and on, on this PC's built-in graphics (Intel UHD 620) at 1254x807. A hidden app window makes the page stutter; that is not the effects.

Deep dive on slashes: [[Slash VFX]].
