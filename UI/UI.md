# UI

Main node for screens.

## Screens
- [[Inventory]] window: items, equip and magics pages, "arcane clockwork" style. In Studio.
- Item hotbar and magic hotbar.
- [[Stats]] window: preview only, not in Studio.

## Design
- First Figma design: https://www.figma.com/design/jNhC3SPrsTTlQMKICZ2EWF
- The newer design pictures are in the project files under `inventory-ui-v2`.

## UI workflow
Rule (rami, 2026-12-29: "always use figma"): all UI is designed in Figma first, shown to rami, then brought into Studio.

1. Tell rami the workflow and design, wait for yes.
2. Design in Figma (Figma skills loaded first). Separate layers for frames, glow, gears, icons.
3. Post the picture and Figma link. Wait for rami's OK.
4. Bring into Studio with the `figma-to-roblox-ui` skill: real objects, Scale sizing, art exported as images.
5. Test in Studio (screenshots, phone size), then update this note.

## Open
- Most text is Merriweather; the design uses Cinzel.
- Rami's own item icons will replace the test ones (edit `InventoryIcons` inside `InventoryUI`).

Related: [[VFX]], [[3D Modeling]], [[Moveset Framework]]
