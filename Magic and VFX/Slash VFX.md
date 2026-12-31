# Slash VFX

Deep research on slashes, 2D first. Research 2026-12-23; nothing built or tested.
Tags: [S#] source · [mine] our suggestion, test it. See also [[Combat VFX]], [[Layered VFX]], [[Roblox Particle System]].

## rami's example [E1]
"slash vfx", a 4.6 s YouTube short that rami gave as the look they want. Read from stills about 0.033 s apart. It loops about once a second on a dark floor. Times below are from the moment the first crescent shows (rough: video seeking is not frame exact).

### What happens
| Time | What is on screen |
|---|---|
| about -0.06 | a faint soft mist where the slash will be |
| 0.00 | a flat ring appears: one bright crescent on the near side, a very faint disc inside, thin **black** edge lines outside |
| 0.03 to 0.10 | the bright head **sweeps round** about half a turn and gets thinner; a black arc follows it |
| 0.13 to 0.16 | **impact flash** on the far side of the ring: a spiked star plus one long horizontal blade of light pointing one way |
| 0.20 to 0.30 | the flash shrinks and breaks into jagged pale-blue shards; a **second set of arcs** (several thin parallel lines) sweeps the other side |
| 0.33 to 0.40 | only clumps of blue and black and the thin arcs, fading |
| 0.45 to 0.60 | dark smoke puffs and tiny white specks drifting the way the streak pointed |
| about 0.75 | gone |

### Layers, shapes, colours
| # | Layer | Shape | Colour and blend |
|---|---|---|---|
| 1 | Pre-mist | soft round blob | pale grey-blue, very see-through |
| 2 | Main crescent | thin, pointed at both ends, thickest just behind the head | white core, steel-blue edge, additive |
| 3 | Dark edge | same crescent, thinner | near black, normal blend |
| 4 | Star flash | many uneven spikes | pure bright white, additive |
| 5 | Blade streak | very long thin diamond, mostly to one side, about 1.5 times the ring's width | white to blue |
| 6 | After-arcs | 3 or 4 hair-thin parallel curves | white and black |
| 7 | Shards | torn, splash-like bits | pale blue with dark parts |
| 8 | Smoke and specks | small dark puffs, tiny dots | near black, white dots |

Why it works: only white, pale blue and black, so the shape reads on any background; one shape at a time is loud (crescent, then flash, then debris); the big parts live under 0.2 s and only quiet things linger; the black lines give the bright ones an edge.

### Rebuilding it in Roblox [mine, untested]
All of it is flat particles. One invisible template part in ReplicatedStorage (or parented under the weapon effects folder) holds one Attachment with the emitters below, all `Enabled = false`. Code only clones the template, places it, and calls `Emit` on each emitter after its delay. Put `EmitCount` and `EmitDelay` as attributes on each emitter so the numbers are tuned in Studio, not in code.

| Emitter | Count | Delay | Lifetime | Settings that matter |
|---|---|---|---|---|
| PreMist | 1 | 0 | 0.2 | soft circle, flat, Transparency 0.85 to 1 |
| Crescent | 1 | 0.06 | 0.15 | flat (`Orientation` VelocityPerpendicular, `Speed` 0.001), `Rotation` set, `RotSpeed` about 1500, LightEmission 1 |
| CrescentDark | 1 | 0.08 | 0.18 | same texture, black, LightEmission 0, ZOffset just below, slightly larger |
| Flash | 1 | 0.19 | 0.07 | FacingCamera, random Rotation, Size peaks at once then shrinks |
| Streak | 1 | 0.19 | 0.18 | FacingCamera, texture drawn lopsided, `Squash` to stretch, fades while thinning |
| AfterArcs | 1 | 0.26 | 0.2 | flat, thin-lines texture, RotSpeed about 700 |
| Shards | 5 to 8 | 0.26 | 0.2 | random Rotation, small Speed outward |
| Smoke | 4 to 6 | 0.3 | 0.35 | dark, LightEmission 0, drifts along the streak |
| Specks | 10 to 15 | 0.3 | 0.4 | tiny, Speed 4 to 10 in a narrow spread, Drag |

- About 35 particles per slash, so it is cheap.
- RotSpeed is constant for a particle, so the sweep will not slow down as it does in the video. If that matters, draw the sweep as a flipbook instead (Grid4x4, OneShot) and keep a single still crescent as the fallback, since low-memory phones can turn flipbooks off.
- Our scythe version: the same build with crimson instead of steel blue and the black edge kept (see the palette in [[Combat VFX]]).
- **100,000+ players:** each client clones from a small pool and draws it; the server only says who slashed, where and which kind. Limit slashes drawn per screen. Not load tested.

## rami's standard: multi-layered particles
Every effect is several particle layers, each with one job, timed one after another. Order from back to front: dark edge, soft glow, body shape, bright core, flash, breakup, leftovers. Never one emitter doing everything.

## Four ways to build a slash in Roblox
| Way | Use it for | Watch out |
|---|---|---|
| Flat particles (as above) | M1 hits, fast combos, anything spammed | each particle is flat; a flat ring vanishes when seen edge-on |
| Flipbook particle | a sweep that eases, breaks up or has hand-drawn frames | low-memory phones can turn flipbooks off; keep a good still first frame |
| Mesh crescent with a scrolling texture | heavy and finisher slashes that must read from any side | one object each, moved by code; needs modelling |
| [[Beams and Trails]] (Trail on the blade, Beams for fixed arcs) | the line the weapon really draws | a Trail follows the animation exactly, so it cannot be bigger than the swing |

- A slash has four parts: **base** (the shape), **highlight** (smaller, brighter, shaped like the weapon: thin for a dagger, tapered for a long sword), **support** (embers, wind, smoke, kept quieter than the highlight) and **impact** (same shapes and colours, a long thin element, moving the way the cut went). [S1]
- A mesh slash does not have to trace the blade. Make one large art-directed swipe for the move and use a thinner trail that does trace it. [S2]

## Mesh crescent, step by step [S2]
1. In Blender, over the swing animation, add a Path curve and move its points along the blade's arc (the blade crosses the middle of the strip).
2. Object data, Geometry: Extrude to make it a ribbon.
3. In edit mode tilt the points (Ctrl+T, 90) so the ribbon lies in the swing plane, and scale them (Alt+S): near zero at the tail, widest near the head.
4. Raise the curve resolution, convert to mesh: the UVs come already laid out along the length.
5. Texture it, lighter edge on the outside. In Blender the video scrolls the texture and erodes it away from the tail.
[mine] In Roblox: export as FBX, MeshPart with CanCollide, CanQuery and CastShadow off, texture moved by swapping SurfaceAppearance or TextureID frames, fade by Transparency. Roblox cannot run Blender's erosion shader, so bake it into frames.

## Making the textures
All white on black (LightEmission 1 drops the black) or white with transparency; colour it in Studio.

**Crescent from a flat strip** [S3, stills of a Photoshop video]:
1. On black, lasso a jagged "staircase" shape: long at the bottom, broken teeth along the slope.
2. Fill white, motion blur sideways.
3. Paint some streaks darker.
4. The result shown is a clean streaked crescent. The bend step itself was not on screen; a polar-coordinates filter does this (in Krita it is in the G'MIC filters; not checked).

**Shape rules** [S4]: one smooth crescent with few irregularities; wide head, narrow tail; follows the swing; the full shape lasts only 1 to 2 drawn frames.

**Tiling noise and streak textures** [S5]: Krita (free), 1024 px, black background, Shift+W for wrap-around mode, soft airbrush in white at about 40 percent, then the smear brush.

**Set for one weapon** [mine]: crescent, thin-line arcs, star flash, lopsided blade streak, soft circle, shard sheet (flipbook), smoke puff, dot. Eight images cover every slash, recoloured per magic type.

## Timing against the swing and the hit
| Moment in the animation | Effect |
|---|---|
| Wind-up | faint mist, ring or glint on the blade; nothing bright |
| Blade starts its fast part | main crescent appears, at full strength at once |
| Blade crosses the target | flash and streak, about 0.13 s after the crescent in [E1] |
| Follow-through | after-arcs, shards |
| Recovery | smoke, specks, scorch; all gone before the next hit can start |
Start the crescent from an animation marker, not from the button press. Play the flash only when the hit is confirmed, at the target; on a miss there is a crescent and no flash. [mine] The server decides the hit; the client draws.

## Kinds of slash [mine, from [E1], [W1] and the examples]
| Kind | Shape | Visible | Extra |
|---|---|---|---|
| Light (M1) | one thin crescent, short arc | 0.3 to 0.4 s | 2 streaks, small spark on hit |
| Heavy | wide crescent with dark twin, longer arc | 0.5 to 0.6 s | star flash, blade streak, chips |
| Spin | 2 or 3 crescents at different tilts round the body | 0.5 s | flat ground ring |
| Ground slam | ground arcs, ring, rising spikes | 1 to 1.5 s, scorch longer | rubble, dust |
| Stab / dash | one long thin streak with a point, no crescent | 0.25 s | ring at the start, small cross star at the end |
| Multi-slash | many small crescents and straight cut lines, one by one 0.05 to 0.1 s apart, then one big one | 1 s | keep each cut small |

**Per weapon:** dagger thinner and faster, great sword thicker with more taper, scythe a longer arc with a hooked head, spear and fists use streaks and rings instead of crescents.

**Per magic (same shapes, change colour and support layer):**
| Type | Core / body / dark | Support |
|---|---|---|
| Crimson (scythe) | pale pink / dc2240 / near black | black ribbons, red specks |
| Light | white / pale gold / amber | rays, soft motes |
| Dark | violet edge / purple / black | smoke, black shards |
| Fire | yellow-white / orange / deep red | flame licks, embers |
| Ice | white / pale cyan / deep blue | angular shards, mist |
| Lightning | white / blue-violet / navy | jagged forks, very short lives |

## Strong examples from Roblox, and what makes each good
| Example | Seen in stills | What makes it work |
|---|---|---|
| [E1] rami's slash | white crescent, star flash, after-arcs, smoke | one loud thing at a time; black edges |
| [W1] Shanks and Mihawk commission | many tilted crescents, cut lines, black-cored ribbons, ground flares | one colour plus white and black; wind-up, peak, leftovers |
| [E2] Crimson Slash showcase | red dash line ending in bursts, cross-star impact, tall rising crescent, wide ground-level sweep; blade stays red between moves | reads strongly on a dark map; each move has its own silhouette (line, star, arch, sweep) |
| [E3] Type Soul slash form | green glow raised on the blade, a long thin charge line, swirling rings with dark green edges | the weapon announces the move before it happens; swirls show the area |

Caveats: [E2] and [E3] were read from single stills seconds apart, so their timing is not known. No Strongest Battlegrounds footage was studied.

## Thicker slash: lightning combo video [V1]
Video MA-ItIlakIM "[VFX] Lightning Slash Combo", 10.9 s, 1080p. rami asked for a thicker slash, and this clip was picked from several. Watched as stills; no captions, no settings on screen. Not a Roblox build as far as the frames show, and blue-white, not crimson.

What we saw [watched]:
- A bright white core streak with a thin blue fringe, about 1.5 to 2 times thicker at the middle than at the ends, tapering to points at both ends.
- The main streak is one long shape, moving low along the ground across the swing; a second, thin blue-violet streak runs parallel under it.
- A curved arc (crescent) appears above the swing at the peak, a white rim with a thin trail behind it.
- Small sparks and dark smoke flecks around the arc; a dark-blue soft haze behind the body.
- Leftover: streaks that stay on the ground about 1 s, fading.
- Timing: the strike starts at the body, the streak is brightest at about 2.6 to 2.8 s and again at 8.0 to 8.3 s, and the arc is up at 8.0 s and gone by 8.3 s.

What we guessed [mine, not confirmed]:
- Thickness comes from a flat tapered shape (a streak texture stretched along the swing), not from a mesh.
- The white core is a second, narrower streak on top of a wider blue one.
- The thin parallel streak is a second beam or trail set at a slight offset.

How it fits the crimson scythe [mine]:
1. Keep the layers from [[Slash VFX]]: dark body, crimson main streak, bright core.
2. Widen the main streak by about 1.5 to 2 times at its middle, and taper both ends to points.
3. Put the thin crimson streak under the main one, offset a little, as the parallel second line.
4. Add one crescent arc at the peak, with a pale core and a thin trail.
5. Keep the timing: brightest at the first quarter, gone within 0.3 s after the peak.

Caveat: this clip shows the look but not the settings, and the colour is blue. Crimson is taken from our own palette, not from this video.

## Peak slash: "Which slash is better? A or B" [V2]
rami's pick: https://www.youtube.com/shorts/Jofly_dREks. Vertical short, 20.2 s, 1080x1920. Two slashes are shown, A (thin blue line) and B (fire crescent). B is the peak slash. Watched as stills; no captions, no settings. Roblox-style blocky character on a village map.

Confirmed on the earlier video: "[VFX] Lightning Slash Combo" (MA-ItIlakIM) is the real video, with title and length 10.9 s matching the page, and no ad playing at the time. [V1] stands.

### One full B slash, in steps [watched]
- 0.9 to 1.3 s: before the swing, the blade is held still; no fire yet, only a faint orange wisp at the top edge.
- 1.7 s: the crescent is fully out. Thick orange-red body, dark torn edge along the outside, a few flame tongues breaking off. Its arc is wider than the character.
- 2.2 to 5.0 s: the crescent holds almost still and changes colour. Yellow-white core over an orange body, the dark red edge on the outside, flame strands sweeping inward. The arc stays the same size, so it reads as one shape.
- 6.2 to 7.0 s: a second, longer streak across the screen, with dark red and orange; the first crescent is already fading.
- 9.2 to 9.6 s (slow-motion): the B slash again, yellow-white core, orange body, dark ragged rim outside, flame tongues on the rim.
- Around 12.5 to 16 s the short shows an unrelated game (a flappy-style clip with a "BLOX" dragon logo). It is not part of either slash; it is probably an ad or an end card.

### Measurements, estimates only [mine]
- Thickest point: about 1.5 character-head widths at the middle, tapering to points at both ends.
- Length: the arc spans about twice the character's height.
- Timing: the crescent appears in about 0.3 s, stays at peak colour for about 1 s, and fades over about 0.3 s after.

### Layers, back to front (as seen) [watched]
1. Dark rim, on the outside of the arc, torn and ragged.
2. Orange body, filling most of the crescent.
3. Yellow-white bright core, along the middle of the arc.
4. Flame strands, short tongues sweeping inward off the rim.
5. Leftover streak, a second thinner stroke following on at 6 to 7 s.
Edges: torn, not clean. Surrounding effects: flame tongues, small sparks; no ground ring or camera shake is visible in the frames.

### Recipe: thick crimson scythe slash [mine, led by V2]
1. Dark rim: a near-black crescent a little wider than the main arc, ragged edge, LightEmission 0.
2. Crimson body: the main arc, about 1.5 character-head widths thick at the middle, tapered to points at both ends. Colour is crimson, not orange.
3. Bright core: a pale pink-white stroke along the middle of the arc, about one third of the body's width, LightEmission 1 on this layer only.
4. Flame tongues: a few short strands off the rim, pointing inward, fading fast.
5. Leftover: one thinner crimson streak that follows the arc 0.2 to 0.3 s later, then fades.
6. Timing: arc in 0.3 s, held about 1 s, fade over 0.3 s. Keep the shape still during the hold.
7. Thickness: make it in the Slash VFX blade shape (crescent) first; use Beams and Trails only for the streak.
8. Test: read it from one still, then compare with the blade at rest.

Sources: [V2] https://www.youtube.com/shorts/Jofly_dREks (stills; no captions)

## Sources
- [V1] [Lightning Slash Combo](https://www.youtube.com/watch?v=MA-ItIlakIM) (stills; no captions)
- [E1] [slash vfx (rami's example)](https://www.youtube.com/shorts/icDA5Bjlvas) (stills; no captions)
- [E2] [Crimson Slash VFX showcase](https://www.youtube.com/watch?v=IRbeRTz8Pn4) (stills)
- [E3] [Type Soul, new slash res VFX](https://www.youtube.com/watch?v=3v2WLtllczE) (stills)
- [W1] [Shanks and Mihawk VFX](https://www.youtube.com/watch?v=YDrrHwNNBy0), see [[Weapon VFX]]
- [S1] [Video: Anatomy of a Slash](https://www.youtube.com/watch?v=QyI8ZS-G9nw) (captions, stills)
- [S2] [Video: sword slash VFX in Blender](https://www.youtube.com/watch?v=utOkib0-0hY) (captions part, stills)
- [S3] [Video: slash effect in Photoshop](https://www.youtube.com/watch?v=aws85A_B_T0) (stills)
- [S4] [Slash shape fundamentals](https://jasontomlee.itch.io/slashfx/devlog/629732/tutorial-2-slash-shape-fundamentals)
- [S5] [Krita wrap-around VFX textures](https://bkjam.github.io/posts/2024-11-10-krita-creating-wrap-around-textures-for-vfx/)

Related: [[VFX]], [[Combat VFX]], [[Layered VFX]], [[Scythes]]

Layered beams and trails: [[Beams and Trails]].

## Chosen slash style: hit 1 of the scythe (rami, 2026-12-24)
This is the worked example of the main VFX style in [[VFX Style]], which rami chose for the whole game. Earlier notes on this slash are replaced by that style.
- Reference: https://www.youtube.com/shorts/Jofly_dREks
- Uses slash textures from the VFX Studio plugin ([[VFX Studio Textures]]).
### Being replaced (rami, 2026-12-24): the 10-layer slash recipe
rami wants the slash rebuilt with **flipbooks and beams**, with depth layers, colour layers and glows, because the current version still felt flat. This recipe is **kept until the new build is approved**. Then it is removed or marked as replaced.

Tutorial research for the new build: [[Slash Tutorial (Twist VFX)]].

#### Old recipe (kept until the new build is approved)
Source: the scythe thread. Exact numbers live in `Models/Scythe/Studio/Tools/SlashRibbonBuilder.luau` (builder) and `SlashRibbonLayers.luau` (layers). The build changed slightly after rami first approved hit 1 (fewer overlapping beam pieces, one added backdrop layer). **rami approved this build on all four hits (2026-12-24: "aproved").** Background effects approved too ("i aprove for now").

- **10 layers**, back to front by ZOffset. Format: width / ZOffset / Gone (how fast it cools).
  - InkOut 2.2 / -0.45 / 0.8
  - InkIn 3 / -0.45 / 0.8
  - Back 12.5 / -0.2 / 0.75
  - Halo 11 / -0.1 / 1.4
  - Dark 7.4 / 0 / 0.95
  - Rim 5.4 / 0.05 / 1.1
  - Red 6.2 / 0.1 / 1
  - Hot 4.4 / 0.15 / 1.15
  - Core 6.6 / 0.2 / 1.3
  - White 3.3 / 0.25 / 1.5
  - InkOut and InkIn sit 2.1 outside and 1.9 inside the shared radius.
- **Textures:** SlashDark 123155136352068 (Dark), SlashBody 102090004613945 (Rim), SlashCore 123986666810296 (Core), SoftLine 91467824452325 (Back, Halo, Hot), flame 10816141940 (InkOut, InkIn, Red, White).
- **Beams:** flat, FaceCamera off, Stretch, LightInfluence 0. 20 per slash on hits 1 to 3 (2 pieces per layer), 10 on hit 4 (1 piece). One flat beam twists past about 180 degrees, so longer arcs need 2 pieces. Pieces overlap 7% and fade in over their last 10%.
- **Hit 1 shape:** radius 7.6, head 92 degrees, span 235 degrees, scale 1.05, Turn -196. Plus 3 flame strands, 2 skulls, a small ember burst, charge smoke and a light.
- **Colour:** near-white core, crimson, near-black. The bright layers die first and the tail is eaten first. Other weapons and magics use the same structure in their own colour.
- **Light version** (for other players past the cap): Dark, Rim and Core only, so 6 beams on hits 1 to 3 and 3 on hit 4.
- **Speed rules:** drawn only on each player's own device. Other players' slashes are capped at 6 full and 12 light on PC, and 2 full and 6 light on phones, none past 120 studs. Others redraw every second frame. Phones use half the particles.
- **Measured:** 20 players swinging all four hits: 16.4 to 17.3 ms a picture on rami's PC in Studio, no build-up over 8 rounds. Phones not tested.
- Built with beams for the glowing shape and particles for the torn edges. In a first test, flat particles (VelocityPerpendicular) put the wind arc of hit 2 on the wrong side, so beams are locked to the animation's own time.

## Why ours still felt flat: option B in motion next to hit 1 (2026-12-24)
rami: "improve the slash vfx to match better to option b because it still feels flat". Watched B from the front, from behind and in slow motion (youtube Jofly_dREks: front 4.7 to 5.5 s, back 5.9 to 7, slow 7.4 to 8.8).
1. **Shape:** B is as thick from the front and from behind as from above, so its body is curved. Ours lies on one flat plane: from behind it shrinks to a line.
2. **Light along the arc:** B goes from near-white at the blade, to orange, to a dark torn tail. Ours has the same stripes along its whole length.
3. **Light across it:** B's hot part is wide and its inner edge ends in flame tongues of different lengths. Ours is one clean white line in the middle, like a printed stripe.
4. **Dark:** in B a thin broken crust on the edges and the tail. Ours is a wide soft border.
5. **Life:** B is whole after 1 or 2 frames, then cools (yellow, orange, red) while it is eaten from the tail and breaks into torn pieces with hard edges. Ours fades evenly.
6. **Floor:** B floods the floor round him with light. Ours barely does.

rami's two extra videos the same day: n0yt3TBpDtQ (scythe slashes; wide bright body and a strong light on the floor, but full of thin lines, which rami doesn't want) and E_wt_DEoh30 at 14.4 to 16.2 s (pink and black slashes: white-hot middle, black torn rim, eaten by holes until only dark pieces are left). Both say the same as B.

More videos from rami (2026-12-24): HCATKoVAjYg at 14.3 to 14.7 s (fire slash seen from above: bright torn body, black flecks past the edges, tail thins to threads, and a **soft dark after-slash that stays a moment longer**); HP9vPQyQ7vQ (clean curved purple crescent, seen from the side it is a bowl, not a flat ring). zygPSpCW4Cc is the reference for the **gray wind**: wide, soft, torn gray-white swirls lying low over the floor round him, turning slowly and staying after the bright part. Not thin streaks.

## New build on hit 1: flipbooks and beams, synced wind, new background (2026-12-24)
**Status: on hit 1 only, awaiting rami's judgement and rami's yes to upload the pictures.** Until then the pictures exist only on rami's computer. Hits 2 to 4 keep the old recipe. Related: [[Slash Tutorial (Twist VFX)]], [[Spec Particles]], [[Background Particles]].

- **Slash:** 16 painted flame frames (`Models/Scythe/Slash3D/slash_paint.js`) shown on beams locked to the blade's clock; builder `Studio/Tools/SlashFlipbookBuilder.luau`. One wide part of the band glows white-hot, the back edge is torn black.
- **Beam facts:** a beam is plain white until its picture is loaded, and only another beam keeps it loaded. The picture offset is forgotten when a beam is switched on.
- **Gray wind (rami: "the winds are not syncd porperly"):** four soft beams (`WindArc`, two bands, one torn brush picture) and gray puffs, on the blade's own clock one frame behind. Outside and behind the slash. When the blade stops, the wind carries on 115 degrees, eases out and fades from the tail. Don't lay it over the slash (turns it pink) and don't delay it (looks out of sync). It gets only 40% of the slash's tilt, or the floor cuts it. Builder `GrayWindBuilder.luau`, switch: attribute `GrayWind` on `Scythe.Slashes`.
- **Background** (`background_paint.js`, `BackgroundBuilder.luau`), all white or gray pictures that the emitter colours:
  - Smoke: 1 black (width 1.1 to 3.4, behind) and 1 crimson (0.8 to 2.6) per spot, at 3 spots on the cut. Spread only 22, so the pair stays together; with 60 the black drifted off and read as flat gray. Bigger than this it covers the slash.
  - Embers 6 in a burst, dust 5 rolling low over the floor, floor light 0.45.
  - Aura: black and crimson flame flipbook at 3 spots on the blade, LockedToPart, only while attacking. It belongs to the scythe, so it shows on every hit.
  - Specks: a still off-centre dot, 2 black and 4 bright per spot at 2 spots, drag 10, 0.4 to 1 s, size to 0. Brightness 2, not the recipe's 20: at 4 they already turned pink.
- **Removed:** the screen edges (rami's order).
- **Measured, 20 players, all four hits, this PC (middle frame / slowest 5%):** new 33.9 to 36.7 / 51.7 to 59.2 ms, old 31.0 to 43.4 / 49.5 to 73.4, effects off 16.9 to 23.8 / 31.1 to 44.2. New and old cost the same within the noise. Phone not tested. The caps above still apply.
- **Backups:** `ServerStorage.VFXBackups` Hit1_old_background, Scythe_old_aura, Scythe_flat_slash.


## All four hits and the new ground slam (2026-12-25, newest state)
**Status: hits 1 to 4 in Studio, awaiting rami's try. Upload of the 26 pictures not approved yet.** rami's direction: "i want it to feel whole and not hollow", not too complicated: few big solid layers that move together.

- **Hits 2 to 4** use hit 1's slash. The builders loop over the hits; radius, head, span and width are in the table at the top of `SlashFlipbookBuilder.luau`. Run order: Slash, Background, GrayWind (the last two read Radius and Head from the Arc). Hit 2's arc lies upside down, so tilts and the wind's low side are flipped there. Hit 4 stands upright: its two sides lean 18 degrees each way (at 32 it looked like a fork from behind). No gray wind on hit 4, the slam has its smoke.
- **Ground slam** (`SlamBuilder.luau`, pictures from `slam_paint.js`): white flash, crimson flash, fire ring, 9 tilted slabs round a dark hole, 5 flying rocks, cracks, embers, smoke, dust.
  - The fire ring is a flat BEAM with 4 pictures. As a particle (25 studs wide) half of it vanished from some sides.
  - Smoke must start 2.4 studs up, or the floor cuts it in a straight line.
  - Freeze 0.06 s and shake only on the attacker's own screen.
- **Speed, 20 test players (this PC, clock down at 1.6 GHz, so rough):** about +30 ms a frame with effects on (combos 31 to 39 off, 62 to 73 on). The script itself is 4 to 7 ms. **Goal is 5 ms: not met.** Next: switch layers off one by one to find what costs, and cut the small ones first.
- **Backups:** `ServerStorage.VFXBackups` Hit2_ribbon_slash, Hit3_ribbon_slash, Hit4_ribbon_slash, Hit4_old_slam.

## State on 2026-12-25 (scythe work stopped by rami)

rami said to stop the scythe, so nothing here continues until rami asks.

**Rule for every effect in the game (rami):** two folders. `Core` always shows and must look whole by itself. `Extra` (more embers, richer smoke, glow, light) is only for strong devices. `ReplicatedStorage.LightBudget` decides on each player's own device: full for at most 3, lite for at most 12, nothing for the rest. The server does nothing, and hits are the same on every level.

**Speed, 20 dummies on rami's laptop, extra time per frame (rounds vary by a few ms):**

| | Strong | Weak |
|---|---|---|
| Old version, combo | about 20 ms | not split yet |
| New version, combo | about 4 ms | about 3 ms |
| New version, everyone slamming nonstop | about 7.5 ms | about 5.5 ms |

What helped: look objects up once, reuse the copies, prepare them when the scythe is first out, leave them in the world switched off.

**New slam (hit 4):** 3 flame crescents with a black copy each, a thick torn fire ring, 6 dark slabs with a glowing edge, one smoke burst, cracks that cool down. About 1.45 times bigger, looks only. Builder: `Models/Scythe/Studio/Tools/SlamBuilder.luau`. Backups in Studio: `Scythe_before_core_extra`, `Hit4_slam_before_flames`.

**Open:** hit 1 the long video's way (approved, not started), rami's yes for the picture uploads, tests on a phone and with two real players.
