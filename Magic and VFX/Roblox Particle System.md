# Roblox Particle System

What Roblox effects can and can't do. From Roblox's docs as of 2026-12-23.

> **A browser preview is not Roblox's particle system.** A preview page can show the idea, but blending, sizes, layering and limits differ. An effect counts as final only after it is seen in Roblox Studio, at the lowest and highest graphics quality.

## The pieces
| Piece | Good for | Can't do |
|---|---|---|
| [ParticleEmitter](https://create.roblox.com/docs/effects/particle-emitters) | Sparks, smoke, glows, flashes, rings | Emit 3D meshes: every particle is a flat image. No collision, and no script control of one particle |
| [Beam](https://create.roblox.com/docs/effects/beams) | A textured strip between two Attachments, straight or curved (cubic Bezier) | Leave a history behind, or collide. It is flat, so it can vanish edge-on unless `FaceCamera` is on |
| [Trail](https://create.roblox.com/docs/effects/trails) | A ribbon left behind two moving Attachments | Show anything while its Attachments stand still |
| [Attachment](https://create.roblox.com/docs/reference/engine/classes/Attachment) | The point an effect starts from; ends of Beams and Trails | Show Sphere or Cylinder emitter shapes correctly (use a Part for those) |
| Flipbook texture | An animated particle (2x2, 4x4, 8x8 or custom grid) | Run faster than 30 fps. Devices low on memory turn flipbooks off |
| Mesh or Part effect | Real 3D shapes: rocks, slabs, rings, shards, moved by tweens | Come free: each is an object the device must draw |

## Properties that matter
| Property | What it does |
|---|---|
| `Texture`, `Color`, `Size`, `Transparency` | The look, over each particle's life. Fade in and out to avoid popping |
| `LightEmission` | 0 blends normally, 1 adds light. High values on many layers wash to white |
| `Brightness`, `LightInfluence` | Brightness applies when LightInfluence is 0 |
| `ZOffset` | What draws in front, without changing screen size |
| `Lifetime` | Capped at 20 s |
| `Speed`, `Drag`, `Acceleration`, `SpreadAngle` | Movement |
| `Orientation` | Face camera, along velocity (streaks) or flat across it (ground rings) |
| `LockedToPart` | Particles move with their source |

Full list: [ParticleEmitter reference](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter).

## Burst or rate
- **Burst:** `Enabled = false`, then `Emit(n)`. For impacts, flashes, anything with a moment. Exact count.
- **Rate:** particles per second while enabled. For auras, trails and charging. Turn it off when done; live particles finish their lifetime.
- One emitter makes at most 400 particles a second (100 on mobile). Live particles are about rate x lifetime.

## Phones and many players
- Big, overlapping, see-through particles cost the most (fill rate). Fewer and smaller is cheaper than a high count.
- Draw effects on each player's device; the server only says what happened.
- At most 255 [Highlights](https://create.roblox.com/docs/reference/engine/classes/Highlight) per client.
- [UnreliableRemoteEvent](https://create.roblox.com/docs/reference/engine/classes/UnreliableRemoteEvent) suits cosmetic events: 1,000 bytes per payload.
- **100,000+ players:** they are spread over many servers. What matters is one screen in one server, so cap effects by count and distance.
- Studio's frame rate is not a phone's. Test on a real phone.

## How our moves use them
| Move | Emitters | Beams | Parts | Other |
|---|---|---|---|---|
| [[Light Beam]] | Hand glow, shaft extras, explosion bursts, flipbook rings | Shaft and gold streams | Crater | Hit reaction |
| [[Light Teleport]] | Sparks and burst | Streak and ribbons | Invisible holders only | Highlight |
| [[Light Kick]] | Mirrors, streaks, slash, blast | Slash, zigzag, blast | Crater | Highlight, camera |
| [[Light Flight]] | Ball, motes, bursts, trail particles | Charge strips | None noted | Highlight |

**Shared limits:** `LightBudget` caps other players' effects at 6 full and 12 lite (2 and 6 on phones). The beam, teleport and kick zigzag use it; each move also has its own caps, so not every effect goes through it. None of this has been load tested.

Back to [[VFX]]. Used by [[Creature Workflow]].

Combat effect layers and budgets: [[Combat VFX]].
