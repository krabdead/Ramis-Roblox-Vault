# Craters

The ground impact used by [[Light Beam]] and [[Light Kick]]. It is visual only: the map never changes.

## Parts
- `LightCraterFX` (shared): ring of real slabs, thrown rocks, particle layers (smoke, chips, bloom, motes).
- Beam: `LightBeam.Impact`, rim ring of 46 studs radius.
- Kick: `LightKick.Crater`, wider and with a darker stepped floor (rim about 75 studs).
- A crater is gone after 5.6 s.

## Screen limits
4 solid craters at once, beam and kick together (2 on phones). 3 of them with all particles (1 on phones).

## State
Smoke stays under roofs. The 50 fps target was **not met** (about 36 while idle was 44, too unsteady to trust).

**Not confirmed:** the wall case and close-camera fade after the last fix; phones.

See [[VFX]], [[Roblox Particle System]].
