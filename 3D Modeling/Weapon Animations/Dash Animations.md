# Dash Animations (8 directions)

Research only: nothing built, nothing changed in Studio. Part of [[Weapon Animations]]. Related: [[Sprint and Dash]], [[Scythes]], [[Animation Craft]].

Goal: an eight-way dash (forward, back, left, right and the four diagonals) that fits the scythe style: two-handed scythe, deep forward lean, the whole body moves.

**Videos:** none watched in this pass. Only written sources were read (DevForum threads, below).

## What the sources say
- **DevForum: "How do I make directional dashing animation with MoveDirection?"** https://devforum.roblox.com/t/how-do-i-make-directional-dashing-animation-with-movedirection/3454770
  - Use `Humanoid.MoveDirection`, not WASD key checks, so it works on mobile and console.
  - Directional dashes only make sense in shift lock. Otherwise every dash looks forward.
  - Proposed fix: rotate MoveDirection by the camera's yaw, then compare the absolute X and Z parts to pick front, back, left or right. Default to front when idle.
  - Use LinearVelocity, not BodyVelocity (deprecated). Shift lock is checked with `UserInputService.MouseBehavior == LockCenter`.
  - All of it runs on the client.
- **DevForum: "How to play animations with directional dashing"** https://devforum.roblox.com/t/how-to-play-animations-with-directional-dashing-please-help-im-lost/2624277
  - Four tracks: front, back, left, right.
  - Forward and back win over left and right, so a diagonal plays only front or back. We should not copy that.
  - Movement uses AlignPosition and AlignOrientation on a RootAttachment, not BodyPosition and BodyGyro. The orientation faces the camera. The thread does not confirm the result works.
- **DevForum: "8 way directional movement system for R6"** https://devforum.roblox.com/t/8-way-directional-movement-system-for-r6-1-animation/2656069
  - One walking animation. The thread does not say how the other directions are made.
  - A commenter's four-way system compares the look and right vectors with the move direction using dot products (thresholds 0.4 and 0.6).
  - Pitfalls: needs shift lock (without it the legs turn sideways on D); a static torso looks unreal, so add hip and lean separately; replication must go through a RemoteEvent so every player sees the dash.

## Suggested design (our suggestions, not facts from a source)
- **Clips:** 8 full clip sets is a lot of work. Suggest 4 base clips (front, back, left, right), with the diagonals made by blending the two neighbouring clips using weights from the move direction. Every clip must have the same length and sync timing.
- **Direction:** take the move direction relative to the camera, convert it to an angle (atan2), and split it into 8 sectors of 45 degrees. Add a small overlap band at each border so it does not flicker.
- **Scythe:** both hands stay on the shaft through the dash (rule in [[Scythes]]). The blade trails behind the body with the red afterimage from the movement set. Rotate the scythe too, not only the body.
- **Lean:** forward dash keeps the deep lean from the run. Back dash leans back and arches. Side dashes lean into the side and turn the hips. Diagonals mix the two.
- **Feet:** step in the dash direction, the trailing foot pushes off.
- **Length:** about 0.25 s for the whole dash (sample in the DevForum thread), with 1 to 2 frames of anticipation before it leaves.
- **Studio rule 9:** each clip is an Animation object placed in Explorer. Code only loads and plays them.

## Scale (more than 100,000 players)
The dash is a short client-side animation. The server only checks the dash (cooldown, maximum distance) and sends one small event per dash (direction and time). Per-frame data is never sent. Each client plays the animation itself, so the cost per player stays flat.

## Open questions for rami
- Keep both hands on the scythe during a dash? (Suggestion: yes.)
- Full forward lean on the forward dash, or upright?
- Any cooldown or cost? ([[Sprint and Dash]] says none for now.)

## Sources
- https://devforum.roblox.com/t/how-do-i-make-directional-dashing-animation-with-movedirection/3454770
- https://devforum.roblox.com/t/how-to-play-animations-with-directional-dashing-please-help-im-lost/2624277
- https://devforum.roblox.com/t/8-way-directional-movement-system-for-r6-1-animation/2656069

