# Beams and Trails

Stacking several Beams or Trails into one effect. Research 2026-12-23; nothing built or tested.
Tags: [S#] source · [mine] our suggestion, test it. Used by [[Slash VFX]] and [[Weapon VFX]]. rami's standard: multi-layered.

## What each one can do [S1, S2]
| | Beam | Trail |
|---|---|---|
| Shape | strip between two Attachments, straight or curved | ribbon left behind two moving Attachments |
| Moves texture | `TextureSpeed` (texture cycles per second, confirmed), `SetTextureOffset` | `TextureMode` decides how it scales and moves |
| Width | `Width0`, `Width1` in studs | distance between the Attachments, scaled by `WidthScale` over life (0 to 1) |
| Curve | `CurveSize0`, `CurveSize1`, `Segments` (default 10) | follows the motion |
| Layer order | `ZOffset` in studs | [check] |
| Blend | `LightEmission` 0 normal, 1 additive; `LightInfluence` 0 ignores scene light; `Brightness` | same |
| Length | from the Attachments | `Lifetime` 0.01 to 20 s, `MinLength`, `MaxLength`, `Clear()` |
| Edge-on | set `FaceCamera` | set `FaceCamera` |
This corrects the earlier [check] in [[Combat VFX]]: Beam TextureSpeed exists.

## A layered melee trail, from a shipped creator recipe [S3]
Jujutsu Shenanigans' in-game move builder, settings shown on screen. All layers last 0.33 s and start together:
| Layer | Colour | Opacity | Size |
|---|---|---|---|
| Base trail | red 255,0,0 | 0.7 | 1 |
| Energy 1 | red 255,0,0 | 0.5 | 0.5 |
| Energy 2 | black | 0.5 then 0 on the card (not clear) | 0.3 |
| Energy 4 | dark red 50,0,0 | 0.3 | 0.3 |
Takeaway: one wide soft base, narrower brighter core, black and dark-red accents, all the same length. These are that game's builder numbers, not Studio properties.

## Our trail stack for a blade [mine]
Each row is one Trail with its own Attachment pair on the weapon, so the widths differ. Positions are along the blade, 0 at the grip end, 1 at the tip.
| Order | Name | Attachments | Lifetime | Texture and blend | Transparency |
|---|---|---|---|---|---|
| back | Dark | 0.3 to 1.1 | 0.22 | torn edge, near black, LightEmission 0 | 0.3 to 1 |
| 2 | Body | 0.4 to 1.0 | 0.18 | streaked, crimson, 0.5 | 0.2 to 1 |
| 3 | Core | 0.8 to 1.0 | 0.12 | soft line, pale pink, 1 | 0 to 1 |
| front | Edge sparks | 0.95 to 1.05 | 0.25 | broken dashes, pink, 1 | 0.4 to 1 |
- `WidthScale` 1 to 0 so each tail tapers.
- The back layer lives longest, so the dark is what is left.
- All `Enabled = false` in Studio; code switches them on at the swing's start marker and off at its end marker.

## Our beam stack for fixed lines (charge lines, chains, arcs) [mine, from S4, S5]
| Order | Name | Width | TextureSpeed | Look |
|---|---|---|---|---|
| back | Haze | 2.0 | 0.5 | soft glow, crimson, transparency 0.6 |
| 2 | Body | 1.0 | 2 | scrolling wavy energy |
| 3 | Core | 0.3 | 0 | solid pale pink |
| front | Crackle | 1.4 | -3 | thin jagged, mostly transparent, scrolls the other way |
- Different speeds and one reversed layer stop the repeat being visible.
- Two Beams with opposite `CurveSize` signs cross into a twist.
- A short beam ring (curved beams end to end) makes the cone and hoop shapes shown in [S5].
- Fade a beam by tweening a NumberValue that code maps to Transparency, since Transparency is a sequence.

## With the particle layers
Trail = the true path of the blade. Particles = everything bigger than the blade (crescent, flash, shards, smoke). Beams = lines that stand still (charge, chain, ground cracks). One swing: Trail stack on for the fast part, particle template cloned at the start marker, flash on the confirmed hit.

## At 100,000+ players [mine]
Trails and Beams are drawn by each client. Own weapon: full stack. Other players: Body and Core only. Far away: none. Four layers times many players adds up, so this cap matters. Not load tested.

## Sources
- [S1] [Roblox Beam reference](https://create.roblox.com/docs/reference/engine/classes/Beam)
- [S2] [Roblox Trail reference](https://create.roblox.com/docs/reference/engine/classes/Trail)
- [S3] [JJS layered melee trail](https://www.youtube.com/watch?v=eqMC6YDecVU) (stills with settings cards)
- [S4] [Video: Sol's RNG particles and beams](https://www.youtube.com/watch?v=OtauJt3ZV-M)
- [S5] [Video: Roblox beams](https://www.youtube.com/watch?v=yK_BSF3p8sk) (stills only, no captions)

Related: [[VFX]], [[Combat VFX]], [[Layered VFX]], [[Roblox Particle System]]
