# Weapon VFX

What surrounds and comes off a weapon. Research 2026-12-23; nothing built or tested.
Tags: [S#] source · [mine] our suggestion, test it.
Character auras are in [[Aura VFX]]. Slashes are in [[Slash VFX]]. **Standard (rami): VFX are built from multi-layered particles.**

## rami's video: Shanks and Mihawk VFX [W1]
13 s, a Roblox creator's commission work for a One Piece tower defence game. **It is a showcase, not a tutorial**: no captions and no settings, so layers below are read from the picture only. Read from stills 0.06 to 0.2 s apart; times are video times, rough.

### The weapon at rest
The red sword carries a thin bright pink line along the blade with a soft glow around it, reaching past the tip. It stays on between moves, and it is the only idle effect: no particles flying, so the attacks stand out.

### Move 1, red (about 1.5 to 3.9 s)
| Beat | Layers seen |
|---|---|
| Blast (1.55 to 1.70) | white-pink burst ball; red spikes outward; thin white rings; tall dark streaks rising; flat flare on the ground |
| Flurry (1.85 to 2.6) | several crescents at different tilts, one by one (white core, red glow); thin straight cut lines; twisting red ribbons with black centres; a soft pink glow cloud; grey dust |
| Charge (3.05 to 3.35) | a small square flash on the blade, then a thin ring and short spikes that shrink inward |
| Finisher (3.41 to 3.55) | huge white ball, ground ring, pillar of light, two long red blades of light |
| Break up (3.6 to 3.8) | red ribbons with black inside curl and thin out |
| Aftermath (3.83 to 4.5) | only a dark scorched patch on the ground, fading |

### Move 2, red dash slashes (about 5.3 to 6.9 s)
Charge glint on the blade, thin ring, then a long thin streak shoots forward; big flat crescents with torn, brush-like edges hang where the cuts were, with red-black ribbons near the body. The crescents thin into a few strokes and vanish in about 0.6 s.

### Ground eruption (7.6 to 9)
White (or red) dome flash, a row of rising spikes of dark and colour, many rubble chips on the ground that stay about a second after the light has gone.

### Move 3, blue (10.1 to 12.6)
Ring and glint as wind-up; crescents circling the body; a bright dome with a pillar; a **twisting tornado** of white and blue streaks over dark ribbons; then it flies off along one thin line and breaks into shards.

### What to copy
- Every move: **quiet wind-up** (ring, glint, shrinking spikes), **loud peak** (white core, one saturated colour, black), **quiet leftovers** (scorch, chips).
- One colour per move with white and black. Black ribbons and spikes make the colour read on a bright scene.
- Flat rings and ground flares give the size; tall spikes give height; crescents give motion.
- [mine] The tornado and pillar are probably mesh shapes with moving textures; the rest looks like particles. Not confirmed.
- [mine] This is showcase size for tower defence, seen from far. For our many-player fights, keep it for big skills and use a smaller set for M1.

## A layered blade aura, from a tutorial [W2]
"Glowing sword aura, no scripts". Stills only (no captions). Everything is a real object inside the weapon model, which fits how we must build (effects exist in Studio; code only switches them on).

Structure seen in the Explorer:
- the blade mesh with its SurfaceAppearance, plus a second **glow mesh**;
- an energy **Beam** along the edge (`Bolt_Edge`, TextureMode Stretch, TextureSpeed about -0.2, fading ends);
- glow emitters on attachments at the edge, tip and middle;
- an invisible welded part along the blade, Size 0.1, 0.1, 4, not anchored, Massless on, CanCollide, CanQuery and CanTouch off, carrying two emitters: **energy wisps** (a smoke-like flame texture, aligned to movement) and **small arcs or mist** (flipbook, facing camera);
- a second part for **sparks**.

So the layers from inside out are: material glow, edge beam, soft glow points, wisps, little arcs, sparks.

## Aura recipe for our crimson scythe, from the video [W1]
**Recognise it:** a thin red line down the blade with a soft red glow and nothing flying around it, standing still, until the attacks make the big effects.

Watched [W1] again at 0.2, 0.6, 1.0 and 1.3 s. The opening frames are the move's start burst, not the aura; the aura is what is left on the red sword at 1.0 and 1.3 s.

### Seen [watched]
- At rest: a thin red line along the blade, dark (black) at both ends, with a soft red glow around it, reaching just past the tip.
- A small faint ring near the grip, seen only at 1.0 s, in the charge part of the move.
- Nothing else moves while idle. No particles flying around the weapon.

### Our layers, back to front, for the scythe [mine, from [W1] and the other examples]
1. **Dark rim:** black, a soft band about 1.5 studs wide following the blade and the hook, LightEmission 0, almost no movement. This gives the dark layer rami asked for.
2. **Crimson glow:** a soft, wide crimson band about 1 stud, transparency 0.6 to 0.7, LightEmission 0, no motion.
3. **Crimson edge line:** the thin red line on the blade edge, about 0.2 to 0.3 studs, with a short extension past the tip. Use a Beam between 3 attachments on the edge, so it follows the hook. This is the main look.
4. **Pale core:** a thin pale-pink line inside the crimson edge, about one third of the edge line's width. This is the one additive layer (LightEmission 1), so the glow stays in one layer.
5. **Tip ring:** a faint flat ring at the tip or grip, hidden at rest. It shows only on the charge or the draw.

### How it moves and fades [mine]
- At rest: layers 1 to 4 static. Nothing rises or flies.
- Moving: a few dark specks peel off the trailing edge, short-lived (under 0.5 s), and the edge line stays put.
- Equip or unequip: fade every layer in or out by transparency over about 0.3 s. Never pop.
- Thickness check: the whole aura should read as one thin line plus soft glow at one still; if the dark rim covers the blade, thin it.

### Per-tier note [mine]
Only the dark rim and pale core are allowed to change with tier; the colour stays crimson.

### Guessed, not seen
- The exact sizes above (studs), the 0.3 s fade, and the specks.
- That the tip ring is an emitter and not a mesh. The video doesn't show it.

## Four aura examples, read from stills
### Crimson scythe, full tutorial with settings [W3] (closest to ours)
A 70-minute build in Studio. No captions; values were read off the Properties panel. The scythe is crimson and black.
Structure: every part of the weapon (blade, second blade, handle) carries its own emitters; attachments carry pairs of Beams. All real objects in the model.

| Layer | Colour | Brightness | Rate | Lifetime | Speed | Other |
|---|---|---|---|---|---|---|
| mist (back) | black | 10 | about 100 | about 1 to 2 (blurry) | about 1 | ZOffset -1, flipbook 4x4 OneShot, spins -20 to 20 (approx) |
| bURST (body) | dark red | 0 | 5 | 1.5 to 2 | 0.7 to 1.4 | flipbook 8x8 OneShot, Rotation 90, RotSpeed 20, Drag 10, LockedToPart |
| Black Dots | black | 100 | about 80 | about 0.25 to 0.5 | about 2.5 to 5 | VelocityParallel, disc shape (approx, blurry) |
| dots | 255,10,10 | 100 | 5 | 1 to 2 | 1.7 to 3.4 | SpreadAngle 180,180, RotSpeed 50, Drag 3, LockedToPart |
| Lines (accent) | 255,37,37 | 10 | 25 | 0.4 to 0.6 | 0.001 | VelocityPerpendicular, SpreadAngle 360,360, flipbook 8x8, ZOffset 0.25 |

- **LightEmission is 0** on every emitter and beam read. Nothing is additive, so crimson stays deep red and the black stays black. LightInfluence 0 on the particles (1 on the black beam).
- Beams come in red and black pairs: TextureLength 1.5, TextureMode Stretch, TextureSpeed 2, Segments 10. The black pair read Width0 5, Width1 0.5; the red one 0.5 and 0.5, ZOffset 0.25.
- Look: a soft dark-red smoke hugging blade and shaft, small red specks drifting away, black flecks, and ragged red-black strands at the head. The blade shape stays clear.
- With Lines large it throws long red and black streaks far past the weapon.

### Cyber scythe showcase, three colours [W4]
The same scythe in red, blue and pink, held still. Layers seen:
1. a flame sheet streaming back off the blade, shaped like the blade;
2. a soft haze of the same colour behind the whole weapon;
3. fine specks all along the shaft;
4. four-point star glints at fixed spots (head, joint, butt);
5. a small ring or orb at the butt;
6. now and then a short crackle arc or a brighter lick.
Only the colour changes between versions, so one setup can serve every magic type.

### Flame sword showcase [W5]
Fire only, nothing else. It hugs the blade, reaches about one blade-width out on each side and rises just past the tip. Yellow-white against the metal, orange outside, thin red ragged tongues at the edge. The tongues change every frame while the outline stays the same size.

### Anime game: Blox Fruits, Cursed Dual Katana [W6]
- **Held:** a thin white line on each blade inside a narrow red-orange flame, with a small arrow-shaped flare at the tip. No particles flying around. From far away it reads as two red slivers.
- **Attack:** all the loud layers (rings, lightning, streaks) appear only in the move, then vanish.

### What they agree on
- Idle hugs the blade; size and noise are saved for attacks.
- Two tones at least: a hot or bright colour plus a dark or white one.
- The weapon's silhouette stays readable.
- Motion comes from flipbooks and scrolling textures more than from fast-flying particles.

## Idle, moving, draw, charge [mine, from W1, W2 and [[Aura VFX]]]
| State | Layers on | Notes |
|---|---|---|
| Sheathed or on back | glow map only | quiet in towns |
| Held, standing | glow map, edge beam, narrow flame hugging the blade, tip flare | seen in [W1] and [W6]; higher tiers add the smoke and specks of [W3] |
| Moving or running | add a short faint Trail on the tip and fewer wisps with `LockedToPart` off so they stream behind | |
| Draw | one burst: flash at the grip, a light running up the blade (beam reveal), a ring | under 0.3 s |
| Charge-up | glint, a ring and short spikes shrinking inward, glow rising, small arcs speeding up | [W1] beat; ends on a flash |
| Attack | [[Slash VFX]] plus the trail stack in [[Beams and Trails]] | aura dims for the swing so the slash reads |

## Multi-layer particle setup for one blade
Layer order and settings follow [W3]; the rates are cut down [mine], because the tutorial adds up to several hundred particles a second per weapon.
| Order | Emitter | Rate | Lifetime | Settings |
|---|---|---|---|---|
| back | DarkMist | 8 | 1 to 1.5 | black, LightEmission 0, ZOffset -1, flipbook 4x4 |
| 2 | Body | 4 | 1.5 to 2 | dark red, flipbook 8x8 OneShot, RotSpeed 20, Drag 10, LockedToPart |
| 3 | DarkFlecks | 6 | 0.3 to 0.5 | black, VelocityParallel |
| 4 | Specks | 4 | 1 to 2 | 255,10,10, Speed 1.7 to 3.4, Drag 3 |
| front | Strands | 4 | 0.4 to 0.6 | 255,37,37, VelocityPerpendicular, Speed 0.001, small |
About 26 particles a second. Texture size and Size curves could not be read, so tune those by eye. Make our own textures.

## Rarity tiers [mine]
None of the examples shows a tier ladder, so this is our design. [W4] shows that colour alone can separate variants.
Add layers, not brightness, so a high tier never just turns white.
| Tier | On top of the one below |
|---|---|
| Common | painted glow spot, no particles |
| Uncommon | edge beam |
| Rare | soft glow, few sparks |
| Epic | wisps and dark layer |
| Legendary | arcs, idle accent every few seconds, draw burst, longer trail |
| Mythic | a moving part (orbiting shard or chain glow) and its own sound |

## Per magic type [mine]
| Type | Wisps | Sparks and accent | Motion |
|---|---|---|---|
| Crimson | black-cored red flame | red specks, drips | slow rise |
| Light | pale gold rays | soft motes | drifting out |
| Dark | purple-black smoke | shards | curls inward |
| Fire | orange flame | embers | fast rise |
| Ice | white mist | snow chips | sinks |
| Lightning | jagged arcs | blue-white pops | flickers |

## The scythe
Crimson, with a skull and a chain. Built on [W3] and [W4]; skull and chain are [mine], no example had them.
- **Smoke:** the dark mist and dark-red body layers above, on the blade, and fewer on the shaft. LightEmission 0.
- **Blade beams:** a red and black pair (TextureLength 1.5, Stretch, TextureSpeed 2) along 3 or 4 attachment points so they follow the hook.
- **Specks:** on blade and shaft, as in [W3].
- **Glints:** one four-point star at the joint and one at the butt, slow pulse [W4].
- **Skull:** two small eye glows (LockedToPart); on charge they flare and leak a short smoke trail. This is the signature accent.
- **Chain:** a faint Beam along the links with slow reversed TextureSpeed; a Trail on the chain end while swinging.
- **Outline option:** the flipped-shell black outline from [[Texturing]] keeps the shape readable against dark smoke; test it on and off. A Highlight is the other way, but a client shows at most 255.
- **Trail:** the four-layer stack in [[Beams and Trails]].

## Many players on screen [mine]
- Each client draws; the server only says which weapon, tier and state.
- Own weapon: everything. Nearest 6 others: beam and glow. The rest: glow map only. Phones: beam and one emitter at most.
- Turn emitters off when the weapon is away, off screen or far.
- No lights on weapons, or one only on your own.
- 100,000+ players are spread over many servers; what counts is one screen, so these caps decide it. Not load tested.

## Sources
- [W1] [Shanks & Mihawk VFX, Roblox Studio (rami's pick)](https://www.youtube.com/watch?v=YDrrHwNNBy0) (stills; no captions)
- [W2] [Glowing sword aura tutorial](https://www.youtube.com/watch?v=lvCpPpkCmHk) (stills; no captions)
- [W3] [Narasuna: Uncut Roblox VFX guide, weapon auras](https://www.youtube.com/watch?v=l3W4bi-04bc) (stills; no captions)
- [W4] [Cyber Scythe showcase](https://www.youtube.com/watch?v=9trHVbkwRQ8) (stills)
- [W5] [Flame Sword VFX](https://www.youtube.com/watch?v=aAmSsUxNPgk) (stills)
- [W6] [Blox Fruits Cursed Dual Katana showcase](https://www.youtube.com/watch?v=KUNLIm3X46A) (stills)

Related: [[VFX]], [[Slash VFX]], [[Aura VFX]], [[Layered VFX]], [[Scythes]]

Layered beams and trails: [[Beams and Trails]].
