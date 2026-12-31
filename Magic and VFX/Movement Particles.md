# Movement Particles

Dust, footsteps, speed lines and landing puffs for characters. Research 2026-12-23; nothing built. Rules for what counts as a source are in [[Research Workflow]].

Tags: [S] read from a source · [mine] suggestion, easy to change.
Watched vs read: **no video was watched in this pass.** YouTube search pages were read as titles and descriptions only (the search page rendered slowly and no video page was opened). Everything under [S] comes from forum threads or Roblox's docs, read as text.

## What each move needs
| Move | Trigger | Effect | Notes |
|---|---|---|---|
| Walk / run | Speed above a threshold, on the ground | Small dust puffs at each foot, low and behind | [mine] Stop when speed is 0, which the forum fixes all had to add |
| Jump | Jump state starts | One burst under the feet | [mine] Burst with Emit, not a rate |
| Land | Landed state after a fall | Ring of dust spreading on the ground, bigger after a long fall | [mine] Scale count and size with fall height |
| Dash | Dash starts (see [[Sprint and Dash]]) | Speed lines and a short trail | Speed lines are covered below |
| Sprint | Speed high | Streaks at the back, faint | Keep under dash so they don't stack |
| Slide / skid | Sharp turn while fast | Spray at the feet | [mine] Not researched yet |

