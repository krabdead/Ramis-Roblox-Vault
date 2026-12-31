# Spell Kinds

Tags: [S#] source, read from the article text, not watched · [watched] seen in video frames · [mine] our suggestion, test it in Studio.

## Charge
- Gather glow at the hands or the base of the spell, pulled inward. [S-kame]
- Grows to about 120 percent, then shrinks to 0 and returns to 100 as the spell fires. Timing is the hard part. [S-kame]
- One glow layer, a dust ring that scales in and fades out. [S-kame]
- [mine] 0.3 to 0.5 s, quiet, one glow layer only ([[Combat VFX]] wind-up rules).

## Cast (the release)
- Short and bright, with a flash and a few fast sparks. [S-zelda]
- [mine] 0.1 to 0.2 s. This is the one loud moment, and the peak is early ([[Magic VFX]] three beats).

## Projectile
- Two or three curved strips with a texture scrolling through them, crossing like a cross. [S-zelda]
- Fixed-distance projectiles do not work in first-person games; use timed movement or scaled meshes. [S-zelda]
- [mine] Strong head, thin trail, fades by transparency. Keep the hit area matching the outer edge ([[Magic VFX]] clarity rules).

## Beam
- Three stacked layers: a dark outer, a bright body, and a hot centre, each with a dissolve and noise on the edges. [S-kame]
- Swirling strips inside the beam. A quad at the start spins a noise texture. A scale pulse makes it throb. [S-kame]
- Layers come on in two phases; the second adds elements at the end. [S-kame, S-staples]
- [mine] One glow layer per effect ([[Combat VFX]] build rules). Use the beam settings in [[Beams and Trails]].

## Impact
- Sphere or chunks break apart, with a burst of particles that have trails. [S-kame, S-zelda]
- Cracks and squashed slashes grow and dissolve. [S-zelda]
- Screen shake and a short tint sell the hit. A point light is expensive on phones. [S-kame]
- [mine] Under 0.4 s and a single shake. [[Craters]] shows the cost limits.

## Area
- Clouds or rings made from sprites that rotate and fade. Speed up or slow the rotation over time, and fade faster to keep it readable. [S-zelda]
- Ground particles collide with a ground plane, not the whole world, which is much cheaper. [S-zelda]
- [mine] A ground ring plus one rising row of spikes per move ([[Layered VFX]] ground layer). Keep the outline clear.

## Looping aura
- Slow sparks and a soft body glow. Reuse one shader and texture across effects to cut cost. [S-zelda]
- Plain fallback without a flipbook on low-memory devices ([[Combat VFX]]).
- [mine] Cheapest kind on phones: fewer particles, no lights, and it is turned off when far away.

## Looks by magic type and growth over the tiers
- Element colours and shapes are in [[Magic VFX]] (Element identity table). Keep each element's colour set.
- Tier growth from [[Magic VFX]]: tiers 1 to 3 are the 2D main shape and leftovers; 4 to 6 add a wind-up and a ground mark; 7 to 9 add one mesh accent and small shake; 10 to 12 add a bigger area, a sky or ground layer and a sound build.
- Tier 13 (secret): own colour accent, a short screen effect, and a unique shape no other spell uses.
- Grow shapes and layers, not particle counts. Measure each tier against the cost limits in [[Combat VFX]].

## Sources (read from article text, not watched)
- [S-kame] 80.lv, "Crafting a Kamehameha-like VFX": https://80.lv/articles/crafting-a-kamehameha-like-vfx-001agt/ (charge, beam, impact; the artist's own shaders and timing; a Unity project)
- [S-zelda] 80.lv, "Creating stylized combat VFX in the Zelda style": https://80.lv/articles/creating-stylized-combat-vfx-in-the-zelda-style/ (projectiles, area clouds, impact, ground collision; the artist's own work, inspired by Breath of the Wild and Overwatch)
- [S-staples] 80.lv, "VFX staples: shape, color and motion": https://80.lv/articles/vfx-staples-shape-color-and-motion/ (three phases: anticipation, climax, dissipation; saturation peaks at the climax)
- Note: these are Unity and Unreal projects. Numbers are for ideas to test in Roblox, not Roblox facts.

Related: [[Magic VFX]], [[Showcase Study]], [[Combat VFX]], [[Layered VFX]], [[VFX]]
