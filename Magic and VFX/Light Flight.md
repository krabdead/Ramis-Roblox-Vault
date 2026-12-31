# Light Flight (V)

Hold V: the body turns to light from the head down, strips of light curve together and become the flight ball, and you fly toward the cursor. Let go: the same plays in reverse, you keep your momentum, and you slide on glowing streaks when you land.

## Numbers
| Setting | Value |
|---|---|
| Charge before take-off | 0.35 s (read from Studio) |
| Flight speed | 100 (read from Studio) |
| Strips come together | 0.55 s, already flying (design spec) |
| Return | 0.5 s (design spec) |

## Effect layers
Charge strips (Beams), motes, seed glow, take-off and combine bursts, ball and particle trail (built from rami's emitters), landing slide streaks (`SlideFX`).

## State
In Studio, tested with one player.

**Not confirmed:** how other players see it, lag, phones. Particle counts in the design spec are estimates, not measurements.

Scripts: `ReplicatedStorage.LightFlight`.
See [[VFX]], [[Roblox Particle System]], [[Light Magic]].
