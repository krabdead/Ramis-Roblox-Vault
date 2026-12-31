# Light Beam (Z)

First move of [[Light Magic]] (rami, 2026-12-23).

Hold Z: the left arm aims, the body turns with the mouse and stays put, and the hand glows. Let go after at least 0.5 s: the beam fires, explodes and leaves a crater.

## Numbers (read from Studio, 2026-12-23)
| Setting | Value |
|---|---|
| Least charge | 0.5 s |
| Range | 300 studs |
| Blast radius | 100 studs |
| Damage | 25 direct, down to 10 at the edge; hurts players |
| Cooldown | **0.5 s for testing. Real value: 1.5** |

## Effect layers
- **Shaft** (`Shaft`): layered Beams with gold streams twisting round a cream core, plus emitters for debris, swarm, sparks, streaks, glints, puffs and dust.
- **Explosion** (`Explosion`): gather, seed, flash, core, flare, rings, rays, shards, pieces, pillar, rising streaks, embers, afterglow. Uses rami's 4x4 ring flipbook.
- **Ground** (`Impact`): see [[Craters]].
- **Targets** (`HitReaction`): what a hit character looks like.

## Screen limits
Detailed shaft for 4 beams (2 on phones), only within 150 studs.

## State
Holding, aiming and damage worked in a solo playtest. Four quick shots ran at 56 to 58 fps.

**Not confirmed:** phones, two players, lag.

Scripts: `ReplicatedStorage.LightBeam`. PC copy: `light-beam` folder.
See [[VFX]], [[Roblox Particle System]], [[Light Magic]].
