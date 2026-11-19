# Sound Categories

The Category dropdown on the main screen (and in the preset editor) groups sounds by their ID prefix. Selecting a category narrows the list and enables a second **Object** dropdown to filter further (every category except Others).

---

## Categories

The **Category** column shows the label as it appears in the dropdown (English).

| Category         | Sound ID prefix      | Object dropdown     | Description                                                            |
| ---------------- | -------------------- | ------------------- | ---------------------------------------------------------------------- |
| **Blocks**       | `block.*`            | Block name          | Sounds produced by blocks (placing, breaking, stepping, etc.)          |
| **Entities**     | `entity.*`           | Entity name         | Sounds produced by entities (mobs, players, items in hand)             |
| **Items**        | `item.*`             | Item name           | Sounds produced by using specific items                                |
| **Ambient**      | `ambient.*`          | Ambient group       | Background ambient sounds (cave drips, biome loops, etc.)              |
| **Music**        | `music.*`            | Music group         | Background music tracks                                                |
| **Discs**        | `music_disc.*`       | Disc name           | Music disc tracks                                                      |
| **Interface**    | `ui.*`               | Interface group     | Interface sounds (button clicks, toast notifications, etc.)            |
| **Weather**      | `weather.*`          | Weather type        | Rain and thunder sounds                                                |
| **Enchantments** | `enchant.*`          | Enchant sound       | Enchanting table sounds                                                |
| **Events**       | `event.*`            | Event name          | Special in-game event sounds (raids, etc.)                             |
| **Redstone**     | `block.*` (filtered) | Redstone block name | Cross-cutting category: block sounds for redstone-adjacent blocks only |
| **Others**       | (no matched prefix)  | - (disabled)        | Sounds that don't match any of the above prefixes                      |

---

## Redstone category

The Redstone category is a subset of Blocks, showing only sounds from these blocks:

- Comparator
- Crafter
- Dispenser
- Lever
- Note block
- Piston
- Sculk catalyst
- Sculk sensor
- Sculk shrieker
- Redstone torch
- Tripwire

These are the most common sources of noise in automated farms, so they're grouped here for quick access. The Redstone category also lists three of the block entries described below: Observer, Dropper and Note Block (all).

---

## Block volume entries

In addition to sound events, the list has **block entries** for blocks that don't have dedicated sound events in the normal registry, or that act as a master control over a group of sounds. They are shown as `Name [block]`. They appear when the Category filter is set to **Blocks** or **Redstone**, or when no category is selected. They are hidden while an Object is selected, and the search bar filters them by name like any other entry.

The block entries are:

- Observer
- Dropper
- Stonecutter
- Cauldron
- Loom
- Cartography Table
- Note Block (all): controls every `block.note_block.*` sound at once
- Jukebox (discs): controls every `music_disc.*` sound at once

In the **Redstone** category only Observer, Dropper and Note Block (all) are listed.

Setting a block's volume to 0% silences it completely. For the **jukebox** specifically, it also stops any currently playing disc immediately.

---

## Object dropdown

When a Category is selected (except Others), the Object dropdown lists all distinct objects within that category, taken from the second part of the sound ID (for example `block.piston.extend` gives the object `piston`). For example:

- Category **Entities** → Object shows individual entity names (Creeper, Villager, Zombie, …)
- Category **Blocks** → Object shows individual block names (Grass, Stone, Wood, …)
- Category **Redstone** → Object shows only the redstone blocks listed above

Objects with numeric names are sorted after alphabetical ones.

The Object dropdown is disabled only for **Others**, which has no common prefix to split on.