## Second pass: videos (partial, 2026-12-23)
Watched in the desktop browser pane (tab opened in front; the first tab showed grey frames while hidden). Frames are stills, not full frame-by-frame.
- **Advanced Dashing System | Roblox Tutorial** (ReallyOrbo, 1:47, R6, 2.4K views) https://www.youtube.com/watch?v=o_r8PxZz_XQ
  - Watched: setup steps and the config script (stills at about 0:15, 0:45, 1:25).
  - Config: four animations, Forward, Backward, Right, Left. No diagonal clips. DashStrength 90, DashDuration 0.5, DashCooldown 0.5. The same four-clip idea as the DevForum thread.
  - Not watched: the dash demo itself. Pose details are not known yet.
- **Roblox dash animation, zero foot sliding** (Short, 2.2K views) https://www.youtube.com/shorts/fzAGCxGOFEg
  - Correction: it is a promo by @officialtetherstudio (Tether Animator), captioned "FOOT + CHEST PINS: constraints drive the feet and chest". Not an animation editor preview by someone else.
  - Watched (stills, about 4 frames): 3/4 view of the dash with the body leaning forward, the front leg bent, the back leg stretched, one arm back. Then the Tether Animator timeline view. Pins on the feet and chest are shown as glowing markers.
  - Not watched frame by frame: the full timing. The stills are too few to give phase timing.
- **Not yet watched:** 8-directional running animations (Short) https://www.youtube.com/shorts/Jq-PCHi8K98 ; Front and back dashes | Update 5 (Short) https://www.youtube.com/shorts/SJQKhaXaJV0 ; Dash System (v9), Bludo (47 s) https://www.youtube.com/watch?v=NPfljNdlb6g ; TikTok and Roblox combat games (none opened yet).

Still missing: per-direction pose notes (lean, hips, chest, head, arms, legs, push-off foot), phase timing (wind-up, burst, recovery), and a comparison of dash styles (slide, hop, spin, flip) for a two-handed scythe.


## Shorts from rami (2026-12-23)
- **Roblox dash animation, zero foot sliding** https://www.youtube.com/shorts/fzAGCxGOFEg: see the corrected entry above. The point of the video is that foot and chest pins stop the feet from sliding.
- **ADVANCED DASH SYSTEM ROBLOX** https://www.youtube.com/shorts/Xhb5437IKK8: a Roblox Studio scene with a blocky character and a ground ring. Watched: the character is at the centre, and it leaves the frame during the dash. The clip is only about 145 by 90 pixels in the pane, too small to read the pose or the timing. Not a combat example.
- Coverage is still open: per-direction poses, timing, dash styles and the combat game examples (see the list above).

- **Attempt, frame by frame (2026-12-23 late):** the Short fzAGCxGOFEg opened as a watch page (10 s, the Tether promo). The page itself is a promo cycle: onion skin card, then a hard-surface modelling promo. Stepping with keys and clicking gave no usable pose frames. Clicks hit suggested videos, so the tab was reset to the Short. The frames that could be read are at most 110 by 135 pixels. Pose and timing for the dash are therefore still unknown. Not claimed.


