# Stats

rami (2026-12-29): a stats window in the same panel style with **strength, dexterity, intelligence, vitality**, and a second tab with **combined stats** (crit chance, crit damage, dodge and so on). "only make it an artifact for now": nothing in Studio yet.

**Preview:** (private viewer link removed)rtifact/KBtAGA8yQzXhddZHv5HimJ (source `stats-preview/`). Sample numbers. Not in Figma yet.

**Look (rami, 2026-12-29):** no black hole, "clean but with effects". Picked a mix of two blue variants (A1 and A4): royal blue into indigo, cyan to pink frame; strength red FF5A5F, dexterity blue 4C9BFF, intelligence purple B07CFF, vitality light green 7DFFA0. Background (rami: "so it wont be boring"): slow magic circle with runes, nebula clouds, twinkling and shooting stars, four crystal shards. All are pictures that turn, move or fade.

## Plan (all numbers are suggestions, waiting for rami)

| Combined stat | Formula | Cap | Can the game use it today? |
|---|---|---|---|
| Magic damage | 100% + 0.5% per Intelligence | | Yes, Light Beam and Light Kick |
| Cooldown cut | 0.2% per Intelligence | 30% | Small change to each move |
| Max health | 100 + 2 per Vitality | | Yes |
| Health regen | 1 per second + 0.05 per Vitality | | Replaces Roblox's normal regen |
| Defense | 0.1% per Vitality | 40% | Needs one shared damage step |
| Dodge chance | 0.1% per Dexterity | 25% | Needs one shared damage step |
| Attack damage | 100% + 0.5% per Strength | | No: weapons do no damage yet |
| Crit chance | 5% + 0.2% per Dexterity | 50% | Needs damage step |
| Crit damage | 150% + 0.3% per Strength | 250% | Needs damage step |
| Attack speed | 100% + 0.1% per Dexterity | 125% | No: moves are fixed clips |

Gear adds on top, but items have no stats yet.

## Points
- Levels are **not built** (planned 1 to 100). Suggestion: 3 points per level, at most 100 in one stat.
- Until levels exist, the test place gives 30 points.
- Taking points back after Confirm (a reset) is not planned.

## How it works
- Real objects in Studio: the screen, one remote, the sparks. Code only shows and changes them.
- One new server module, `StatsManager`. One formulas module both sides read.
- Plus and minus stay on the player's device. Confirm sends four whole numbers once. The server checks: whole, not negative, not more than the free points, per-stat limit, not too often. The server sets the result.
- Saving: `DataManager.RegisterSection("Stats", ...)`, inside the player's one save, so no extra save requests. The cleaner must never error (DataManager keeps the raw value if it does).
- **100,000+ players:** each server only handles its own players, nothing is shared between servers. Not load tested.

## Studio steps (after rami's yes)
1. Figma design first ([[UI]] workflow), if rami still wants it.
2. Backup, then build the screen with `figma-to-roblox-ui` or by hand; black hole pictures uploaded.
3. `StatsManager`, remote, saving.
4. Hook magic damage and max health.
5. Test solo, two players, phone size.

Related: [[UI]], [[Progression and Crafting]], [[Inventory]].

**Player reviews (2026-12-29, AI reviewers judging pictures and code):** phone kid / RPG player / looks judge. R1 74/72/68, R2 80/70/68, R3 78/79/76, R4 81/71/72, R5 84/72/74. 100 not reached; stopped when the average stopped rising. Page kept = R5 plus one small tag-position fix.
**Ideas needing rami's OK:** Combined beside Points on PC; hold to add / Shift +5 / Reset button; Confirm button on Combined tab; real character picture, level, XP bar, total Power; simpler Combined tab.
