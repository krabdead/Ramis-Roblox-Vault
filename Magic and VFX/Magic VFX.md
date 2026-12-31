# Magic VFX

Tags: [S#] source · [mine] suggestion, easy to change.

## Every spell reads in three beats
Wind-up (gather, quiet), release (brightest, fastest), leftovers (fade). The peak is early. See [[Combat VFX]] and [[Layered VFX]].

## Clarity rules [S1, S2]
- One clear outer edge that matches the real hit area; decoration stays inside and quieter.
- Projectile: strong head, thin trail.
- No pure white or black; reserve the widest contrast for high tiers.
- Effects leave quickly.

## Element identity [mine]
| Element | Shape | Motion | Note |
|---|---|---|---|
| Light (in game) | rays, mirrors, zigzag | instant, straight | near white, cream, soft yellow ([[VFX]]) |
| Fire | licking tongues | rises, flickers | warp beta suits it |
| Ice | hard shards | snaps, then holds | meshes for spikes |
| Lightning | jagged beams | flickers, jumps | beams plus sparks |
| Dark | soft blobs with sharp edges | pulls inward | dark body, one bright rim |
| Wind | thin crescents | sweeping | mostly transparent |

Each element keeps its own colour set, so players know what hit them.

## Tiers 1 to 13 [mine]
Grow shapes and layers, not particle counts.
| Tier | Adds |
|---|---|
| 1 to 3 | 2D main shape and leftovers |
| 4 to 6 | wind-up, ground mark |
| 7 to 9 | one mesh accent, small camera shake |
| 10 to 12 | bigger area, sky or ground layer, sound build |
| 13 (secret) | own colour accent, short screen effect, a unique shape no other spell uses |

High tiers are seen by everyone near, so give other players a lighter version (`LightBudget`, [[Roblox Particle System]]).

## Anatomy of a fireball, from a still [S-fire]
A near-white yellow core, an orange body, two or three thin **white curved ribbons** wrapping it that show speed and spin, and short thin sparks flying off. The hit leaves a separate explosion effect and a broken-ground model. The throw has its own animation.
- [mine] Same recipe for other elements: change core and body colour, ribbon shape, and the leftovers.
- The video ships a free model. Free models can hide scripts; we would build our own, not import it.

## Sources (videos: captions only, not watched)
- [S1] [VFX principles: gameplay](https://www.youtube.com/watch?v=BOE8osaPzOY)
- [S2] [VFX principles: value](https://www.youtube.com/watch?v=3DaBs-7oFhM)
- [S-fire] [Video: fireball ability](https://www.youtube.com/watch?v=KqwXv3WIcTU) (stills and captions)

Spell kinds and tier growth: [[Spell Kinds]].
Related: [[VFX]], [[Light Magic]], [[Aura VFX]]
