# Flight

One flight for every flyer (rami, 2026-12-28): **mounts**, **creature transformations** and **wings** on the player's own back (angel wings). Flyers and mounts may have no wings, and some creatures do not fly at all.

**State (2026-12-28):** in the test place and working. `Workspace.DioMount` is rideable (E). 19 tests pass; 3 clean Play rounds (ride, take off, climb, turn, dive, land, get off, die in air, wall, mount taken away). Not tested: two players, phone, controller. Sprint and Dash edits not applied (see `flight/STUDIO_ORDER.md` 5b).

## Found in Studio
- A dying rider destroys the weld to the mount; it is cloned back from `Flight.Drive.RiderWeld`.
- `FlightAlign` must have `RigidityEnabled`, or a wall tips the mount nose down.

## Later: Magma Cerberus (paused)
Runs in the sky without wings. A run in the air already works by putting its run animation in the Level and Hover slots. Two changes, not built:
1. Run speed tied to flight speed (`FlightClient` plays air clips at rate 1).
2. Step events from the clip, for the lava burst under each paw.

## Controls (rami agreed)
- Double press jump: take off (one press stays a normal jump).
- Hold Space up, hold Ctrl down, camera steers.
- Phone and controller: the jump button, plus DOWN button or ButtonB.

## How it works
- Server Authority, like [[Sprint and Dash]]: the device sends only inputs; the server decides, the device predicts. This replaces the earlier "rider's device owns the physics" idea: with Server Authority there is no network ownership.
- `FlightCore` is the flight and knows nothing about who flies. Three adapters in `FlightService`: Mount, Transformation, Wings.
- A new creature = a settings file plus its model and clips. `flies = false` makes a ground-only one.
- Scale: each server handles only its own players; per flyer one small step and one ray 60 times a second; no custom remotes while flying.

- Walls: only a box named `Body` on big creatures collides. A blocked flyer backs out after 1.5 s.

## Defaults picked, rami can change
- No stamina. Height limit 800 studs. Spells and dash off while flying; sprint off only in the air (Ctrl is also sprint).
- A form ending in mid-air glides down; no fall damage.

## Not built