## Third pass: dash styles and directions, written sources (2026-12-23)
Read only, not watched. Sources are linked.
- **8-way roll, Unreal forum** https://forums.unrealengine.com/t/need-help-setting-up-an-8-way-roll-dodge-blend-space/132465 : eight separate montages, one per direction. Each diagonal has its own clip; no blending between clips. The direction comes from the movement X and Y values, which pick a montage by quadrant. A cooldown stops repeat dodges. Launch-style propulsion is used, not root motion. Note: montages suit one-off actions, blend spaces suit constant movement. This supports our "own clips" option for diagonals, which the blended option (see Suggested design) is weighed against.
- **Top-down dodge, Unreal forum** https://forums.unrealengine.com/t/dodge-roll-animation-in-a-top-down-game-similar-to-games-like-poe/2497523/2 : a dodge is a montage played from the character, not a blend-space state, because it can be spammed. Four directional branches, diagonals not addressed. Direction is found by rotating the movement input by the aim direction.
- **Separation and compensation, Cascadeur** https://cascadeur.com/blog/general/separation-and-compensation-principle-in-strikes-animation : each action has three phases: accumulate (build energy with a step and a body twist), transfer (the torso and legs nearly stop, energy goes into the weapon), attenuate (follow-through step or spin). A fast strike can pair with an opposite-leg step as compensation. The page says nothing about heavy two-handed weapons. My inference, not from the page: a heavy scythe probably needs a longer accumulate phase and a bigger step and twist before the strike.

### Dash styles for a two-handed scythe (suggestion, not tested)
- **Slide (low):** the body stays low, the blade drags the ground. Suits the scythe only if the blade does not hit the floor. Probably too low for a long handle.
- **Hop or leap:** a short jump with the scythe overhead. Quick to read. Fits the scythe's big overhead arc, but the air time looks floaty for a heavy weapon.
- **Spin or flip:** the body turns with the blade (the M1 hit 3 spin is the same idea). Strong for the scythe because the blade trails naturally, but it is the most expensive to animate for 8 directions.
- **Lean dash (suggested first choice):** a forward lean with both hands on the shaft and the blade trailing. This matches the run lean in [[Scythes]] and needs the fewest new poses. Diagonals then come from the 4 base clips.

### Per-direction poses and timing
Not watched frame by frame. The notes above (lean, hips, push-off) are our suggestions, not measured values. Real pose and timing numbers are pending the video steps from the other thread, applied to rami's two Shorts.


