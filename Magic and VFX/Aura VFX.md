# Aura VFX

Auras around characters, weapons and pets. Research 2026-12-23; nothing built.
Tags: [S#] source · [mine] suggestion.

## How artists build them in Roblox [S1, S2]
- Keep a **template rig** holding all attachments and emitters; copy them onto the matching body parts when the character spawns, then turn them on and off. [S2]
- Looping layers plus a one-time **burst** when it activates, and a ground effect that follows on its own invisible part. [S2]
- Layers: soft body glow, rising streaks, a few drifting motes, ground ring. [S1, mine]
- Soft fading texture for glows; two copies half a lifetime apart avoid flicker. [S1]
- Randomise Rotation and RotSpeed; off-centre textures with slight spin look alive. [S1]
- Size over time often looks better than transparency fade for long-lived specks. [S1]
- One small PointLight at most, and none on phones. [S1 uses lights; limit is mine]

## Our rules [mine]
- An aura must not hide the character or enemy wind-ups: keep the middle clear and the opacity low.
- Three levels by rank or tier: glow only, then motes, then streaks and ground ring.
- Server only says "aura on, type, level"; each client draws.
- Budget: full aura for yourself and the nearest few, glow only for others, nothing far away. With many players in one server, auras are always on, so they cost more than any spell. Not load tested.
- The new Detail and Warp particle effects would suit auras but are beta ([[Layered VFX]]).

## Second pass: what the frames and captions show
- **Aura [S1], stills:** ground ring glow, soft body glow, rising sparkle specks and thin ring lines, all at low opacity so the character stays readable. An earlier stage is just blue motes plus a large thin ground ring, so it can be built up in tiers. Textures come from flipbook and smoke libraries.
- **Transformation [S2], captions:** one rig template holds emitters, attachments and beams in folders (fire, wind, glowing eyes); the server copies them onto the matching body parts at spawn. Looped effects (aura) and one-time bursts (transform, lightning) are kept apart. The ground effect is its own invisible part that follows the player. One burst sound, then a looped one.
- [mine] For us: the server should send only the on/off state and let each client attach the emitters, so effect trees are not replicated to everyone.

## Building blocks for an aura [S3]
- LightEmission 1 removes the dark parts of a texture. ZOffset sets front or behind (2 put sparkles over the part, 0 behind).
- Rotation and RotSpeed matter most for how a texture reads.
- Still specks: Speed 0.01, locked to part so they follow the player.
- Emitter shapes: cylinder for a column, disc for a ring, sphere with "Surface" style and VelocityPerpendicular for a shell outline.
- Beams between two attachments give curved ribbons around the body; stills show a soft green glow built with beams around a rig.

## Sources (S1: stills and captions; S2: captions, plus a few stills of the settings)
- [S1] [How to Learn Roblox Aura VFX in 1 Hour](https://www.youtube.com/watch?v=u2o-wHKDlpw) (part)
- [S2] [How to ACTUALLY Use VFX in Roblox](https://www.youtube.com/watch?v=TkNZETIu0CM)
- [S3] [Video: Sol's RNG auras, particles and beams](https://www.youtube.com/watch?v=OtauJt3ZV-M) (captions part, stills)

Related: [[VFX]], [[Layered VFX]], [[Magic VFX]]

Auras around the weapon itself: [[Weapon VFX]].
