# Showcase Study

What we watched in two example videos, and what we took from them. Part of [[VFX]]. Research only, nothing built or imported.
Watched = frame grabs from the built-in browser (12 to 20 stills per video, no audio, no captions). Read = page text only.
Tags: [watched] seen in frames · [read] from the page text · [mine] our suggestion, test it.

## 1. LX Studios "Roblox Combat VFX Pack | Showcase" (krxuAB4NCoE)
- Link: https://www.youtube.com/watch?v=krxuAB4NCoE. LX Studios, 1:03, 38K views, posted 9 days before the study.
- Same pack as the cover picture (see [[Combat VFX]] for our own version of the slam and slash).
- On-screen title cards [watched]: "VFX PACK", "Combat moves included", "Debris pieces, particles", "Ground rush", "Clash / Parry", "Crosscut slash", "Stormrush", "Slopes and mid-air", "Traps", "Non-stop VFX", "Them in as needed". Captions name the move types, not the parts.
- What we saw [watched]:
  - Green crystal spikes, an orange-gold burst, and a yellow flash on the ground.
  - Magenta/pink streaks in a fan, with cyan crystal burst next to it.
  - Cyan faceted shards that burst out and hang briefly, then fall.
  - Yellow sparks plus dark rubble chips thrown up from the ground.
  - A tall blue-white electric pillar with forked lightning, and a thin magenta beam line that streaks across the ground.
  - Turquoise ground spikes rising in a row (the "ground rush" look).
  - Purple and blue lightning with white core, for the parry and clash moves.
- Read [read]: "real 3D pieces and ground that breaks", 16 moves with sound, 10 looping effects that need no script, one line plays a move for the whole server. Build method is not described beyond "3D pieces".
- Takeaway [mine]: the pack mixes 3D shard pieces with light particles. Each move keeps one main colour (green, magenta, gold, cyan, blue, red), so players read the element at once. Each main colour has a bright core and one dark or black detail.
- Licence [read]: "for your own Roblox games". Commercial and redistribution terms not read. Do not import without checking.

## 2. "Rock Module Roblox VFX and SFX Progress" (mAF78P2GKPE)
- Link: https://www.youtube.com/watch?v=mAF78P2GKPE. MoldySugar, 69 s, 3.5K views, 2 years old. Developer log.
- What we saw [watched, 12 stills]: a blue sphere sits on the ground, then a burst throws many cube-like rock pieces out of a circle. They tumble, land, and settle. The pieces are light blue with a darker blue or green ground. Later stills show a blue-white ring and a dome of rock pieces around the impact, with a small dust burst and sparkles.
- What we read [read]: the description says scripting uses TweenService, modules, ReplicatedStorage and the Debris service.
- Takeaway [mine]: rock pieces reach the ground quickly, so most of their life is spent resting. Use one pool of shard parts. Move them with tweens, then remove them with Debris or the pool, not with one script each.


## 3. "Why 2.87 seconds of VFX took 81 seconds to load" (Short ohXjTrf-TiU)
- Link: https://www.youtube.com/shorts/ohXjTrf-TiU. Not an effect showcase: it is a warning about cost. 25 s, 12 stills [watched].
- What it shows [watched]: a whirl ball made in Unreal and moved to Roblox Studio. The effect lasts 2.87 s but uses 1,903 meshes, and the load takes 81 s. The tests run on desktop, then on a phone. The fix is shown as "a lighter version": fewer frames, simpler meshes, then compare again against the full version as a reference.
- Takeaway [mine]: mesh count, not effect length, is the cost. For our effects, count meshes per move, keep one or two simple meshes per effect, and build the rest from particles and beams. Test each move on desktop and on a phone before it is final.

## 4. "Purple thingy" Short (IhE0kPr8CQ4)
- Link: https://www.youtube.com/shorts/IhE0kPr8CQ4. 12.5 s, 12 stills [watched]. Tagged #tsb, so it is made for a fighting game.
- What it shows [watched]: a purple arc of sparkles with a bright head that sweeps around the ground in a loop. The tail thins and fades. Sparkle density is highest at the head. It is a trail or orbit, not a dash, and not character movement. No body or dash motion is visible.
- Fits best with: projectile and trail work ([[Spell Kinds]] projectile and looping aura), and [[Beams and Trails]]. Not a movement research topic unless the trail follows a character.
- Takeaway [mine]: one head with a thin, fading tail reads clearly. Keep sparkles near the head and let the tail fade by transparency.