## Frame-by-frame: "Planted Dash" (@officialtetherstudio, Tether Animator, 2026-12-23)
Read from frame grabs at 0.1 s steps (the video's own pixels, drawn onto a grid in the browser pane). Source: https://www.youtube.com/watch?v=fzAGCxGOFEg (10 s; the start is the Tether promo title card, the clip itself is about 0.0 to 2.0 s).
- **0.0 s:** standing, upright, arms at the sides.
- **0.1 to 0.2 s (accumulate, fast):** the body drops and turns, the back leg kicks out to the side, the back foot is planted and pinned.
- **0.3 to 0.6 s (burst):** the torso drops low and forward; the pinned foot stays fixed on the ground while the body moves over it, so no slide.
- **0.7 to 1.2 s (hold):** the lean is at its deepest. The torso is low and forward, one arm is out in front, the pinned leg is stretched out to the side on the ground.
- **1.3 to 1.7 s (recovery):** the body starts to rise. A ground ring (the impact) shows at about 1.4 to 1.7 s, under the planted foot.
- **1.8 to 2.0 s:** back to standing.
- **Total:** about 2.0 s, of which about 1.2 s is the lean. The planted foot doesn't move: that is the "zero foot sliding" idea.
- **Why it matters for us:** a fixed planted foot with a body lean is a dash style that needs no sliding foot, so it fits a long, heavy scythe. It is the planted style in the list above.
- **Not measured:** the dash distance and how far the body moves in the scene. The grab shows the pose only.


## Frame-by-frame: "ADVANCED DASH SYSTEM ROBLOX" Short (2026-12-23)
Source: https://www.youtube.com/watch?v=Xhb5437IKK8 (11 s, square). Grabs at 0.1 s steps, cropped to the character. The camera follows the character, so the whole body moves in and out of frame.
- **0.0 to 0.1 s:** standing, arms out to the sides, a little forward.
- **0.2 to 0.3 s (burst):** a dust puff (dark smoke) at the feet. The body is upright and moves away fast. The arms stay out to the sides.
- **0.4 to 1.3 s (travel):** the body is upright, arms out, moving forward from the camera. There is a ground ring (a white floor mark) in the scene. The torso shows little lean.
- **1.4 to 2.0 s (settle):** the body is back in an upright idle, arms at the sides.
- **Read:** this is a dash with a dust puff and fast travel, not a posed lean. It has little pose change, so it is not a model for a heavy two-handed scythe.
- **Not readable:** the exact lean angle and the arm pose, because the camera's distance changes. Not claimed as numbers.
- **Not the dash style we want** for the scythe: the upright dash doesn't carry the scythe's lean. Use it as a reference only for the dust and speed.

## What is still open (2026-12-23)
- **Per-direction poses:** only the forward planted dash and this upright dash are measured. Backward, left, right and the four diagonals are not measured yet. They need their own grabs.
- **Combat or action game examples:** not studied yet. The written sources (Cascadeur, Unreal forum) are in the third pass above.
- **TikTok:** not opened. Search needs rami's login in the desktop app; single links can work.


## Other directions and combat examples (2026-12-23, frame grabs)
- **Front and back dashes | Update 5** (Short, devlog) https://www.youtube.com/watch?v=SJQKhaXaJV0 : a small avatar with a held orb. Frames 0 to 5 s at 0.25 s steps. Forward and back are both upright dashes, arms out in front with the orb, feet together, little lean. Not a model for a lean: read as a speed reference only. Backward is not separately readable.
- **8-directional running animations** (Short, Blender/Roblox run) https://www.youtube.com/watch?v=Jq-PCHi8K98 : a run cycle, not a dash, 0 to 6 s. The figure leans forward into the run, arms swing, and the body turns as it changes direction. Run reference only; it is not a dash.
- **You're Side Dashing WRONG | The Strongest Battlegrounds Tips** (combat game, 18.8 s) https://www.youtube.com/watch?v=TD02hG3LcO4 : the frames show two ways to side dash. Wrong: the body turns sideways and the arms trail behind (0 to 1.5 s), then STOP. Right ("instead of this", 1.75 to 2.25 s): the chest keeps facing the enemy and the feet step sideways. **Lesson for us:** a side dash keeps the chest facing the target, and the body does not twist sideways. This matters for the scythe, because the two-handed scythe would tangle with a sideways twist.
- **Not opened yet:** Dash + Punching Animation (Short) https://www.youtube.com/shorts/xmC98lBjgSc ; Old dash vs new dash in Roblox (Short) https://www.youtube.com/shorts/nM8SMfAgUAo ; the combat examples from the search (Aw7ZjZriJZc is a paid animation pack, not a demo).
- **TikTok:** not opened. Search needs rami's login in the desktop app, and I have no single TikTok link.

### Which dash style suits the scythe (recommendation, from what was measured)
1. **Planted lean dash (first choice):** the Planted Dash Short shows a fixed planted foot and a deep lean with no slide. This suits a long, heavy two-handed scythe best.
2. **Chest-forward side step (for left and right):** from the Strongest Battlegrounds tip. Keep the chest facing the target and step the feet sideways. Do not turn the body sideways.
3. **Upright speed dash (back-up option):** only for a fast, light dash, e.g. the devlog forward and back. It loses the scythe's lean.
4. **Hop, spin, flip:** not measured; from the written sources only. Spin or flip is the most expensive to animate for 8 directions.

### Still not measured
- Backward, the four diagonals: no clean video grab of these yet. Diagonals as own clips or blended remain our suggestion, supported by the 8-way roll (own clips, Unreal forum).


## Final pass: all eight directions (2026-12-23)
Status key: **seen** = watched in frames (stills at 0.15 to 0.25 s steps); **read** = written source only; **suggestion** = our idea, no source.

| Direction | Pose | Planted foot | Timing | Own clip or blended | Status and source |
|---|---|---|---|---|---|
| Forward | Planted lean: torso low and forward, arm out, back leg stretched on the ground | Back foot pinned, no slide | About 2.0 s total: drop 0.0 to 0.2 s, lean 0.2 to 1.2 s, impact ring 1.4 to 1.7 s, rise 1.8 to 2.0 s | Suggestion: own clip (the planted clip is one clip) | **Seen.** [Planted Dash](https://www.youtube.com/watch?v=fzAGCxGOFEg). Also seen: upright forward lunge in [Dash + Punching Animation](https://www.youtube.com/watch?v=xmC98lBjgSc), lunge about 0.75 to 0.9 s, arms forward. |
| Back | Partly seen: stylised purple figure, side view, tail-like shape, body tilted back | Not readable | Burst about 4.5 to 5.0 s (about 0.5 s) in a 7.8 s clip | Suggestion: own clip | **Seen, limited.** [Roblox Back-dash Animation (Moon animator)](https://www.youtube.com/watch?v=FQncXY_9rTQ). The Heroes Battlegrounds [backward dash Short](https://www.youtube.com/watch?v=OfT7ZB7QAXs) is a tumble/knockback, not a controlled dash: not used. |
| Left | Chest faces the target, feet step sideways, arms stay in front | Step foot, not measured | Not measured | Suggestion: own clip, mirrored from the right | **Seen (frames), timing not measured.** [You're Side Dashing WRONG](https://www.youtube.com/watch?v=TD02hG3LcO4), right side from 1.75 to 2.25 s; the wrong version (body turned sideways) is 0 to 1.5 s. |
| Right | Same as left, mirrored | Step foot, not measured | Not measured | Suggestion: own clip, mirrored from the left | **Seen (frames), timing not measured.** Same video as left. |
| Forward-left | Not seen | Not seen | Not measured | Suggestion: blended from forward and left, or own clip | **Suggestion** (diagonal: [8-way roll, Unreal forum](https://forums.unrealengine.com/t/need-help-setting-up-an-8-way-roll-dodge-blend-space/132465) uses one clip per diagonal, read only) |
| Forward-right | Not seen | Not seen | Not measured | Suggestion, as forward-left | **Suggestion** (read only, same as above) |
| Back-left | Not seen | Not seen | Not measured | Suggestion, as forward-left | **Suggestion** (read only) |
| Back-right | Not seen | Not seen | Not measured | Suggestion, as forward-left | **Suggestion** (read only) |

**Not found after a fair search:** diagonal dash examples. The YouTube results page stopped loading during the last attempt, and the earlier diagonal search returned only the 8-directional run Short, which is a run, not a dash. The run Short is a run reference only: [8-directional running animations](https://www.youtube.com/watch?v=Jq-PCHi8K98).

### Other examples opened
- [Front and back dashes | Update 5](https://www.youtube.com/watch?v=SJQKhaXaJV0): forward and back are upright, arms out with an orb, little lean. Seen. Read as a speed reference only.
- [ADVANCED DASH SYSTEM ROBLOX](https://www.youtube.com/watch?v=Xhb5437IKK8): dust puff, fast upright travel. Seen.
- [Old dash vs new dash in Roblox](https://www.youtube.com/watch?v=nM8SMfAgUAo): effects-heavy comparison (pink trail, fast lunge, upright body). Seen; the pose is not a lesson, the VFX is.
- **TikTok:** the tag page [#robloxdash](https://www.tiktok.com/tag/robloxdash) opened without a login. It lists titles only (no frames), so nothing was watched there.

### Which style suits the scythe (recommendation)
1. **Planted lean (forward first):** a fixed back foot and a deep lean suit a long, heavy two-handed scythe. This is the best measured example.
2. **Chest-facing side step (left and right):** keep the chest on the target, step the feet sideways, never turn the body sideways. This matches the scythe's cuts.
3. **Upright speed dash (back-up):** only for a light, fast dash. It gives up the lean.
4. **Hop, spin, flip:** not measured; from written sources only.
5. **Diagonals:** no example found. Use the 8-way roll's one-clip-per-diagonal approach as the starting suggestion, and test blending later.
