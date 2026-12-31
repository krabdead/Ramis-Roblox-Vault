# Moveset Framework

One shared way to define and run magic and weapon skills: a skill is its numbers plus only what is special about it.

- Shared: input, cooldowns, busy lock, movement lock, targeting, damage, replication, effect budget.
- Passive skills (sprint, dash) cannot be equipped.
- Each attack carries its own hit settings (suggested names: reaction, knockback, stunTime, bossReaction). See [[Hit Reactions]].
- **Weapon and magic keys are separate**: Weapon moves and magic moves never share a key (rami, 2026-12-23). Crossing Death has no key yet. Light Beam stays on Z.

**State (2026-12-23):** first part written as files, with [[Light Teleport]] moved onto it. Not in the game yet. Still to move: beam, kick, flight, sprint and dash.

Code copy on PC: `moveset` folder. Related: [[Light Magic]], [[Sprint and Dash]], [[UI]].
