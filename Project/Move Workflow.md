# Move Workflow

**Rule (rami, 2026-12-24):** all animations are made in Blender, then brought into Studio as clips. Code plays them; it does not make them. Chains and other hanging parts are rigged and animated in Blender too. Only effect motion (particles, tweens, camera shake) may run in code.

**Ponytail:** the simplest way that fully delivers what rami asked for, at the quality, look and depth rami asked for.

The steps for making any move, skill or spell, for any weapon, magic or creature. It ties together [[VFX Workflow]] and [[Animation Workflow]], and links to their steps instead of repeating them.
**Read first:** Game Style and [[VFX Style]], and the weapon's or magic's own notes.

## Steps
1. **Read the style.** Game Style and [[VFX Style]], then the weapon's or magic's own notes.
2. **Describe the move.** rami describes it in their own words. Missing details get a sensible suggestion. Ask a question only if the answer changes the move.
  - **Ask early who uses the move:** player, creature or both. A weapon move also needs a player version and a name that isn't tied to the creature.
  - **If rami sends a video,** get a real frame of the effect before designing. rami's own screenshot is the target: compare shape, color, size, spacing and camera angle.
3. **Get one combined prompt.** Claude gives rami ONE prompt from Combined Move Prompt Template. It makes one picture holding both sheets: the key poses without effects on top, and the same moments with effects below, with matching numbers and names, and a strip with the separate particles and the colour palette. If the move has too many poses for one clean picture, split it into parts, each still combined.
4. **rami chooses.** rami generates the picture and sends back the one they like.
5. **Plan from the picture.** Plan how the move plays and its timing, aiming on computer and on phone, range, body movement from [[Animation Workflow]], effect layers and 3D meshes from [[VFX Workflow]], damage and cooldown suggestions, and how it holds up at 100,000+ players. Say which hits connect for sure, and where the enemy can escape (for example a gap before the last hit). For each hit, say how the enemy reacts, how far they are pushed, whether they can still act, and what a blocked or missed hit looks like if it matters ([[Hit Reactions]]). Wait for rami's yes (project rule 2).
6. **Preview.** Show the move's poses, timing and how the hits flow on a preview page. Make rami's changes until rami likes it. The page does not show effects.
7. **Explain the Studio build.** In plain words, then wait for a separate yes before any Studio work. The effects are built and approved in the Studio test place, with a backup saved first ([[VFX Workflow]]). Build one single beam or effect first, then the whole effect, then put it in the move ([[VFX Workflow]] step 12).
8. **Build and check.** Make its animations in Blender first, then bring them into Studio. Build the rest in Studio as real objects (see [[VFX Workflow]] step 12). Test on desktop and phone, check that the enemy's reaction starts on the exact hit frame, run the review (the five reviewers in [[Creature Workflow]] step 8, with the VFX professional judging effects in motion) and the coordinator's check, and update the vault: the move's note, [[VFX]] or [[Weapon Animations]], and project notes if a rule changed.

## Enemy side
Every move that hits also needs the enemy's side: the hit animation and the hit effects. They are planned together with the move. Their poses and timing are previewed on the page; their effects are approved in Studio, not on the page.
- The enemy part is its own sheet, one per attack, matching the move's sheet (Combined Move Prompt Template, enemy sheet). It shows the enemy's key poses for each hit (impact, reaction, recovery or knockdown), matching the direction and strength of the hit, and the hit effects on the enemy (flash, cut line, sparks, and marks in the move's colours with the dark layer).
- The enemy is a light gray R6 body with the same straight-block rules as the player.
- The reaction rules are in [[Hit Reactions]] and [[Animation Workflow]]. Each attack sets its own strength and reaction.

## Notes
- Slam hits get ground debris where it fits, as in [[VFX Workflow]] step 11 (rami, 2026-12-24). Rock pieces come from the impact circle, from one shared pool ([[Showcase Study]]).
- Every move's effects follow the main VFX style, [[VFX Style]] (rami, 2026-12-24), including its background effects.
- One picture per attack. An M1 combo and an M2 each get their own combined prompt, so the sheets stay readable.
- A full move uses the combined prompt. Separate sheets are only for an effect on its own ([[VFX Workflow]]) or an animation on its own ([[Animation Workflow]]).
- The page shows poses, timing and how the hits flow. Effects are made and approved in the Studio test place, with real Roblox particles, beams and meshes, because the page can't show how they will really look.
- Keep each chosen picture and its prompt in the move's notes, with a status line: "not yet generated", "reference chosen, not planned yet", "reference chosen, being planned", or "planned, waiting for yes".

## Related
Game Style · [[VFX Style]] · [[VFX Workflow]] · [[Animation Workflow]] · Combined Move Prompt Template · [[Weapon Workflow]]
