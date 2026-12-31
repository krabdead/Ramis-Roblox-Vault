# VFX Workflow

**Ponytail:** the simplest way that fully delivers what rami asked for, at the quality, look and depth rami asked for.

The steps for making any effect. Read this before starting. Part of [[VFX]].
Read first: [[VFX Style]] and Game Style.

A full move uses the combined prompt in [[Move Workflow]]. This note's sheet is only for an effect on its own. The page shows poses and timing only; effects are approved in the Studio test place, not on the page.
The main VFX style is [[VFX Style]] (rami, 2026-12-24). The scythe hit 1 is its worked example in [[Slash VFX]]. Background effects follow the same style, quieter.

## Steps
1. **Look at the style.** Read [[VFX Style]]. Pick the effect's kind from [[Spell Kinds]] (charge, cast, projectile, beam, impact, area, looping aura).
2. **Textures first from the plugin.** Use the textures in rami's Studio plugin "VFX Studio" first. Make new textures only where nothing in it fits (rami, 2026-12-24). Most effects need no new textures. What the plugin offers so far, and the ids: [[VFX Studio Textures]].
3. **Get a reference sheet.** After rami describes the effect, write rami a reference-sheet prompt from [[Reference Sheet Template]]. Rami generates the image and sends back the picture they like best. The effect is planned from that picture, not from the text alone. Keep the prompt with the weapon's or spell's notes ([[Scythe Special Move 1 Prompt]] is the example). If rami sends a video, get a real frame of the effect first; rami's own screenshot is the target. For energy, never write "bullet" in a picture prompt (it drew metal bullets): say "beam of pure energy" and list what it must not be.
4. **Explain before building.** In plain words: what the effect looks like, how it is built, and how it holds up at 100,000+ players (see step 14). The sheet shows the look, not the real effect. Wait for rami's yes before building anything (project rule 2).
5. **Pick the colour for the situation.** Any colour that fits the weapon's or spell's own theme and the situation.
6. **Shape the effect.** One big readable shape, clear from one still.
7. **Add the dark layer.** Every effect of any shape gets a dark layer behind the bright colour, following the same shape ([[VFX Style]]).
8. **Build in layers.** Every effect is several layers: the dark layer, the main colour, a bright core, streaks or sparks, smoke or dust, and debris or a ground mark where it fits. Glow stays in one layer, because stacked glow washes out to white ([[Combat VFX]]). Keep the glow low enough that the color stays, and check for color shift. The layers start and fade at slightly different times.
9. **Add the wind-up and the leftovers.** Wind-up is quiet; leftovers fade by transparency, never pop.
10. **Use 3D meshes when needed.** Use them where flat particles can't give the shape, such as crystals, spikes, crescents, rings or rocks. Big energy shapes are real 3D meshes made in Blender with particles on top (flat glowing ribbons washed out to white and were rejected). Use what the look needs, as few and simple as possible, and reuse them. Check the mesh count: the 1,903-mesh warning in [[Showcase Study]] shows what goes wrong. Making the meshes is 3D modeling and runs on Opus 5.6 (project rule 7); see [[3D Modeling]].
11. **Add debris only if the kind needs it.** 10 to 16 small pieces per hit, pooled, gone in 1.5 to 2 s ([[Craters]], [[Showcase Study]]). Slam hits (such as the scythe's hit 4 and M2 slam) get ground debris where it fits: rock pieces thrown from the impact circle, a few large shards rather than many small ones, one shared pool, and the pieces removed by the pool, not by one script each ([[Showcase Study]], rock section).
12. **Build it in Studio as real objects.** Build one single beam or effect first, next to the reference, and show it to rami early. Then build the whole effect, then put it in the move. Models, UI, remotes, scripts and particles exist in the Explorer. Code may find, clone, show or move them, but must not create them with Instance.new (project rule 9). Effects are approved here, in the Studio test place, with real particles, beams and meshes. Save a backup before building, and build only after rami's yes (project rule 2).
13. **Set the budgets.** Pool everything. Phones get half the rates. Distance limits: full effect near, sparks and dust only further. See [[Combat VFX]] budgets and [[Roblox Particle System]].
14. **Test and check at scale.** Check it reads in one still. Compare shape, color, size, spacing and camera angle with rami's reference. A VFX professional reviewer judges it in motion. Test on desktop and on a phone. Count the meshes and check the frame rate. Confirm it holds at 100,000+ players: the server sends one small event per cast, and each device draws only what players can see. The server draws nothing ([[Combat VFX]]).
15. **Update the notes.** Mark the effect's state in its note and in [[VFX]].

**Timing rule:** the "under 1.5 s" limit is for one-time effects only (casts, impacts, slashes). Looping auras, held beams and lasting areas are exempt; they follow their own kind's rules in [[Spell Kinds]].

## Sources behind the steps
- Style and look: [[VFX Style]]; example videos in [[Showcase Study]].
- Kinds and tier growth: [[Spell Kinds]], [[Magic VFX]].
- Build limits: [[Combat VFX]], [[Craters]], [[Roblox Particle System]].

## Background effects for attacks (rami, 2026-12-24)
rami's feedback: the attacks "feel hollow" without background effects. Attacks get the effects below, built as real objects in Studio.

Our method for weight, emotion and background effects. It is still being tried on the scythe's hit 4; nothing is approved as final yet.
- **Weight:** a slower wind-up, then a very fast cut, and a tiny freeze when the hit lands. His hips, chest and shoulders pull the scythe, and it drags him a little after the swing. A small camera shake, stronger on hit 4.
- **Emotion:** angrier poses, with head down, staring at the target, chest forward and legs wide. His face changes during the hits: gritted teeth, then a shout on hit 4. He breathes heavily for a moment after the last hit.
- **Background effects:** speed lines and a gust of wind with each swing. Dust and small stones from his feet. Dark smoke and crimson embers float around him during the combo. On hit 4 the screen darkens for a split second, with a crimson flash and a shockwave ring.
- **Where it lives:** the poses are made in Blender ([[Animation Workflow]]), and the effects are real objects in Studio ([[VFX Workflow]]). Camera, screen and face changes run only on each player's own device. Nearby players see fewer particles. The server sends no extra messages, so it holds at 100,000+ players.
