---
title: Mumbo's Shulker Storage
description: Shulker box tabs on the survival inventory. Slot a box into a tab, hover it to preview the contents, click it to swap them with your inventory.
---

Six tabs sit along the top of the survival inventory, each one a slot for a shulker box. Click a filled tab and the box's contents trade places with your main inventory in one go. Hover it to see what is inside without opening anything.

Install it on **both the client and the server**.

## Requirements

- Minecraft **26.4**
- **Fabric** with Fabric API 0.169.4+26.4 or newer
- Client and server

## Download

- [GitHub releases](https://github.com/Andrewwwwwwwwwwwwwww/mjss/releases)

## The tabs

The tabs use vanilla's creative tab shape and spacing: 26 pixels wide, their top edge 28 pixels above the panel, and drawn behind it so the panel's border covers their lower edge. Six of them fit across the 176-pixel inventory, spread evenly so the outer two sit flush with the panel's edges. They move with the panel when the recipe book opens.

An empty tab shows the outline of a shulker box. A filled one shows the box itself, in its own colour.

## Using a tab

| Action | What happens |
| --- | --- |
| Click with a shulker box on the cursor | The box goes into the tab. If the tab already held one, the two trade places. |
| Click with an empty cursor | The box's 27 slots swap with the three main inventory rows. |
| Shift-click | The box comes back out into your inventory, contents and all. With no room, nothing happens. |
| Hover | A preview of the box's contents. |

Any shulker box works, undyed or any of the sixteen colours.

## What a swap moves

A swap trades the box's 27 slots with the three main inventory rows, slot for slot: the box's first slot goes to the top-left of the inventory, and so on. The hotbar, armour and offhand are never touched, and neither is the item on your cursor.

A shulker box cannot go inside another shulker box, so any box sitting in those three rows stays exactly where it is. The box in the tab keeps whatever it held at that same position.

The swap plays the shulker box opening and closing sounds.

## Hotkey

Hold **Left Alt** and press a hotbar key to swap with that tab: Alt + 1 for the first tab, Alt + 2 for the second, up to Alt + 6. It works while the inventory is open, and the item on your cursor stays put.

The hotbar keys on their own keep doing what they always do, moving the hovered item to that hotbar slot. The two never fire together.

The modifier can be changed under **Options → Controls → Inventory → Shulker Tab Swap Modifier**. The number keys follow your hotbar key bindings, including any you have moved to mouse buttons.

## Preview

Hovering a filled tab shows the box's name and its contents in a small inventory panel:

- Identical items share one slot with their combined count. A box full of a single item shows one slot.
- Counts are drawn in half-size digits so three- and four-digit totals stay inside their slot. From 1000 they are shortened and rounded down, so 1728 shows as **1.7k**.
- Items appear in the order they first occur in the box.
- The panel is only as wide as it needs to be, up to nine slots a row.
- An empty box shows **Empty**. An empty tab shows nothing, and so does any tab while an item is on your cursor.

## Death

Boxes in the tabs drop on death with the rest of your inventory. With the `keepInventory` game rule on, they stay with you.