## 5. "TSUNAMI" water ultimate, DevTrentt (P0Y36d222B4)
- Link: https://www.youtube.com/watch?v=P0Y36d222B4. 8.9 s, 12 stills [watched]. A big area ultimate for a fight game.
- What it shows: a wall of blue-white water rises from the ground around the caster, with a ring of ripples under the feet first. It then sweeps out as a tall wave, breaks into white spray and droplets, and spreads across the ground. Ends in a fading mist.
- Takeaway [mine]: a clear wind-up (ripple ring), one big shape (the wave), then breakup and fade. Spray droplets are the expensive part; keep their count low.

## 6. "Making Gear 5 VFX" (ppCI6CxaCPE)
- Link: https://www.youtube.com/shorts/ppCI6CxaCPE. 18.8 s, 12 stills [watched]. A transformation burst. Shown as a dev log with a title strip on every frame.
- What it shows: a ring of white light and rising white spikes, then a red beam and red forked lightning from above, then a tall orange-yellow fire column with sparks. Ends in a white-grey ring with small debris and shards.
- Takeaway [mine]: a big bright moment then fast leftovers. Red and orange are the hot colours. The column is one clear shape; the sparks sit around it.

## 7. Fire aura, "Roblox vfx" short (H-fbIQWF9Bo)
- Link: https://www.youtube.com/shorts/H-fbIQWF9Bo. 5 s, 12 stills [watched]. A looping aura around a character.
- What it shows: a fire body with a bright yellow core and dark red edges. Flame tongues lick up and flicker every frame. Small sparks drift off. Thin blue and pink wisps at the sides.
- Takeaway [mine]: a loop that changes shape each frame keeps it alive without needing many particles. Cheapest kind (see [[Spell Kinds]]).

## Projectile: not yet watched
- The fireball still in [[Magic VFX]] is from captions and one still, not a video we watched. A projectile example is still needed.

## Debris (what we took for the rock and crater notes)
- Shard count per hit, from both videos [mine]: 10 to 16 small pieces per hit, up to 30 for a big slam. The pack and the developer log both show dozens at once, so the count is kept low on phones.
- Life [mine]: pieces fly up for about 0.3 s, land, then stay 1.5 to 2 s and fade by transparency. This matches [[Combat VFX]] (rubble despawn 2 to 3 s) and [[Craters]] (crater gone at 5.6 s).
- Cost [mine]: pool all pieces, use Anchored parts or a few shared ones, Debris only as a backup. Two or three big shards cost less than many tiny ones.

## Spell effect kinds (from the two videos plus [[Magic VFX]], [[Layered VFX]]) [mine]
| Kind | Look | Timing | Notes |
|---|---|---|---|
| Charge | glow at the hands, dark dust gathers | 0.3 to 0.5 s | quiet; one glow layer only |
| Cast | flash plus a fast streak | 0.1 to 0.2 s | the one loud moment |
| Projectile | strong head, thin trail | flies, then hits | the trail fades by transparency |
| Beam | one thin line that streaks across the ground | 0.5 to 1 s | use [[Beams and Trails]] settings from [[Combat VFX]] |
| Impact | flash, ring, shards, cracks | under 0.4 s | see [[Craters]] for the cost limits |
| Area | ground rush, spikes rising in a row | 1 to 1.5 s | one spike per row keeps it readable |
| Looping aura | slow sparks around the body | keeps running | cheapest on phones: fewer particles, no lights |

Higher tiers add one layer at a time (see [[Magic VFX]] tier table): one more colour, a bigger ring, shards, a ground layer. The 13th can use a unique colour set. Keep every tier readable from one still.

## Keeping it cheap on phones and with many players [mine]
- Pool shards and emitters, and cap rates on phones (half), as in [[Combat VFX]].
- Draw effects only for players who can see them, by distance.
- Server sends one small event per cast; each device draws its own effects.

Full spell kinds and tier growth: [[Spell Kinds]].
Related: [[VFX]], [[Combat VFX]], [[Magic VFX]], [[Craters]], [[Layered VFX]]
