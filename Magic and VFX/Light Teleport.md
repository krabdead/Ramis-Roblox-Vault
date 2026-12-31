# Light Teleport (X)

Hold X to aim a marker, let go: your body turns to light, streaks to the spot and reforms.

## Numbers (read from Studio and the PC copy, 2026-12-23)
| Setting | Value |
|---|---|
| Range | 100 studs |
| Turning into light | 0.15 s |
| Streak | 0.15 s at most |
| Damage | none |
| Cooldown | **0.5 s for testing. Real value: 4** |

## Effect
`FX`: aim marker (red when out of range), charge, streak of Beams, arrival burst, highlight. 10 ribbons (6 on phones). Up to 6 full effects at once, within 250 studs.

## State
In Studio, tested solo.

**Not confirmed:** the softer arrival burst has not been seen on screen; phones, two players, lag.

Scripts: `ReplicatedStorage.LightTeleport`. PC copy: `light-teleport` folder.
See [[VFX]], [[Roblox Particle System]], [[Light Magic]], [[Moveset Framework]].
