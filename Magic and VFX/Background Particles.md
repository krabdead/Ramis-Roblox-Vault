# Background Particles

Ambient effects in the world: floating dust, leaves, embers, fireflies, fog and magic motes. Research 2026-12-23; nothing built. Rules for sources are in [[Research Workflow]].

Tags: [S] read from a source · [mine] suggestion, easy to change.
Watched vs read: **no video was watched in this pass.** Search result pages were read as titles and descriptions only. Everything under [S] comes from DevForum threads and Roblox's docs, read as text.

## By area (suggestions)
| Area | Particles | Colour | Density |
|---|---|---|---|
| Forest / field | Leaves, pollen, a few fireflies at dusk | Green, gold | Low |
| Ruins / old town | Dust motes in light shafts | Cream, pale grey | Low |
| Mountain / snow | Snow flakes, wind streaks | White, blue | Medium |
| Lava / forge | Embers, heat shimmer | Orange, red | Medium |
| Dark magic zone | Dark motes drawn inward | Violet, black with a bright rim | Low |
| Light (our magic) areas | Light motes, glints | Near white, cream | Low |

Keep one or two types per area so players can read the place.

## By weather and time of day
- [mine] Dusk and night: fireflies or motes appear; they fade out at dawn.
- [mine] Rain: no floating dust; short streaks only near the player.
- [mine] Fog: a few large soft puffs, not many small dots.
- [S] Roblox Creator Docs describe Atmosphere and lighting as the base for weather and time of day. Not read in full in this pass; check the lighting docs before building.

## How they are made in Roblox
- [S] A ParticleEmitter with a texture. Random starting size and speed in NumberRange, transparency fading over life. One thread used exactly this for fireflies: the emitter sits in a part scaled to cover the area. Source: [Firefly effect thread](https://devforum.roblox.com/t/how-do-i-make-this-firefly-effect/1890784). The top answer (ParticleEmitter step-by-step, 10 likes) was read as text; the thread gives no lifetime or rate numbers.
- [S] A dust example from Roblox's basic VFX tutorial: a very high rate (50000) for a dense dust cloud, with lifetime 1 to 10 seconds and the emitter in a large invisible volume. Source: [Roblox basic VFX tutorial](https://create.roblox.com/docs/tutorials/curriculums/core/building/create-basic-visual-effects). This is a tutorial example, not a recommendation: a rate that high would be too heavy for phones.
- [S] Roblox ParticleEmitter docs: particles per second times lifetime is the count alive at once; `Emit` gives a burst; `Drag`, `Acceleration` and `SpreadAngle` shape motion; `LightEmission` brightens overlap. Source: [ParticleEmitter reference](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter).
- [mine] Floating motes drift slowly: small Speed range, a tiny Acceleration upward or a slow sine via `Drag`. Keep rotation low.

## Where the emitters live (rule 9)
- [mine] Place one emitter part per area in Studio, named by area, in the Explorer. Scripts only turn them on, off or move them. No `Instance.new` at runtime.
- [mine] Weather and time of day: scripts change `Enabled`, `Rate` and `Color` on the existing emitter.

## Keeping it cheap on phones and with many players
- [S] Roblox docs: one emitter makes at most 400 particles a second (100 on mobile). Use this as the ceiling. Source: [Roblox Particle System](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter).
- [mine] Background motes are client-only. The server does not need them, so the server load is zero (matches the rule in [[Roblox Particle System]]).
- [mine] Only emitters near the camera run. Turn off far areas each few seconds.
- [mine] Limit each area to a small count: a few dozen live motes, not thousands. Check it on a real phone.
- [mine] At 100,000+ players, each player only sees their own screen, so cost is per screen. Ambient effects scale with that, not with the server.
- Not tested. Needs a real phone check.

## Sources (read as text, no video watched)
- [Firefly effect thread](https://devforum.roblox.com/t/how-do-i-make-this-firefly-effect/1890784)
- [Snowing sky thread](https://devforum.roblox.com/t/how-to-make-a-snowing-sky/1733685) (title only, not read)
- [Roblox basic VFX tutorial](https://create.roblox.com/docs/tutorials/curriculums/core/building/create-basic-visual-effects)
- [ParticleEmitter reference](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter)
- Video titles only (not watched): [Particle tutorials playlist, Threasto](https://www.youtube.com/results?search_query=roblox+studio+footstep+dust+particles+tutorial)

Related: [[VFX]], [[Roblox Particle System]], [[Movement Particles]], [[Magic VFX]]

## Seen in video (stills, 2026-12-23)
Watched as stills only: 2 videos, a few frames each. Not full watches.
- **Seen:** [Roblox Ambience Particles Tutorial, Jam Pro (4 years old, 22K views)](https://www.youtube.com/watch?v=CBUCLlYQuXo). At 0:30 the Studio view shows a flat grey test scene and a part with small emitter dots drawn around it. At 2:30 the view shows many small sparse motes floating over a grey floor, the look of drifting air dust. The narration says the speed was set to about 0.25 ("I would say 0.25 is all right"). The settings panel shows an emitter with Shadow off and transparency set.
- **Seen, and it matches our plan:** sparse, small, slow motes in a flat area. No large sprites.
- **Read, not seen:** the rest of the video (the settings and the other effects). Not checked.
- [mine] Start speed at 0.25 for motes, as the video says. Check it on a phone.

## More seen (2026-12-23)
- **Seen:** [How to make snow in Roblox Studio (Weather Simulation), Tutorial Pad (11 months old, 1.7K views)](https://www.youtube.com/watch?v=b-ISIZFJVPs). At 1:50 the Studio view shows small white flakes falling over a large flat grey plane around the character. The caption says the snow is spawned "right in front of the player" and that "players will only see the snow, not the source". At 2:50 the scene shows the flakes falling in a wide area. The emitter itself is placed high above the player, not in the view. Frames: 3 of 149 seconds.
- [mine] Weather follows the player: one emitter sits above the character, in a part that moves with them, and its Rate and Color change with weather.
- **Seen, weak:** [Firefly Particles, YHA Official (4 years old, 338 views)](https://www.youtube.com/watch?v=nDxCF5kcK9w). A 19 second in-game clip. A few small dim orange dots near the bottom edge. Too short to judge size or count.
- **Not found:** a finished Roblox game mixing leaves, embers and fog in one area. Searches gave only tutorials and short clips. Leaves, embers, fog, rain and magic motes are still text-only.

## Ranked: most value for least cost (first draft)
1. One ambient mote emitter per area: sparse, small, slow (the Jam Pro setup, speed around 0.25). Cheapest and matches the area colours above.
2. Snow or rain as a weather emitter above the player that follows them (the Tutorial Pad idea). Turn off in indoor areas.
3. Fireflies at dusk: a few dim glows in a low-density box, faded out by the time-of-day script.
4. Leaves or embers as a flat-oriented emitter, only in the forest and forge areas.
5. Fog: a few large, very soft puffs (not many dots). Check the cost on a phone first; large soft sprites are the most expensive kind.
