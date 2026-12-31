# Weapon Holding

How characters hold long and two-handed weapons, the default hold for each weapon type, and the R6 method. Part of [[Weapon Animations]].
Tags: [source] = from a page we opened. [mine] = our suggestion, not in any source. Research only, nothing tested in Studio.

## Our rule (rami, 2026-12-23)
- When not in use, the scythe rests diagonally on the back, upside down: blade at the bottom, handle up at the shoulder.
- To draw it, the hands take the handle from the shoulder and the scythe comes round into the two-handed hold.
- This replaces the earlier "blade up behind the back" idea in the ranked holds below.

## Real long weapons
**Scythe**
- [source] Two grips. Left hand at the upper end, right hand about mid-shaft, below it. [Sensenwerk](https://sensenwerk.de/en/scythe-knowledge/the-scythe-snath/)
- [source] The right grip's angle varies, usually pointing right, sometimes toward the blade. [Sensenwerk](https://sensenwerk.de/en/scythe-knowledge/the-scythe-snath/)
- [source] The lower handle is level with the hip bone. The elbow rests on it. [Gardens Illustrated](https://www.gardensillustrated.com/garden-advice/how-to/scythe-cutting-grass)
- [source] The swing comes from the hips, low along the ground, with weight moving to the left foot. [Gardens Illustrated](https://www.gardensillustrated.com/garden-advice/how-to/scythe-cutting-grass)

**Spear or polearm**
- [source] The lead hand is forward and slides along the shaft. The base hand drives the weapon. [Academie d'Duello](https://www.academieduello.com/blog/attacks-of-the-spear)
- [source] In a long strike, the hands are in front of the body, palms down, below the tip. [Academie d'Duello](https://www.academieduello.com/blog/attacks-of-the-spear)

**Staff**
- [source] Hands about a shoulder width apart. Lead hand forward and up, at a level between shoulder and elbow. Rear hand back and down, around hip height. Heavy end lower. [HRoarr](https://hroarr.com/article/simple-staff-method-and-drills/)

## What makes a hold look strong
- [mine] Both hands are on the shaft, the lower one clearly on it.
- [mine] The shaft crosses the body on a diagonal, not straight out to one side.
- [mine] The blade or head is at or above head height in the ready pose.
- [mine] The shape reads clearly from the front and side.
- [source] Heavy weapons must convey mass. Heavier blades get more drag and delay. [Animation Mentor](https://www.animationmentor.com/?p=91466)

**Looks wrong (standing):** edge facing backward in the ready pose, lead hand low and rear hand high, shaft out of the wrong side of the body, blade below the hips, only one hand on the shaft.

Character wikis (Soulcalibur, Elden Ring, League of Legends, RWBY) gave no hold details, so no character style is sourced here.

## Default hold for each weapon
| Weapon | Default hold | Source |
|---|---|---|
| Two-handed scythe | Left hand top grip, right hand mid-shaft, about hip height, blade sweeps low | [source] Sensenwerk, Gardens Illustrated |
| Spear or polearm | Lead hand forward and sliding, rear hand drives, shaft diagonal | [source] Academie d'Duello |
| Greatsword | Dominant hand against the crossguard, support hand lower on the grip or on the pommel | [source] [swordfight.uk](https://swordfight.uk/gripping-the-sword/), [trueswords](https://www.trueswords.com/western-sword-stances-guards-and-techniques.html) |
| One-handed sword | Hand under the guard, blade up and forward, tip about eye height | [mine] height, [source] trueswords for the hand |
| Dual blades | One per hand, guards at waist height, edges out. Reverse grip is an option with limited reach | [mine] layout, [source] [swordis](https://swordis.com/blog/reverse-sword-grip/) |
| Staff | As above, shoulder width apart, lead hand up, rear hand at hip | [source] HRoarr |
| Bow | Web of the hand in the deepest part of the grip, thumb points at target | [source] [Archery 360](https://archery360.com/2019/05/08/form-breakdown-grip) |

## R6 in Roblox
R6 has no elbows, wrists or fingers. The hand is the flat end of the arm block. Items are not Roblox Tools (see project notes), so the method below does not use a Tool.
- [source] A plain weld ignores animation. Use a Motor6D so the weapon follows the keyframes. [DevForum](https://devforum.roblox.com/t/how-to-animate-tools-the-easiest-and-best-way-for-melees/1654589)
- [source] If C0 and C1 stay at (0,0,0), the weapon can pivot from the wrong point. Set C1 to an offset. [DevForum](https://devforum.roblox.com/t/tool-grip-inside-the-arm/2468304)
- [source] Part0 is the Right Arm, so the weapon moves with the arm. Every part is unanchored and welded to the root. [DevForum](https://devforum.roblox.com/t/how-to-animate-tool-parts-guns-knifes-etc/359484)
- [source] Roblox's own tool rules: one part named Handle, nothing anchored, and Tool.Grip set by trial and error. [Roblox docs](https://create.roblox.com/docs/en-us/players/tools.md) (Reference only, since we don't use Tools.)
- [mine] No second Motor6D to the left arm. Two Motor6Ds on one part can break the animation. Sources: [thread 1](https://devforum.roblox.com/t/how-to-have-2-joints-connected-to-a-same-part/2160279), [thread 2](https://devforum.roblox.com/t/weld-constraints-locking-motor6d/4217171). Not confirmed by a fix.
- [mine] Plan: one Motor6D from the Right Arm to the weapon. The left arm is posed in the same clip so its hand sits on the shaft at each keyframe. Test in Studio.
- [mine] Sliding the lead hand along the shaft: animate the left arm's pose so the hand follows the shaft as it moves.
- [mine] Firm grip without wrapping: the shaft runs into the end of the hand block, along the arm's length.
- [mine] Resting on the back (the rule above): keep the same Right Arm Motor6D and animate the arm up over the shoulder in a separate clip. Test in Studio.

## Ranked holds for our scythe
1. **Ready / fight stance** [mine, grip spacing from Sensenwerk]: shaft crosses the front on a diagonal. Lead hand high on the shaft, rear hand around hip height. Blade at or above head height, edge forward.
2. **Resting on the back** [rami's rule, above]: diagonal, upside down, blade at the bottom.
3. **Swing wind-up** [mine, sweep from Gardens Illustrated]: blade low behind the rear hip, edge down and back. A swing pose only.

## Judging the first picture (Skull_Options.png)
From the picture only, no measures:
- The shaft runs diagonally from the arm area up to the blade, and the blade hangs out to the side above shoulder height.
- The hands touch the shaft at the ends of the arm blocks and do not clearly grip it.
- The lower shaft passes beside the arm, not into it.

Changes to test in Studio after rami approves (all [mine]):
1. Lead hand near the top of the shaft, rear hand around hip height, the shaft passing into the arm block ends.
2. Shaft on a diagonal of about 30 to 45 degrees.
3. Blade at or above head height in the ready pose, edge forward.
4. Lean the torso to match the grip.
5. Check front, side and back views.

Related: [[Weapon Animations]], [[Scythes]], [[Weapon Workflow]]
