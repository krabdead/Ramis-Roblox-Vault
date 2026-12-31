# Scythe Special Move 1 Plan

**Name:** Crossing Death, the scythe's first move. **Key:** none yet (rami, 2026-12-23). Order: after rami approves the scythe's current work. Weapon moves and magic moves never share a key (rami, 2026-12-23).

Status: **animation approved by rami 2026-12-24 and in Studio (`Anims.CrossingDeath`, 73967967786998). The code and effects wait for rami's yes, see [[Scythe M1 and M2 Plan]].**
From: [[Scythe Special Move 1 Prompt]] (effects), [[Scythe Special Move 1 Animation Prompt]] (poses), [[VFX Style]], [[Animation Workflow]].
All numbers are suggestions until rami picks.

## Timeline (seconds)
| Time | He | Effect |
|---|---|---|
| 0 to .45 | sinks low, scythe goes back high over his right shoulder; hands switch, right hand on top | streaks and dark smoke gather, small skulls rise |
| .45 to .57 | slash 1, upper right to lower left, big step | first crescent, first diagonal ground cut |
| .57 to .85 | body keeps turning, scythe carries round, hands switch back | first crescent hangs in the air |
| .85 to .97 | slash 2, upper left to lower right, deepest lunge | second crescent closes the X, second ground cut |
| 1.05 | holds low | X flies off, skulls and two ground trails with it |
| up to .4 later | settles to ready; free to move at about 1.4 | X flies at 150 studs a second |
| next .5 | | about 16 thin slashes in a ball round the target, skulls burst out |
| last | | one flash, one big skull, shards and rocks; ground cuts fade over 1.5 |

## Rules
- **Aim:** direction read at the launch, from the cursor. Phone: the enemy closest to the middle of the screen, else straight ahead.
- **Burst:** at the first enemy or wall, at the cursor's point, or at 60 studs, whichever comes first. X 12 studs tall, burst radius 12.
- **Meshes (6, reused):** crescent, thin slash, skull, crystal shard, rock chip, ground cut. The rest is particles.
- **Colours:** the sheet's black becomes very dark crimson, its white a pale pink ([[VFX Style]]: no pure black or white).
- **Scale:** one small message per cast. The server checks cooldown and weapon and decides hits; it tells only nearby players; each device draws. Full effects at once: 6, phones 2, further away a simple version. Phones: 8 slashes, half the particles. Pooled.
- **Server Authority:** the character's attribute space is nearly full, so the move must not store its state there.

## Open, for rami
- Damage: 40 in total (X 10, many slashes 20, last flash 10). Light Beam does 25, Light Kick 30.
- Cooldown: 8 s. Light Kick is planned at 6.
- Key, and whether it can be stopped by a hit.

Related: [[Scythes]], [[Combat VFX]], [[Moveset Framework]], [[Hit Reactions]]

## Animation (2026-12-24, approved)
rami: "if i dont respond after you finish start working on crossed death". Only the attacker's clip is made: no effects, no enemy side, nothing in Studio.
- Files: `Models/Scythe/CrossingDeath` (`cross.py` builds it, `film.sh` renders, `check.sh` numbers). Video: `CrossingDeath_preview.mp4`.
- 54 frames at 30 fps (1.8 s). Slash 1 13.5 to 17, slash 2 25.5 to 29, X leaves 31.5, free to move 42. Travels 4.5 then 6 studs.
- The blade does not touch the floor (lowest 1 stud during the slashes); the ground cuts are left to the effects.
- Second round (2026-12-24): deeper coil and landings, 2.5 frame freeze after slash 2 (29 to 31.5), teeth face 4 to 25.5, shout 25.5 to 42. First version kept as `cross_v1.py`.
