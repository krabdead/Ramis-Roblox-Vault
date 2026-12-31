# Hit Reactions

How characters react to being hit. Goes with [[Weapon Animations]].

## Reactions
Research only. Nothing here is tested or picked by rami. Our rig is R6 (no elbows, wrists or knees), so the torso, head, hips and lean carry the look.
Tags: [source] = from a page we opened. [scythe doc] = from [[Scythes]] research, sources not opened here. [mine] = a suggestion.

| Reaction | When | Interrupts victim? | Length | Freeze on hit |
|---|---|---|---|---|
| Light flinch | Quick hits | No, victim keeps moving slowly | 0.2 to 0.3 s | 2 to 3 frames [scythe doc] |
| Heavy stagger | Strong hits, slams | Yes, stops attacks and casts | 0.5 to 0.7 s | 8 to 10 frames [scythe doc] |
| Pulled | Hooks that drag | Yes | 0.4 to 0.5 s | 4 to 6 frames [scythe doc] |
| Launched | First hit that lifts | Yes | Until landing | 4 to 6 frames [mine] |
| Air hit | Each hit in the air | Yes, restarts the air pose | Short | 2 to 4 frames [mine] |
| Knockdown | Juggle ends, sweep or slam | Yes | Lying 0.8 to 1.2 s | None [mine] |
| Getting up | After knockdown | Cannot act until up | 0.6 to 1.0 s | None [mine] |
| Block hit | Hit on a guard | No, guard holds | 0.15 s | 1 to 2 frames [mine] |
| Guard break | Hit that breaks guard | Yes | 0.8 s | 6 to 8 frames [mine] |
| Death | Health reaches zero | Yes, final | 1.5 s, then fade [mine] | None [mine] |

Block hit, guard break and death have no source yet.

## Blocking (rami, 2026-12-23)
There is no blocking in the game for now. So the block hit and guard break reactions in the table wait until blocking is decided.

## The rule (rami, 2026-12-23)
- Each attack decides its own hit strength and reaction. Light and fast for normal hits, heavy with big knockback for the last slam. Here "heavy" is the attack's choice, not a setting for the whole weapon.
- Bosses normally only flinch, but an attack can override that, so a special attack can do more to a boss.
- Suggested setting names each attack carries (names are a suggestion, not settled): `reaction`, `knockback`, `stunTime`, `bossReaction`.

## Rules from sources
- Hit animations start fast and end slow, so the victim looks dizzy. Entering a hit has zero cross-fade, so the attack's momentum reads. [source](https://gamedeveloper.com/programming/the-role-of-animations-in-hit-effects)
- Extra shakes are added as layers on top of the pose. The reaction matches the attack's direction. [source](https://gamedeveloper.com/programming/the-role-of-animations-in-hit-effects)
- Hitstop: victim at 5% speed for 70 ms, then normal. Extra hits in the pause do not extend it. Tuning idea: 40 ms. [source](https://uhiyama-lab.com/en/notes/ue/game-feel-hit-feedback/)
- Camera shake: 0.15 s pitch shake, fade in 0.02 s, fade out 0.08 s. [source](https://uhiyama-lab.com/en/notes/ue/game-feel-hit-feedback/)
- Knockback: "stronger is not always better," especially in combos. [source](https://uhiyama-lab.com/en/notes/ue/game-feel-hit-feedback/)
- Each hit in a combo does less damage and shortens hitstun by 2 to 9 frames. Air hits shorten it sooner. [source](https://www.dustloop.com/w/BBCSE/Damage)
- A juggle ends in a soft knockdown. A sweep gives a hard knockdown. [source](https://ki.infil.net/basics4.html)
- Anticipation is about one frame. Long wind-ups feel slow. [source](https://www.gdquest.com/library/juicy_attack)
- Head rotation about 2 degrees, to avoid dizzy spins. [source](https://ironsami-studio.gitbook.io/proceduralhitreactions/recipes-and-workflows)

## Roblox
- Change Motor6D C0 with CFrame goals and TweenService. Replication is the hard part. [source](https://devforum.roblox.com/t/procedural-animation-what-it-is-and-how-to-do-it/564782)
- Send only bone, direction and hit point to clients. Each client does the math. [source](https://ironsami-studio.gitbook.io/proceduralhitreactions/recipes-and-workflows)
- Unreal numbers do not convert to studs. Tune knockback by feel in Studio. [mine]

## R6 poses (mine, starting values to test)
- **Light flinch:** front, torso and head back 10 degrees, furthest at 0.1 s, recover 0.2 s. Back, torso forward 10 degrees. Side, torso leans away 12 degrees.
- **Heavy stagger:** front, torso back 25 degrees, arms out, one leg back, 0.3 s recovery tail. Back, torso forward 25 degrees with hips tipped forward. Side, torso away 25 degrees, feet wide.
- **Launched and air hit:** torso back 30 degrees, arms up, legs lifted at the hips.
- **Knockdown:** falls backward over 0.3 s, then holds flat. Legs stay straight, hips rotate.
- **Getting up:** torso rises in 0.6 to 1.0 s, arms push off. The side that was hit comes up last.

## Scythe combo: reaction per hit
| Hit | Move | Reaction on victim |
|---|---|---|
| 1 | Flat sweep | Light flinch |
| 2 | Rising arc | Launched if grounded, air hit if airborne |
| 3 | Hook and pull | Pulled, then heavy stagger |
| 4 | Full spin | One light flinch per pass, sideways knockback on the last pass |
| 5 | Jump slam | Heavy stagger, then knockdown on landing |

Each new hit restarts the reaction from the current pose with zero cross-fade. It does not skip the reaction.

## Stun limits [mine]
- Each hit in a combo shortens stun by about 2 frames.
- After 4 air hits, the victim gets a soft knockdown.
- After about 4 seconds of stun in a row, the victim gets a short knockdown and can get up.
- A hit during a heavy attack does not stagger.

## Special cases [mine]
- **Mounted:** light flinch on the upper body only. Launch or knockdown dismounts.
- **Casting:** light flinch does not cancel. Heavy stagger does.
- **Hit counter:** shown for the attacker, not the victim.

## Scale for 100,000+ players [mine]
- The server decides hits and sends one small event: attacker, victim, reaction, direction index.
- Clients play reactions only for players close enough to see them.
- Hitstop freezes only the two fighters.

## Sources
- [Dead Mage: hit animations](https://gamedeveloper.com/programming/the-role-of-animations-in-hit-effects)
- [Unreal hit feedback](https://uhiyama-lab.com/en/notes/ue/game-feel-hit-feedback/)
- [Dustloop BBCSE damage](https://www.dustloop.com/w/BBCSE/Damage)
- [ki.infil.net basics](https://ki.infil.net/basics4.html)
- [GDQuest attack feel](https://www.gdquest.com/library/juicy_attack)
- [Procedural hit reactions](https://ironsami-studio.gitbook.io/proceduralhitreactions/recipes-and-workflows)
- [Roblox procedural animation](https://devforum.roblox.com/t/procedural-animation-what-it-is-and-how-to-do-it/564782)
- [Roblox combat tips](https://devforum.roblox.com/t/any-tips-for-making-good-combat-animations/1413578)
- [Scythe doc]((private viewer link removed)rtifact/NTMyfe75NRdy2Z4T6udgXb)

Enemy hit sheets for the scythe: [[Scythe M1 and M2 Enemy Hit Prompts]].

Related: [[Weapon Animations]], [[Scythes]], [[3D Modeling]]
