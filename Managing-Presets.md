# Managing Presets

This page explains preset IDs: what they are, why the "Import: ID conflict" warning can appear, what SoundTweaks does about it on its own, and how to manage IDs by hand if you ever need to.

For everyday preset use, see [Presets](https://github.com/scr0ols/SoundTweaks/wiki/Presets). For importing and exporting files, see [Import and Export](https://github.com/scr0ols/SoundTweaks/wiki/Import-and-Export).

---

## What is a preset ID?

Every preset has an integer `"id"` in `soundtweaks_presets.json`. The ID is how SoundTweaks tells presets apart, not the name.

- The `activePresets` and `favoritePresets` lists store IDs, not names.
- Renaming a preset never changes its ID, so it keeps its active and favorite state.
- Colors, shortcuts, sounds and blocks belong to the preset itself and are not tied to anything else.
- Names are not unique. Two presets can share a name and still be different presets, because their IDs differ.

You never see IDs in the game. They only matter when you share, merge or hand-edit preset files.

---

## How IDs are assigned

When you create a preset with **New Preset**, it gets the highest ID currently in use plus one. With no presets, the first one gets `0`. IDs of deleted presets are not filled in again while a higher ID still exists.

When you delete a preset, it is also removed from the active and favorite lists.

---

## What happens on import

When you import presets (see [Import and Export](https://github.com/scr0ols/SoundTweaks/wiki/Import-and-Export)), each preset in the file is checked against the IDs you already have:

- **ID not used yet:** the preset keeps the ID it has in the file.
- **ID already used** by one of your presets (or by an earlier preset in the same file): the imported preset gets a new ID automatically, the highest ID in use plus one.
- **No ID, or a negative ID:** it also gets a new ID, but it is not counted as a conflict.

If at least one preset had a conflicting ID, an **Import: ID conflict** warning appears with the number of affected presets, and a button that opens this page.

What the reassignment does and does not touch:

- The imported preset keeps all its content: name, color, shortcut, sounds and blocks. Only the ID changes.
- Your existing presets are not changed. Their IDs, and their active and favorite state, stay as they were.
- Every imported preset is turned on after import, as described in [Import and Export](https://github.com/scr0ols/SoundTweaks/wiki/Import-and-Export). The `activePresets` and `favoritePresets` lists inside the imported file are ignored.

So the warning is informational. Nothing is lost and nothing needs fixing unless you want to control the IDs yourself.

---

## Avoiding conflicts when sharing

Conflicts are harmless, but you can avoid them:

- Share an **export** from the Presets screen (`soundtweaks_presets_export.json`) instead of your full config file. It contains the presets only, without active or favorite lists.
- Two people who start from scratch both have a preset with ID `0`, so importing each other's files will always report conflicts. This is normal.
- If you want the IDs to stay exactly as in the file, make sure none of them is already in use in the target config before importing.

---

## Editing IDs by hand

You can change IDs in `.minecraft/config/soundtweaks_presets.json`. Close the game first, because SoundTweaks rewrites this file whenever you change a preset. See [Import and Export](https://github.com/scr0ols/SoundTweaks/wiki/Import-and-Export) for the full file layout.

Rules:

- Every preset needs its own `"id"`: a whole number, and unique in the file. Stick to `0` or higher.
- `activePresets` and `favoritePresets` must contain the **new** IDs. If you change an ID, update it in both lists too.
- IDs listed there that match no preset are removed the next time the game loads the file.

Example: the preset "Trading Hall" had ID `0` and you want it to be `5`.

```json
{
  "keyCodes": "sdl",
  "presets": [
    {
      "id": 5,
      "name": "Trading Hall",
      "colorIndex": 2,
      "shortcutKey": 21,
      "shortcutHeldKey": 224,
      "shortcutHeldKey2": 0,
      "sounds": {
        "minecraft:entity.villager.ambient": 0.0
      },
      "blocks": {}
    }
  ],
  "activePresets": [5],
  "favoritePresets": [5]
}
```

### Mistakes to avoid

> [!CAUTION]
> Duplicate IDs and a missing `"id"` cause real data surprises: presets with the same ID share one active and favorite entry, and a single preset without an `"id"` makes the whole file be read as an old name-keyed file.

- **Two presets with the same ID.** The game does not check for this when it loads the main file, and it does not repair it. Both presets are loaded, but they share one entry in the active and favorite lists: turning one on turns both on, deleting one deletes both, and renaming only affects the first. Give each preset its own ID.
- **A preset without an `"id"`.** If any preset in the file has no `"id"`, the whole file is read as an old name-keyed file (see below): all IDs are reassigned from `0` in file order, and the active and favorite lists are read as names, so the numbers you wrote there will not match anything and those lists end up empty. Always give every preset an ID.
- **An ID that is not a whole number** (for example `"abc"` or `1.5`). The file cannot be read correctly and the game reports an error when loading presets. This case is not handled gracefully, so double check your edit.
- **Invalid JSON** (a missing comma or bracket) also stops the presets from loading. Keep a backup copy of the file before you edit it.

---

## Very old files

<details><summary>Details for files from before 1.2.0</summary>

Files from before the ID system (before 1.2.0) are converted automatically the first time they are loaded, and the file is saved again in the current format:

- **Name-keyed files:** presets have no `"id"`, and the active and favorite lists contain preset names. Presets get IDs `0, 1, 2, ...` in file order, and the active and favorite state is carried over by matching names. The favorites order is kept.
- **UUID files:** the presets list holds UUIDs, and each preset is read from a separate file in the `soundtweaks_presets` folder. Presets get IDs `0, 1, 2, ...` in order, and the active and favorite state is carried over by matching UUIDs. A UUID whose file is missing is skipped.

You do not need to do anything for these. After the conversion, everything on this page applies.

Presets from before 1.2.0 that you import (rather than load) also get new IDs automatically, because they have no `"id"`.

</details>
