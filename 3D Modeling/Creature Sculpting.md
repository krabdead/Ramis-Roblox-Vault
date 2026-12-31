# Creature Sculpting (the whole wolf)

rami, 2026-12-29: "sculpt everything not just the mane". Mane: [[Mane Sculpting]]. **These steps are a study. None is tried on the wolf yet.** Body proportions stay from rami's body picture; the sheet gives surface shapes.
Tags: [S#] source · [sheet] read by eye from rami's sheet · [ours] our vault lessons · untagged: general anatomy or our own method, test it.

## Order for every part
Block the big shape, check the black outline against the sheet, add one form per muscle or bone, carve the borders, flatten planes, then gray check. No detail before the outline is right [S1]. Work in the `sculpt.py` distance field: capsule or ellipsoid for a form, smooth union to join, smooth subtraction to carve, plane cut to flatten. Blend sizes, against the width of the part: about 0.3 between big masses, 0.1 between muscles of one group, 0.03 at a sharp border (starting guesses).

## Hands (first)
Unit P = palm length, wrist to middle knuckle.
- **Palm:** as wide as long, slightly wider at the knuckles than the wrist, a tapered rounded wedge, thicker on the thumb side [S2]. Wrist is a flat box [S2].
- **Knuckles on an arc:** middle highest, little finger lowest; joint rows and tips follow the same arc [S2]. A straight row reads as a rake.
- **Fingers:** middle finger about P on a human [S2]; the sheet's claws and fingers look longer, so try 1.1 P plus claw [sheet]. Three segments about 1 : 0.7 : 0.6, section a rounded square, joints a little wider than the middle of each segment.
- **Thumb:** starts near the wrist from a thick ball of muscle, on its own plane turned about 90 degrees to the fingers, two segments seen [S2].
- **Pads:** the thumb ball, a heel pad, one soft pad under each knuckle (palm view on the sheet) [sheet].
- **Claws:** separate curved cones that grow out of the last segment with a small cuticle ridge, not a cap on the tip [ours].
- **Pose:** relaxed curl, fingers a bit apart, each curled a little differently [sheet].
- **Build:** shape with gaps wide enough that voxels do not web the fingers; swell before AutoRemesher and shrink after; check every finger with a ray [ours].
- **Triangles (guess):** 900 to 1,200 a hand.
- **Check:** black outline shows four fingers and thumb from front and side; knuckle row visible at 15 studs; both pistol grips still fit (`check_draw.py`) [ours].

## Muscles (second)
One tapered form from where the muscle starts to where it ends. Fewer, bigger muscles than real anatomy.
| Muscle | From → to | Shape and border |
|---|---|---|
| Trapezius | back of skull and spine → collarbone end and shoulder blade ridge [S3] | high slope, neck to shoulder; this makes him look heavy |
| Deltoid, 3 heads | front: outer collarbone · middle: shoulder tip · back: shoulder blade ridge → all meet about a third down the upper arm [S3] | one teardrop with two shallow grooves; point goes into the arm |
| Chest | breastbone and collarbone → front of upper arm | two thick slabs, sharp lower edge, a groove for the crystal; a small triangle hollow under the collarbone by the deltoid [S4] |
| Back (lats) | spine and hips → under the armpit | wide wing, gives the V to a small waist |
| Biceps | under the deltoid → below the elbow | short high ball, clear gap to the triceps |
| Triceps | back of shoulder → elbow point | bigger than the biceps, flat tendon at the elbow |
| Forearm | above the elbow outside → wrist | thickest near the elbow, two masses that twist, thin boxy wrist |
| Abs | ribs → pelvis | three rows of two, plus side teeth along the ribs [sheet]; carve shallow, sharper at the middle line |
| Thigh | hip → knee | front mass and hamstring, teardrop above the knee |
| Calf | behind the knee → point of the hock | high, round, thin tendon down to a sharp heel [ours] |

- **Hard and soft:** a border is sharp where one muscle overlaps another and fades out toward its end. A crease of the same depth all the way reads as a scratch.
- **Flat planes:** cut the outer deltoid, chest front and thigh side slightly flat, so the paint gets a clean edge.
- **Joints:** muscles stop short of the joint; keep planned edge loops at shoulder, elbow and knee [ours].

## Head
- Skull a flattened ball, muzzle long and narrow from it [S5]. Set two guide lines first: muzzle direction and eye height [S5].
- Sheet wolf: heavy V brow that shades narrow eyes, ridges wrinkling the top of the muzzle, big dark nose, cheek fur flaring into points, small chin tuft, ears tall and pointed [sheet] (a real wolf's ears are rounder [S5]; follow the sheet).
- One melted form: brow, sockets, cheekbone, snarl folds and lips; teeth as closed cones in a gum ridge; jaw separate. All proven on version 3 [ours].
- Order: skull and muzzle → jaw → brow and sockets → nose and lips → teeth → ears → cheek tufts.
- Check: side profile laid over the sheet; ears clear of fur (`check_ears.py`) [ours].

## Legs, hocks and feet
- He stands on his toes: thigh → knee forward → shin back → hock (the heel, high off the ground) → long foot bone → toes [S5].
- Draw the side view as that zigzag first, with the body picture's short bent legs. Knee stays soft, hock is the sharp point.
- Feet: two parts, the padded toes and the bony top [S5]. Middle toes longer than the outer ones [S5]; four toes as on the sheet, big knuckles on top, one claw each, one large pad under them [sheet].
- Toes are one bone in our rig, so shape them in the final pose [ours].
- Check: ground contact flat, toes separated in the outline, ankle not a straight post [ours].

## From sculpt to a clean flat anime texture
1. Keep two meshes: the dense sculpt and the low one (≤20,000 triangles for the whole wolf).
2. Bake from dense to low (Cycles, selected to active, headless): tangent normal map (OpenGL), object-space normal, position, AO.
3. **Do not paint from a lit render.** In the paint script, take the baked normal, compare it with one fixed light direction, and cut it into 3 hard steps (shadow, base, light). Blender's toon node ("Shader to RGB") only works in EEVEE, so it cannot be baked.
4. AO only as a mask with a hard threshold, for contact shadow. No soft gray.
5. Muscle borders: store the crease curves from the sculpt and draw them as thin tapered dark lines, plus a thin light edge above the big ones [S6].
6. Flat color zones drawn from the sheet: pale chest, belly and muzzle; mid body; near-black hands, feet and back [sheet][ours]. Edges ragged and tapered like fur, never square.
7. Fur strokes: pointed two-tone marks along a flow direction, at zone borders and the outline only.
8. Paint at 2x and shrink; 8 to 16 px padding. Glow in its own map.
9. Keep the painted light gentle enough that Roblox's own light still works; check day and night in Studio (needs rami's yes).

## Gates (in gray, before paint)
Hands → arms and shoulders → torso and back → legs and feet → head. After each: black outline beside the sheet, views at 15 and 40 studs, bend test on joints, triangle count, fresh blind reviewer old beside new.

## At 100,000+ players
Sculpt detail ends up in textures, not extra triangles. Each player's device draws the mesh and maps; the server does no extra work. Share maps between copies. Not load tested.

## Sources
- [S1] [80.lv, stylized sculpting order (Dan Eder)](https://80.lv/articles/guide-sculpting-stylized-hair-in-zbrush)
- [S2] [Mesour, drawing hands](https://www.mesour.com/en/courses/figure-drawing/hands/)
- [S3] [GVAAT, shoulders](https://gvaat.com/blog/how-to-draw-the-shoulders-from-front-back-and-arms-raised/)
- [S4] [Anatomy for Sculptors, upper limb](https://anatomy4sculptors.com/blog/muscles-of-the-upper-limb/)
- [S5] [Monika Zagrobelna, drawing wolves](https://monikazagrobelna.com/2019/07/26/sketchbook-original-how-to-draw-wolves/)
- [S6] [[Texturing]] (painted line with a light edge above it)

Related: [[Creature Workflow]], [[Mane Sculpting]], [[Lightning Werewolf]], [[Texturing]], [[Topology]]
