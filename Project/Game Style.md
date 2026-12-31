# Game Style

**Read this first.** Every design, model, animation, effect and UI task reads this note before it starts. It collects the look of the whole game. Each area links to its detailed note.

How to read the tags:
- **[rami]** rami said it or approved it in this thread or in the vault.
- **[concluded]** from our research and work, not yet approved by rami.
- **[open]** rami has not chosen. Do not fill these in on your own.

## The overall look
- Stylized anime 3D: smooth, chunky, rounded shapes, anime colour with PBR maps, thin drawn lines and no black outline (2026-12-28, [[Texturing#Standard look]]). **[rami]** The hellhound v4 is the style standard: "thats the style i always want".
- Strong silhouettes, so each character, creature and weapon reads from far away. **[concluded]**
- Clean, saturated effects, no pure black or pure white. **[concluded]**
- Each thing has one main shape. Detail sits where it matters most, such as the face or the weapon head. **[concluded]** See [[Style Modeling]].

## Characters and movement
- Characters are always R6. **[rami]** See project notes.
- Anticipation, hit and recovery in every attack. Player moves have a short wind-up and a longer recovery. **[concluded]** See [[Animation Craft]].
- Each attack decides its own hit strength and reaction. Bosses normally only flinch, but an attack can override that. **[rami]** See [[Hit Reactions]].
- One set of legs is shared by all weapons, so walking, running and jumping keep the same rhythm when the weapon changes. Each weapon type has its own upper body and hold. **[rami]** asked for movement synced with weapons. The exact plan is waiting for approval. See [[Weapon Workflow]].

## Weapons
- The crimson skull scythe is the first weapon. **[rami]** See [[Weapon Workflow]].
- Two-handed, long and big. Both hands stay on it in every pose except the draw. **[rami]**
- At rest it is calm, with no spin, and it rests diagonally on the back, upside down. **[rami]** See [[Scythes]] and [[Weapon Holding]].
- Glow is prominent: the edge and the cracks glow, as separate meshes ready for Neon. **[rami]**
- Chains and other moving parts are made of one bone per link. **[rami]**
- Each weapon type has one rule of its own. Scythe pulls, daggers reward backstabs, spear rewards tip hits. **[concluded]** See [[Weapon Types]].
- Weapon types that are candidates: scythe, greatsword, sword, twin daggers, spear, hammer, fists, bow, staff. Only the scythe is chosen. **[open]** for the rest.

## Creatures
- Only the creature style counts. Stylized anime 3D, as in [[Creature Style]]. **[rami]** Do not copy the reference character from the style picture. Its look only is used.
- New creatures follow [[Creature Workflow]] and its Don'ts.

## Magic and effects
- Rami handles spell design and VFX. **[rami]**
- Every effect has three beats: wind-up (quiet), main moment (brightest, early peak), fading. Under 1.5 s. **[concluded]** See [[Combat VFX]] and [[Magic VFX]].
- Effect colours are free: any colour, chosen by the situation. **[rami]** Every effect has a dark layer under its colour. The scythe's colour is crimson: 7a0f26, ae1530, dc2240, ee4257, glow ff3a54. **[rami]** The reference sheets use orange and gold heat. Other colours per situation are **[open]**.
- The full VFX style is in the **VFX Style** note, written by another thread. Read it before any VFX work. See [[VFX]].

## UI
- The inventory uses an "arcane clockwork" style and sits in the UI, not as Roblox Tools. **[rami]** from the vault notes. See [[UI]] and [[Inventory]].
- Items are not Roblox Tools. Only items marked equipable go on the hotbar. Inventory is 300 slots for now. **[rami]**
- The font, phone layout and the final look of the screens are **[open]**. The current design uses Cinzel, and the test build uses Merriweather.

## Combat and VFX feel like one thing (rami, 2026-12-24)
rami: "i dont want the combat and the vfx feel diffirent what i mean is that the combat should feel like you are acttualy fighting and not just a move showcase."
- Combat and effects are designed together. One fight, not a showcase of moves.

## Colours
- Crimson is the scythe's colour. **[rami]** Other colours depend on the situation, and every effect has a dark layer. **[rami]**
- The vault's own colours (purple, red, blue, green, gold, teal, grey) are only for organising notes, not for the game. **[rami]**
- Gold and orange as an accent colour in the game. **[open]**

## World and map
- The world is in the same style as the models. **[rami]** See map building and [[World Building]].
- Terrain: **decided 2026-12-26 (rami): no Roblox Terrain for now.** The whole ground is stacked Blender pieces (grass tops, ledges, ramps, rock walls); terrain is only the backup. The outside is layered. The map is put together in Studio, not made as one model in Blender.
- Phone performance comes first: streaming on, meshes shared, few lights. **[concluded]**

## Sound
- Hellhound sounds come from Roblox's free store audio, 19 picked so far. **[rami]** asked for them. See [[Hellhound Sounds]].
- The overall sound style for the game is **[open]**.

## Systems and balance
- Only the chosen weapons and spells are built. Each one reads [[Moveset Framework]].
- Upside for every bonus: a heavy weapon is slow, a light one is short-range. **[concluded]** from [[Weapon Types]].
- Boss rules, for example reduced reactions or moves, are **[open]**.

## Not chosen yet (do not fill in)
- The look of the bosses, and whether they share the creature style. **[open]**
- The colours for each situation, beyond the scythe: **[open]**.
- The UI font and the phone layout. **[open]**
- The terrain approach. **[open]**
- The overall sound style. **[open]**
- The style of weapons other than the scythe. **[open]**

## Related
Home · project notes · Game Design · [[VFX]] · [[3D Modeling]] · [[UI]] · map building

## Weight and emotion in attacks (rami, 2026-12-24)
rami's feedback: "the animations look like they dont have emotions and wheight in them", and the attacks "feel hollow" without background effects. Attacks need weight, emotion and background effects.

Our method for weight, emotion and background effects. It is still being tried on the scythe's hit 4; nothing is approved as final yet.
- **Weight:** a slower wind-up, then a very fast cut, and a tiny freeze when the hit lands. His hips, chest and shoulders pull the scythe, and it drags him a little after the swing. A small camera shake, stronger on hit 4.
- **Emotion:** angrier poses, with head down, staring at the target, chest forward and legs wide. His face changes during the hits: gritted teeth, then a shout on hit 4. He breathes heavily for a moment after the last hit.
- **Background effects:** speed lines and a gust of wind with each swing. Dust and small stones from his feet. Dark smoke and crimson embers float around him during the combo. On hit 4 the screen darkens for a split second, with a crimson flash and a shockwave ring.
- **Where it lives:** the poses are made in Blender ([[Animation Workflow]]), and the effects are real objects in Studio ([[VFX Workflow]]). Camera, screen and face changes run only on each player's own device. Nearby players see fewer particles. The server sends no extra messages, so it holds at 100,000+ players.
