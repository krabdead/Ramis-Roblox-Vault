# Research: "How to Make Slash VFX | Roblox Studio" (Twist VFX)

Video: https://www.youtube.com/watch?v=zlKdwujvP2A (58:09, uploaded Apr 4, 2026)
Requested by rami. Research only: nothing built, Studio not touched, no packs downloaded or bought.

## How this was read (be exact about what is what)

- **Transcript [read]:** the full English auto-generated transcript was read from YouTube's own "Show transcript" panel, covering 0:00 to 57:57. It is auto-generated, so some words are wrong (for example "windbreathing/roo Studio", "Hinoami Chronicles", "Ran" for a creator's name). The transcript is what the artist says, not what the screen shows.
- **Chapters [read]:** the video's own chapter list: Intro 0:00, Basic Slash 0:13, Beams 9:48, Scripting Animation Events 26:02, Ground Effects 35:36, Ground Meshes 39:55, Highlight/Impact 41:42, Debris 46:16, Final Sword Effect 52:12.
- **On-screen [watched]:** only one frame was read at a legible size, at 1:15 (Zonito Visuals panel and the particle emitter properties). Theater mode was turned on, and then the player reset during a seek to 10:00 and could not be reached again in this session. **So the numeric settings below come from the narration, not from the screen, except where marked [watched].** Anything marked [guess] is my reading, not confirmed.
- **Minutes not covered on screen:** 1:16 to 58:09 have no screenshots. They are covered by the transcript only.
- **Tools the artist uses:** the Zonito Visuals plugin (flipbook and texture library, Emit, Shifter, Resize, Copier panels, slash and beam helpers), plus VFX Suite / VFX Forge (mentioned as alternatives), and Moon Animator for keyframes. A Tween-based script for timing. Plugins are not required; the narration says what to set by hand.

## Ordered build, with video time

### Chapter 2: Basic slash (0:13 to 9:48)
Goal: a dark green curved slash on a scythe-style animation, built from flat particles on a part.

1. **Setup (0:13)** Make a Part, add an Attachment, add a ParticleEmitter to it. (Narration.)
2. **Emitter numbers (0:20 to 1:09)**
   - Lifetime about 0.2 to 0.3 (he says "0 2.3", then "we're going to do .3"). [guess: 0.23 to 0.3]
   - Speed 0.01 (not 0). Reason: with Speed 0 the particle disappears; a tiny speed keeps it alive while it stays flat. Set `Orientation` to velocity perpendicular (the particle lies flat, facing the direction the speed would push it).
   - EmitCount: add it as a number attribute so the script can set it (he uses a plugin to set it, or adds an attribute named the same thing). He says: "it'll tell it how many of this particle to emit at once."
   - LightInfluence 0 (so the slash ignores world light).
   - Size about 5 to start.
