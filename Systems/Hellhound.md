# Hellhound (in the game)

The hound stands in the Workspace, asleep. Interact with him (E, tap or gamepad button) to open a showcase menu, get on, or pet him.

- **Server decides** his state and who rides him, and checks every request: distance, one rider, no spell in progress. He can't sleep or be petted while ridden, and wakes up before anything else.
- **Riding:** no seat. His body is welded under the rider, so the normal phone controls move both. Walk 7, run 25 with the sprint button.
- Light spells and dash are off while riding or petting.
- **Sounds, clips and howl waves** play on each player's device only. At most 4 hounds are heard at once, plus your own. Volumes are in the `Sounds` script (`LOUDER` changes all).
- **Switch off the test menu:** untick `Showcase` on ReplicatedStorage.Hellhound.
- **Scale:** a hound nobody rides costs the server nothing per frame, and nothing is sent unless his clip changes.

**State (2026-12-23):** the real model, all 22 clips (version 3 for sleeping, waking, petting, getting on and off), pictures and sounds are in. Waiting for rami to try him and save the place. Files: `hellhound-studio` in the project folder.

**Tested with the real model, one player:** every menu button, petting, getting on and off, riding, jumping, 20 and 35 degree slopes, a wall, dying while petting, riding or getting off, and 40 hounds at once.
**Not tested with the real model:** two players (it passed with the stand-in; three later tries failed because the second window lost its connection to Roblox), a real phone, and nobody has listened to the sounds.

**Frame rate (rami's busy computer, simulated phone):** about 32 with 1 hound, 24 with 10, 21 with 40. His scripts take microseconds; the cost is drawing him. The outlines are about a third of his triangles.

**Learned:**
- A particle's picture only downloads when it is first drawn; PreloadAsync does not help. `Howl` draws each one once, nearly invisible, at the start.
- A one-off clip that reaches its end fades out by itself. Hold its last moment, or the body slides.
- After moving a held player, wait 0.1 s before letting go, or the floor throws them.

**Undo:** delete ReplicatedStorage.Hellhound and Workspace.Hellhound. Nothing else in the place was changed.

Related: [[Creature Workflow]], [[Sprint and Dash]], project notes.
