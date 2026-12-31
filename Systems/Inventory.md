# Inventory

Server side brought over from the Farm Up project; saved per player and checked by the server.

- Items are data, not Tools. Only equipable items can be equipped or put on the hotbar.
- 300 slot limit; a stack counts as one.
- Gear slots (decided by rami, 2026-12-24, still standing 2026-12-25): helmet, chest, legs, back, and two accessory slots. Hair and face are looks only, with no stats. Shirt, hoodie and pants are armor (chest and legs), and armor has stats, not coded yet (rami, 2026-12-25). Nothing is built or changed in the inventory yet. See [[Clothing Workflow]].
- Two-handed weapons lock the other hand.
- Rarities: Common, Uncommon, Rare, Epic, Legendary, Mythic, Ethereal, Divine, Secret, Exclusive.
- Shiny copies are a look only for now; drop chances are not chosen.
- Save store: `PlayerData_v1` (`PlayerData_v1_Studio` in Studio).

**State (2026-12-23):** the window in Studio matches the design and was tested solo. Rami needs to save the place to keep it. The phone layout, two servers, a published game and heavy load are not tested.

Related: [[UI]], [[3D Modeling]], [[Progression and Crafting]].
