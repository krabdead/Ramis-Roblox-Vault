# Light Kick (C)

Hold C to charge on the spot (you can be hit). Let go: you zigzag up as light, form at the top, and kick a crescent slash down onto the target.

## Numbers (read from Studio and the PC copy, 2026-12-23)
| Setting | Value |
|---|---|
| Least charge | 0.3 s |
| Each zigzag leg | 0.06 s |
| Slash flight | 0.3 s |
| Range | 150 studs |
| Blast radius | 150 studs |
| Damage | 30 direct, down to 12 at the edge |
| Cooldown | **0.5 s for testing. Real value: 6** (`TESTING` in the server script) |

## Effect layers
- **Zigzag** (`ZigzagFX`, `Streaks`): light legs, hot core first.
- **Mirrors** (`Mirrors`): thin gold frames at the corners that shatter.
- **Slash** (`Slash`): layered Beams and emitters.
- **Blast** (`Blast`): explosion, edge ring at the damage radius, short visual freeze.
- **Ground** (`Crater`): see [[Craters]].
- **Caster only** (`KickCamera`): the camera backs away to show kicker and target.

## Screen limits
8 full blasts (2 on phones); 8 posed kickers within 200 studs.

## State
Ready to play. White glare was fixed and the slash stays on screen. **Frame rate is low:** six quick kicks ran at about 36 fps in Studio, and idle readings were unsteady (44 to 48).

**Not confirmed:** sound by ear, phones, two players, lag, walls and roofs.

Scripts: `ReplicatedStorage.LightKick`. PC copy: `light-kick` folder.
See [[VFX]], [[Roblox Particle System]], [[Light Magic]].