## Trigger: which state, and when
- Roblox has a `HumanoidStateType` list (Running, Jumping, Freefall, Landed, and others). Read it from the Humanoid, not from guessed timers. Source: [HumanoidStateType](https://create.roblox.com/docs/reference/engine/enums/HumanoidStateType) (read as text).
- [S] DevForum: the most-replied approach connects to `Humanoid.Running` (which passes speed), enables the foot emitters above about speed 1, and disables them below it. Rate scaled to speed (speed × 2.5 in the top answer). Source: [Walking dust thread](https://devforum.roblox.com/t/i-want-to-make-a-dust-effect-so-like-a-particle-when-i-walk/1295770).
- [S] Another thread used HumanoidRootPart speed to start and stop a trail, the same idea. Source: [Dust trail when speed changes](https://devforum.roblox.com/t/how-do-i-make-dust-particles-on-the-player-feet-when-running/1842370).
- [S] Forum bug reports: foot trails stayed on after the foot lifted, and dust kept playing when the player stood still. Both came from not tying the stop to speed 0 or to the state. Source: [dust keeps playing thread](https://devforum.roblox.com/t/3d-walkingrunning-particles-dont-stop-even-when-the-player-isnt-moving/2455255).

## Where it lives
- Attach an emitter to the foot part (R15: RightFoot / LeftFoot; R6: Right Leg / Left Leg), or to LowerTorso for one dust spot. [S] Source: the walking dust thread above.
- [S] One thread put the emitter on an invisible anchored part at the feet and destroyed it after a set time. We don't do that: it makes new objects in the game. [mine] Keep emitters inside the character model that exists in Studio (rule 9).

## Emitter settings used in the sources
| Property | Source value | Notes |
|---|---|---|
| Texture | A custom dust image | [S] Make it yourself. Some threads asked about dust looking like dust, not a dot |
| Transparency | About 0.7 to 0.9 start | [S] Fade out over life to avoid popping |
| Size | About 0.3 | [S] Randomise per particle, which a reply recommended |
| Lifetime | About 1 second | [S] Min and max for variety |
| SpreadAngle | About 10 by 10 | [S] Keeps the puff low |
| EmissionDirection | Back | [S] So dust trails behind the foot |

## Speed lines and dash
- [S] A DevForum thread on speed lines from velocity: an invisible anchored part with a ParticleEmitter. Emission rate scales with speed above a threshold (speed minus 50, divided by 100, times 16 in one version). The part moves along the velocity direction. Source: [Speed lines from velocity](https://devforum.roblox.com/t/how-to-make-this-type-of-speedwind-lines-based-on-player-velocity/3560980).
- [S] Another reply clones a disk-shaped part and uses a partial shape so the lines don't clip into the camera. Same thread.
- [S] The thread says "VelocityParallel" orientation and a 40° spread. Lines stretch along the motion.
- [mine] Use Beam or Trail for the long streaks, emitters for the small sparks. Trail needs its two Attachments to move (see [[Roblox Particle System]]), so attach them to the character.

## Landing
- [S] Roblox's own basic VFX tutorial does not cover landing. Only general emitter setup.
- [mine] A ring of dust is a flat Part with a tween (the ground-ring case in [[Roblox Particle System]]) or a burst of flat particles with `Orientation` set to flat across the ground. Pick one and test it on a phone.

## Ground type
- [S] One forum-linked video idea: Roblox `Humanoid.FloorMaterial` picks the dust. Sand, grass, snow and stone each get their own texture or colour. Source: a video description (not watched) from the video list in the search: [Footstep particles by material](https://www.youtube.com/results?search_query=roblox+studio+footstep+dust+particles+tutorial).
- [mine] Keep the colour set small: four ground types, each one texture plus one colour tint. Read the material once per step, not every frame.

## Keeping it cheap on phones and with many players
- [S] A thread recommends a LocalScript in StarterCharacterScripts so the effect plays only on each player's device and costs the server nothing. Source: [Walking dust thread](https://devforum.roblox.com/t/i-want-to-make-a-dust-effect-so-like-a-particle-when-i-walk/1295770).
- [S] Another thread warns that server scripts and ReplicatedStorage triggers caused lag; a RemoteEvent to all clients was the fallback. Source: [3D running dust thread](https://devforum.roblox.com/t/how-to-go-about-making-3d-running-dust-particles/3078334).
- [mine] Only the local player's feet and the nearby players' feet get emitters. Far players get none. This matches the cap rule in [[Roblox Particle System]].
- [mine] Low rate on foot dust, so two feet × a few puffs a second stays small. No big overlapping sprites.
- [mine] At 100,000+ players the cost is per screen, not per server. Cap the number of visible characters with emitters, and skip them past a distance.
- Not tested. Needs a real phone check.

## Sources (read as text, no video watched)
- [Roblox Creator Docs: HumanoidStateType](https://create.roblox.com/docs/reference/engine/enums/HumanoidStateType)
- [Roblox Creator Docs: ParticleEmitter](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter)
- [Walking dust thread](https://devforum.roblox.com/t/i-want-to-make-a-dust-effect-so-like-a-particle-when-i-walk/1295770)
- [Dust under the feet when running](https://devforum.roblox.com/t/how-do-i-make-dust-particles-on-the-player-feet-when-running/1842370)
- [3D running dust (Mario-style)](https://devforum.roblox.com/t/how-to-go-about-making-3d-running-dust-particles/3078334)
- [Dust keeps playing when standing](https://devforum.roblox.com/t/3d-walkingrunning-particles-dont-stop-even-when-the-player-isnt-moving/2455255)
- [Speed lines from velocity](https://devforum.roblox.com/t/how-to-make-this-type-of-speedwind-lines-based-on-player-velocity/3560980)
- [Dash particle effect (older thread)](https://devforum.roblox.com/t/i-need-a-bit-of-help-and-feedback-creating-a-dash-particle-effect/585162)
- Video titles only (not watched): [Footstep dust search](https://www.youtube.com/results?search_query=roblox+studio+footstep+dust+particles+tutorial), [Footstep sounds and effects, GnomeCode](https://www.youtube.com/results?search_query=roblox+studio+footstep+dust+particles+tutorial)

Related: [[VFX]], [[Roblox Particle System]], [[Sprint and Dash]], [[Background Particles]]

## Seen in video (stills, 2026-12-23)
Watched as stills only: 4 frames from one video. Not a full watch.
- **Seen:** [How to make a dust effect when player walk, SirY_Studio (2023)](https://www.youtube.com/watch?v=RlaQ05Eebf0). At 1:10 the screen shows the LocalScript: two dust emitters (`ef1` and `ef3`, the feet) are cloned from ReplicatedStorage into `RightFoot` and `LeftFoot`. The script connects `Humanoid.Running` and sets `Enabled = true` when speed is above 5. The narration says it is local on purpose, so the whole server doesn't see the effect. Frame: the code is readable at 0.6 scale.
- **Seen, and it matches the forum threads:** one emitter per foot, cloned from a prepared template, on for speed above a threshold, local only.
- **Read, not seen:** the rest of the video (captions and the in-game result). Not checked.
- [mine] Speed threshold 5 here, about 1 in the forum thread. Keep 5 as the starting value.

- **Seen, other engine (Unity, not Roblox):** [Dust Effect when Running & Jumping in Unity, Press Start (7 years old, 164K views)](https://www.youtube.com/watch?v=1CXVbCbqKyg). At 2:00 the frame shows a purple platformer with small pale grey-white specks trailing a running character, sparse and small. The captions say to change the start size "from 1 to 0.1". The idea (a dust trail behind the feet while running and jumping) matches the Roblox sources. Only the look is taken from it. Frames: 2 of 354 seconds.
- **Gap:** no jump-landing example watched in Roblox yet. Landing still rests on the text sources.

## Ground types (seen, 2026-12-23)
- **Seen:** [How to Add Custom Footsteps for Grass, Wood, Metal & More, MrWonderHow (3 months old, 4.3K views)](https://www.youtube.com/watch?v=GRJTD3SptWg). At 2:50 the test scene shows labelled floor tiles (Wood, Metal, Cobblestone, Brick, and more; the last labels are cut off in the frame) and a character walking across them. At 1:30 the code shows a table of materials (the narration says "at the top, you'll find the material table"), with one row per Roblox material. This is mostly a sound video; the particle half is only implied. Frames: 2 of 260 seconds (1:30 code, 2:50 scene).
- [mine] Use the same table for dust colour and texture as well as sound: one row per `Enum.Material`, read `Humanoid.FloorMaterial` once per step.
- Still missing: a grass or snow dust example watched, and water.

## Ranked: most value for least cost (first draft)
1. Walk dust per foot, local only, on speed above 5 (the SirY_Studio code). Smallest step, already proven in a tutorial.
2. Ground table by `Enum.Material` for dust colour (the MrWonderHow table). Reuses the same code as the footsteps.
3. Speed lines as a Beam or emitter tied to velocity above a threshold (the DevForum thread). Needed for dash.
4. Landing puff as a short burst with `Emit` (text sources only). Test the look on a phone before choosing a size.
5. Jump puff: one burst under the feet. Same code path as landing.