3. **Texture (1:09 to 1:45)**: pick a sharp, broken-up slash texture from the plugin library (Zonito Visuals, "Slash" category). [watched] the category exists in the plugin; the texture itself is not named on screen.
4. **Loop emit to preview (1:36)**: "loop emit" so the particle repeats while he tunes it.
5. **Base colour (1:45)**: dark green first, then build on top. Rotation speed is the key knob: he raises it so the texture spins over the lifetime, and flips the sign when it spins the wrong way (he says it is "backwards", about -180 and so on). Rule he gives: with a low lifetime, the rotation speed must be well above 360 degrees per second.
6. **Layer 2: black (2:15 to 3:08)**: a second, smaller slash texture in near-black, placed under the green. Z offset only needs to differ by a little (about 0.001 per layer; he says "differ by 1,000th"). Lifetime is halved for now (he uses the plugin's retime to scale it).
7. **Transparency curve (3:16 to 3:35)**: the black layer's tail disappears too early. Fix: add a transparency keypoint so the end fades, and keep the first keypoint at 0 so it does not vanish at the start ("if you slide the end up, it'll start disappearing immediately"). Add a delay on the fade.
8. **Layer 3: bright glow (3:43 to 4:01)**: a smaller texture, brighter green, then yellow. Emit from the bottom (not the top) so the texture faces the right way.
9. **Layer 4: inner highlight (4:11 to 5:11)**: rotation speed around 120 to 130; a second, smaller copy rotated back toward the tail.
10. **Contrast (5:11 to 6:01)**: a lime or yellow-green, with a negative colour or darker tone on one copy, so the slash has contrast. He says "don't be afraid to spam slash textures because you're only emitting one."
11. **Noise layer (6:31 to 7:07)**: a textured slash with a sharp edge, used at low transparency under the main shape, "adds a little glowish look".
12. **Random pieces (7:36 to 9:42)**: EmitCount 5, random Size (about 1.5 to 0.5 in his plugin, he settles near 1.5 to 0.5), random Rotation (about 10). Then transparency fade on the whole set; a darker copy with a slower rotation so it "lags behind".

### Chapter 3: Beams (9:55 to 26:02)
Goal: a glowing, curved body that a particle slash cannot give. This is the core of the look.

13. **Attachments (10:03 to 10:29)**: a new Attachment at one end of the slash, named e.g. "9", offset 9.5 studs. Second attachment at the other end to make a semicircle.
14. **Beam setup (10:37 to 11:33)**
   - Put a beam texture on the Beam (his own texture, open-sourced in his server).
   - Attachment0 at one end, Attachment1 at the other.
   - Speed zero, with "recenter" on the beam's texture.
   - **CurveSize** = diameter / 1.5 (or diameter times 2/3). For a circle, he gets 12.6. He rotates the attachment by 90 degrees so the beam becomes a perfect semicircle.
15. **Beam options (11:38 to 12:05)**: FaceCamera ON (so it reads from above), Segments about 50 (more only if it curves), and a note that beams only render on one side in Roblox. "With quick things like slashes, it's not a huge deal."
16. **Layer several beams (12:14 to 14:55)**
   - Copy the whole beam and add several more with a jagged texture (he picks one with jagged edges).
   - Transparency ramp at the front end so the bright part shows, and at the tail to fade.
   - **Light emission** for black areas: he tries it, then puts a black copy behind instead of using light emission on a texture with black in it. "What if you just put this whole thing black and put it behind it?" That works.
   - Cut the ends with transparency (a "cut off the end" pattern: drag the transparency keypoint so the end is invisible), so the beam shows only its middle.
   - Width scaled by a multiplier on all beams together (VFX4-style: multiply the width values).
17. **Group under one attachment (15:07 to 22:04)**: put every beam under one attachment, so the whole group can be rotated with one attachment, "and it'll just turn the whole thing". Important for us: do not rotate each beam separately.
18. **Random extra beams (16:02 to 21:26)**: a set of smaller beams trailing and breaking off the main slash, "like the Hinoami Chronicles" style. Curve size tuned (he gets 55, then 5).
19. **Specks (21:56 to 26:02)**: a particle attached under a small part along the slash, with a star texture, lifetime about 0.46, emitted "back" along the slash direction, with a little acceleration. Transparency fade-in and fade-out on the sparkle.

### Chapter 4: Scripting animation events (26:02 to 35:36)
Goal: play the beams and particles on the exact animation frame.

20. **Find the frame (26:07)**: find the first frame the blade starts swinging (for a scythe, the sword does not line up with the slash; he says "it'll look fine").
21. **Script (26:48 to 27:59)**
   - Get the slash model and the beam attachment, then loop through descendants: if it is a ParticleEmitter, `Emit` it with the `EmitCount` attribute.
   - Store the width values as attributes on each beam (`Width0`, `Width1`), set at the start so the script can re-run and loop.
22. **Tween the beam (28:08 to 30:30)**
   - Each beam's Width0 and Width1 start at their attribute value times a multiplier (about 0.25), then a linear TweenService tween down to 0 over the beam's duration. This makes the beam "fade out" as it shrinks.
   - Set the attachment's CFrame to rotated 90 degrees (back to the start position), then tween the rotation to about 175 degrees (not 180, because at 180 it sometimes rotates backwards).
23. **Known Roblox issue (32:25)**: flipping particles 180 degrees on some axis breaks them, so he flips them by hand, then checks.
24. **Second slash (34:01 to 35:29)**: duplicate, name "two", same script with the next number. Timing is offset to match the pose, and the rotation is repeated for a quarter turn.

### Chapter 5: Ground effects (35:36 to 39:55)
25. **Wind particle on the ground (36:03 to 37:34)**: an attachment at the ground, a wind-streak particle with transparency up, LightEmission on (so black lines in the texture drop out), spread angle about 25, size 10 to 15, and Z offset 7 so it sits above the ground.
26. **Shockwave (37:40 to 38:09)**: a flat linear-shaped shockwave ring, not rotated. Linear shock waves look better to him.
27. **Smoke (38:17 to 39:41)**: a dark, low-transparency disc emitter (Shape: Disc) so the smoke stays in the ring. Scale the whole model up (models scale as a unit). Wind and smoke are not too bright: he says "it's really easy to make it look stupid."

### Chapter 6: Ground meshes (39:55 to 41:42)
28. **Mesh-based wind (40:02 to 41:35)**: his own mesh-tween script (attribute-based so it can be copied). Settings he reads: InitialSize 0, EndSize 1, EndTransparency 1, Material Neon (neon glows and works with transparency), duration about 5 scaled to 0.5, then placed back on the ground.

### Chapter 7: Highlight and impact (41:42 to 46:16)
29. **Highlight (41:45 to 43:29)**: a Highlight object. FillColor dark green, FillTransparency about 0.6, tweened with a circular easing style (rounder than linear), `RepeatCount` 0 and reversed for a pulse. Beam version: divide the tween time by 2 to match the slash.
30. **Impact flash (43:44 to 46:14)**: an attachment at the outer end of the slash; a small star-shaped flash particle with lifetime 0.05 (set to 1 so it actually emits), LightEmission up, growing and then fading. A second impact is copied from the slash and set to shrink over lifetime instead. "It should just be a flash of light... impacts are super simple."

### Chapter 8: Debris (46:16 to 52:12)
31. **Rocks (47:08 to 48:27)**: emit from an attachment, speed 90, transparency down, dark colour (no light emission), size shrinking over lifetime, lifetime 0.5 to 1, drag about 3 to 5, emitted from the side (40 to 180 degrees) so it makes a ring and not a column.
32. **Leaves (48:39 to 51:11)**: green, a single leaf texture (he swaps out a busy texture for it), speed up to 100 and drag 7, emit less. He used a reference (another creator's slash debris) "don't be afraid to use references". Circular wind scaled up and rotated along the slash direction.
33. **Freeze gotcha (51:46 to 52:07)**: the highlight and mesh stick if the game lags or the window loses focus; reset the effect and it recovers.

### Chapter 9: Final sword effect (52:12 to 57:57)
34. **Sword wind (52:12 to 53:08)**: copy an old wind particle, stretch it along the blade, change the transparency so it starts earlier, add an exponential curve, and speed the keypoints up 1.5x.
35. **Scripted show/hide (53:31 to 56:02)**: a script on the slash: set both beam sizes to 0, then tween them up to 25 with a Tween, so the slash appears quickly, then hide the sword mesh when the slash starts (the slash covers it, so it is switched off, not faded).
36. **Final scale (56:22 to 57:36)**: scale the whole slash model up (not the particles one by one), scale the ground to 1.3, and check it sits in the right place. Segments left at default because the beam does not curve further.

## Flipbooks (corrected after the second screen pass)

The first pass said the narration never mentions flipbooks and that the slash looked like still textures. **The screen pass corrects that for the slash layers.**

What the screen shows [watched, second pass]:
- The Zonito Visuals "Flipbooks" panel is open during the slash build. Each slash layer is picked from it, and its thumbnail is a sprite sheet (a grid of several slash frames), not a single still. Confirmed selections: "Layered Slash whitegreyblack" (1:45), "Grey Slash 4" (2:20), "Layered Slash whitegreyblack" again (3:45, the emitter shows its Texture id and a Transparency NumberSequence), "Slash28" (4:50), "Small Slash 2" (7:40).
- Explorer names the layers in the slash: Layered Slash whitegreyblack, Grey Slash 4, Glowing Slash, Slash28, Shaded Slash 28, Small Slash 2. Those names are the flipbook assets.
- Impact emitter (44:10): the Properties list has a **Flipbook** group (below Emission and EmitterShape) with **FlipbookLayout = None**. So the Flipbook settings are on the emitter, but this one isn't using a grid.
- The Properties panels for the slash emitters (1:45, 2:20, 3:45, 4:50, 7:40) are cut off above the Flipbook group, so **FlipbookLayout, mode and frame rate for the slash layers are not visible**. They must be read in Studio.
- Still textures (Zonito "Statics"): the wind (36:45 "Sideways Spec 5"), the smoke ("Poly Smoke Debris" at 40:20 and 42:00), leaf ("stylized leaf 1" at 52:20 and 55:20) are picked from the Statics panel, where each thumbnail is one image. "Stylised Smoke 23 fading" in the search at 46:40 appears as a multi-frame sprite sheet, so some smoke may be a flipbook; not confirmed.
- Beams (10:40, 12:25, 15:00): textures from Zonito "Beam/Trails" (e.g. Beam100); beams are not flipbooks.

Revised flipbook table:

| Layer | Where (video time) | Asset source | Flipbook? |
|---|---|---|---|
| Main slash body (Layered Slash whitegreyblack, Grey Slash 4) | 1:45, 2:20, 3:45 | Zonito Flipbooks | Yes, sprite-sheet thumbnail; FlipbookLayout not seen |
| Slash28 / Small Slash 2 / Shaded Slash 28 | 4:50, 7:40 | Zonito Flipbooks | Yes, sprite-sheet thumbnail; FlipbookLayout not seen |
| Impact emitter | 44:10 | Flipbook group present | FlipbookLayout = None (not a grid) |
| Beams (body and side beams) | 10:40 to 15:00 | Zonito Beam/Trails (Beam100) | No, beam textures |
| Wind and shockwave (Full Shockwave, Wind Details, Wind44) | 36:45, 52:20 | Zonito Statics | Single image per thumbnail |
| Smoke (Poly Smoke Debris, Fancy Dissapearing Smoke, Stylised Smoke) | 40:20, 42:00, 46:40 | Zonito Statics | Mostly single image; one sheet seen |
| Leaves, rocks, grass | 52:20, 55:20 | Zonito Statics | Single image |

**What we would have to make ourselves:** the sweep and broken-shard sheets in the Slash VFX note. The plugin library already has sprite sheets like these, so we could use them directly if rami's VFX Studio has the same assets; check that before making new ones.

## What to use for us

Our style: a white-hot core melting into saturated crimson, then a black torn edge; full, layered, never flat.

1. **The layer order that works here (Ch. 2, 3, 7).** Dark or black layer behind, then the coloured body, then a bright core on top, each on its own emitter or beam. This matches our 10-layer build. Keep the black layer behind the main one, as he does in 3:43 and 13:00.
2. **Beams for the body (Ch. 3, steps 13 to 17).** Beams give the curved, glowing body that flat particles cannot. This fixes the "flat" complaint: the beam is curved around the swing, and the layered beams (main, black behind, jagged copies) give depth. Use CurveSize = diameter / 1.5, a 90-degree rotation for a semicircle, and FaceCamera on.
3. **Group every beam under one attachment (step 17).** Rotate one attachment for the whole slash. This is how the scythe's beams should move too.
4. **Tween the beams to shrink (Ch. 4, steps 22 to 24).** Width0 and Width1 tween from the attribute values to 0. This gives "the tail is eaten first" for free, the timing rule we want.
5. **Start on the animation frame (Ch. 4, steps 20 to 21).** Find the first frame of the swing and emit from there, not from a button press. Our rule already says this.
6. **Black is put behind, not lit (step 16).** Use a black copy behind the colour, rather than trying to remove black with LightEmission. This matches the "dark layer" rule.
7. **Ground ring and wind (Ch. 5, steps 25 to 27).** A flat linear shockwave, a wind particle at ZOffset 7, and a dark disc emitter for smoke. This is the start of the gray wind and the ground slam. The gray wind is wide and soft, not thin streaks, so use the smoke disc with low transparency and a wider spread.
8. **Highlight and impact flash (Ch. 7, steps 29 to 30).** A short, bright star flash on the impact point, growing then fading in 0.05 seconds; plus a Highlight that pulses dark green. This is the slash hit impact. Our version should use crimson, not green.
9. **Debris ring (Ch. 8, step 31).** Emit from the side so rocks spread in a ring, not a column. This is the ground slam debris. Use dark rubble, not light.
10. **Pitfall to avoid:** the video's own warnings: beams only render on one side; flipping particles by 180 degrees can break them; the effect can freeze if the window loses focus; keep rotation under 180 per tween. Use these in our checks.

Which steps help each of our problems:
- **Flat, gray winds after the slash:** steps 25 to 27 (ground wind, shockwave, smoke disc) and step 28 (neon mesh with fade).
- **Slash hit impacts:** steps 29 to 30 (highlight pulse and star flash), and step 34 (wind along the blade).
- **Ground slam:** steps 25 to 27 (ground wind and shockwave), step 31 (ring of debris), step 36 (scale the whole model).

## Not covered or not confirmed

- Minutes 1:16 to 58:09 have no screen frames; numbers are from narration only. The exact Studio property values on screen were not read except at 1:15.
- No flipbook grid, FPS or mode was confirmed.
- The texture names and IDs used in the video are not read. The plugin texture picks are not confirmed.
- The "Ran" reference and "Hinoami Chronicles" are auto-caption guesses; the artist's exact references are not confirmed.
- Nothing was built, tested in Studio or compared against our scythe slash. That comparison is for the scythe thread.

## Second screen pass: frame log (2026-12-24)

Read at legible size in the browser's full-width view (player at native 1920x1080 scaled to ~1100 px). Frame times are the video time of the screenshot.

| Video time | Step | What the frame shows |
|---|---|---|
| 1:09 | Basic slash setup | Zonito Flipbooks panel open; particle with Orientation VelocityPerpendicular, Size 5, LightInfluence 0 (screen) |
| 1:45 | Base colour | Emitter "Layered Slash whitegreyblack", Color picker open, Texture id, Orientation VelocityPerpendicular, Size 5 |
| 2:20 | Grey layer | Emitter "Grey Slash 4", Color dark grey, Size being edited |
| 3:45 | Transparency curve | "Layered Slash whitegreyblack", Transparency = NumberSequence, Lifetime 0.6, Rate 10 |
| 4:50 | Slash28 layer | Size 10, Texture id, Transparency NumberSequence, ZOffset 0.1, EmittedDirection Bottom |
| 7:40 | Small Slash 2 | Brightness 20, Size 5.9, ZOffset 0.1, Lifetime 0.6, Rate 10 |
| 10:40 | Beam | Beam properties: LightInfluence 1, TextureMode Stretch, Texture id; curve editor Transparency |
| 12:25 | Attachment | Attachment gizmo on beam ring; green curved ribbon |
| 15:00 | Beam group | Multi-select of 3 beams; CurveSize0 12.667 (matches the 12.6 in the narration); Beam100 texture |
| 22:05 | Vfx part | Part "vfx" under wind slash, Screen Effect attributes |
| 36:45 | Ground wind | Emitter FacingCamera, LightEmission 1, Statics "Sideways Spec 5" |
| 40:20 | Ground mesh | MeshPart neon-style blue mesh; Explorer lists wind and smoke layers |
| 42:05 | Highlight | Highlight: DepthMode AlwaysOnTop, FillColor dark green, FillTransparency 0.6 |
| 44:10 | Impact | Emitter "ParticleEmitter" under impact; Flipbook group, FlipbookLayout None; Emit Rate 20 |
| 46:40 | Debris smoke | "Fancy Dissapearing Smoke" x2, Size and Transparency NumberSequence, FacingCamera, LightEmission 1 |
| 52:20 | Final model | windSlashes2 Explorer list: Full Shockwave, Wind Details, stylised leaf 1, Rock1, Grass debris, smoke layers |
| 55:20 | Sword effect script | Script code: TweenService with TweenInfo 0.25 linear, loops over beams, sets Width0/Width1 to 0, tweens up |
| 57:30 | End result | Green crescent body with a white-hot starburst at the head |

**Not sampled on screen (narration only):** 17:39, 21:56 (sampled at 22:05 instead), 26:07 to 35:36 (scripting), 37:40 (shockwave), 47:08 to 51:11 (rocks and leaves), 53:08 to 56:22 (sword wind, apart from 55:20), 57:36 (sampled at 57:30).

**Could not be read:** the Properties panel for each slash emitter below the Rate row, because the flipbook group, UV and curve values are cut off; and the Texture ids in full (partly cut off).

