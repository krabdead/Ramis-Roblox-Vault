# Weapon Animations

**Rule (rami, 2026-12-24):** all animations are made in Blender, then brought into Studio as clips. Code plays them; it does not make them. Chains and other hanging parts are rigged and animated in Blender too. Only effect motion (particles, tweens, camera shake) may run in code.

Rules that fit any weapon.

## Weapons
- [[Scythes]]

## Holding
- [[Weapon Holding]]

## Being hit
- [[Hit Reactions]]

## Animation prompts
- [[Scythe Special Move 1 Animation Prompt]] (reference chosen, being planned)
- [[Scythe M1 and M2 Combined Prompt]] (reference chosen, being planned)
- [[Scythe M1 and M2 Enemy Hit Prompts]] (not yet generated)
- [[Scythe M1 and M2 Animation Prompt]] (replaced by the combined prompt)

## General rules
Full write-up with tables: (private viewer link removed)rtifact/NTMyfe75NRdy2Z4T6udgXb

### From sources (not yet tested in our game)
- An attack is wind-up, a very short hit, then recovery. Enemy wind-up at least about 0.25 s. [source](https://gdkeys.com/keys-to-combat-design-1-anatomy-of-an-attack/)
- Player moves need little wind-up. Hold key poses, use smears and a one-frame overshoot. [source](https://media.gdcvault.com/gdcchina14/presentations/833784_MarielCartwright_PowerfulAndEffective_EN.pdf)
- Hit freeze: 2-3 frames quick, 4-6 normal, 8-10 heavy. [source](https://mocaponline.com/blogs/mocap-news/animation-polish-game-feel-guide)
- Anime 3D look: held poses and stretched smears. [source](https://amara.org/subtitles/bDmpkclvfB5I/en/1/download/The%20Animation%20of%20Guilty%20Gear%20Xrd%20%20Dragon%20Ball%20FighterZ.en.dfxp)
- Heavy two-handed: hips lead, blade lags, long recovery. [source](https://animationreference.org/blog/sword-animation-reference-guide)
- Idle: a 2-4 s breathing loop, weight on both feet. [source](https://mocaponline.com/blogs/mocap-news/idle-animation-game-dev-guide)
- Roblox animation events time sounds and effects. The server still decides damage. [source](https://create.roblox.com/docs/animation/events)

### Our R6 rules (suggestions, not rami's rules yet)
- The weapon gets its own Motor6D (items are not Tools).
- Turn the torso side-on for two hands.
- Show weight with torso twist and lean.
- Add poses on top of the existing sprint, jump and dash.
- The moveset plan says the main hand is the LEFT hand.

Related: [[Weapon Workflow]], [[3D Modeling]]
