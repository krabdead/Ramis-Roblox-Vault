# VFX

Read first: [[VFX Style]] (the look every effect must match), then [[VFX Workflow]] (the steps for making an effect).

Main node for visual effects. Rami handles spell design and VFX, and has asked Claude to build first versions of some effects.

## Effects
| Note | Key | What you see | State |
|---|---|---|---|
| [[Light Beam]] | Z | Hand glow, layered beam, explosion, crater, hit reaction | In Studio, tested solo |
| [[Light Teleport]] | X | Turn to light, streak, reform | In Studio, look of the softer burst not confirmed |
| [[Light Kick]] | C | Zigzag, mirrors, slash, blast, crater | In Studio, frame rate low |
| [[Light Flight]] | V | Turn to light, ball and trail, landing slide | In Studio, tested with one player |
| [[Craters]] | | Ground impact shared by beam and kick | In Studio, frame rate not settled |

## How effects are built
Read [[Roblox Particle System]] before designing or changing an effect.

## Rules used so far
- Light colours: near white centre, cream, soft yellow at the edges. Cracks in craters are gold so they show on grey ground.
- Glow, but keep the colour. A slightly white centre is fine.
- Effects are drawn on each player's device and capped per screen.
- An effect is final only after it has been seen in Roblox Studio.

## Old specs
The specs in the project files (`beam-vfx`, `flight-vfx`) were written before building. Some numbers are out of date (the beam spec says an 8 stud blast; the game uses 100). Go by the notes here and the scripts in Studio.

Related: [[3D Modeling]], [[UI]], [[Light Magic]]

Combat effects for the scythe: [[Combat VFX]].

Research: [[Magic VFX]], [[Aura VFX]], [[Layered VFX]].
Example videos and what they show: [[Showcase Study]].

Particle research (2026-12-23): [[Movement Particles]] (walk, jump, land, dash, ground types) and [[Background Particles]] (ambient effects by area, weather and time of day). Nothing built.
