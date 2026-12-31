# Effect Craft Rules

**Status: rules saved, for effects work later. Nothing is built.** Rami is not on effects now. The rules are our own notes, in our words, fit to Roblox and our style.

**Source:** [effekseer-vfx-skill](https://github.com/kanaworksai-hue/effekseer-vfx-skill), folder `skills/effekseer-vfx/references`, files craft, timing, layering, stylized and video-flipbook. **License: MIT** (a permissive license: free to use, copy and change, if the license notice stays with copies of the code). We only read the text and summarize the ideas. We did not install the skill or run its scripts. Its tools (Godot, Unity, the Effekseer editor) are left out.

**Ponytail:** the simplest way that fully delivers what rami asked for, at the quality, look and depth rami asked for.

## Our Roblox rules (from the source, fit to us)
- **Effects are real objects in Studio**: ParticleEmitters, Beams, Trails and meshes, placed and tuned in Studio, not in another program. (Our call, see [[VFX Workflow]].)
- **Flat cel colors with a dark rim**, one main color family plus white and ink ([[VFX Style]]).
- **Core and Extra split** for weak devices: Core always shows, Extra is for strong devices ([[VFX]]).
- **Combat stays quick.** Short contact (about 2 to 5 frames), a short body (about 8 to 20 frames), then a slow tail. A hit should not hold up the fight.
- **Five things make an effect read as an effect**: a time structure (wind-up, contact, body, secondary motion, fade), layered value (hot core, colored body, dark rim), a shape that changes (not only scale and fade), varied speed (burst, then slow), and a small screen feedback on impact.
- **Each element must differ** from the others in at least three of: shape, movement, rhythm, material and secondary bits.
- **Glow that goes out into smoke**: a bright layer, then a dim smoke copy that lives a little longer.
- **Budgets** (source numbers, to test in Studio, not Roblox facts): a normal hit about 60 particles, a skill about 150, a boss skill about 250.

## Table per magic
S = from the source. O = our suggestion, to test in Studio.

| Magic | Shape | Movement | Rhythm | Extra | Source |
|---|---|---|---|---|---|
| Infinity | a tiny still black point with a thin crimson ring; a crimson-black singularity | everything around it bends toward it and freezes | a silent hold, then one wide cut or blast | nearby objects freeze in place | O |
| Ice | prisms and shards | fast, overshoot, then a hold, then shatter | has a hold | shards fall, sinking cold mist | S |
| Golden lightning | a jagged line that does not travel | strikes swap frame by frame | main strike, return stroke, a flicker after | ground cracks, crawling arcs | S (lightning); gold color O |
| Divine light | a seal or a pillar of light | falls or rises straight up | eases in, then holds | rising halos, twinkles | S (holy) |
| Void | broken pieces of space, purple cracks and floating shards with black gaps | tears open sideways | sharp and sudden: opens, snaps shut | floating shards | O |
| Sand | grains and dust | sprays out, then droops | short burst, long fall | dust ring on the ground | O |
| Water | a column that rises, holds, then collapses | rise, hold, collapse | slow, with a hold | crown splash, droplets, a drip | S (water column example) |
| Time | slow rings and a clock-like sweep | a sweep, then a hold | slow, with holds | thin rings that fade | O |
| Dark | ink-like black flames and long shadow streaks that follow the blade | low, flowing and fast, fading like smoke | fast, then fades | shadow streaks trailing the blade | O for this look; the source's vortex (S) is kept for big spells only |

## Planned test (on hold)
- **Uploading the flipbook needs rami's yes.**
- Do the look test on one flipbook first, and check that it looks good and does not lag.

## Related
