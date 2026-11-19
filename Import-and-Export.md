# Import and Export

SoundTweaks stores all configuration as plain JSON files you can share or edit manually. You can also import and export from inside the game.

---

## How the dialogs work

Import and Export use your system's file dialog (an SDL3 open/save dialog filtered to `.json` files). If the system dialog can't be opened (for example on Linux without a desktop portal), SoundTweaks opens an in-game screen instead, where you type the file path.

The in-game screen has three dialogs, one per config type, each with **Import**, **Export** and **Cancel** buttons:

| Dialog                        | Config         | Default export file name           |
| ----------------------------- | -------------- | ---------------------------------- |
| Import / Export Sound Config  | Sound volumes  | `soundtweaks_export.json`          |
| Import / Export Block Config  | Block volumes  | `soundtweaks_blocks_export.json`   |
| Import / Export Presets       | Presets        | `soundtweaks_presets_export.json`  |

In the in-game screen:

- **Import** reads the file at the path you typed. The path can be absolute, or relative to `.minecraft/config/`. The config folder is shown at the bottom of the dialog.
- **Export** tries the system save dialog first. If that is unavailable, it saves to the path you typed (relative to `.minecraft/config/`), or to the default file name in `.minecraft/config/` if the box is empty.
- Press **Enter** to import, **Escape** to close.

---

## Importing sound/block volumes

From the **main screen**, click **Import Config...** in the footer.

The system file dialog opens. Select one of:

- `soundtweaks.json`: imports sound volume overrides
- `soundtweaks_blocks.json`: imports block volume overrides

The file name doesn't matter. SoundTweaks looks at the first entry in the file: if its ID has no dot after the namespace (for example `minecraft:piston`), it is treated as a block config; otherwise (for example `minecraft:entity.villager.ambient`) it is treated as a sound config. An empty file is treated as a sound config.

If the system dialog can't open, the in-game screen opens for the category you currently have selected: the Block config dialog if the **Blocks** category is selected, the Sound config dialog otherwise. In that case the dialog you see decides which config is replaced, not the file contents.

> [!WARNING]
> This replaces your current config entirely. Your existing volume settings for the selected config type will be overwritten.

After import, the list refreshes to reflect the imported values.

---

## Importing presets

From the **Presets screen**, click **Import** in the footer.

The system file dialog opens. Select a `soundtweaks_presets.json` file (or a preset export).

The presets are added to your existing list. Nothing is replaced or merged. Every imported preset is turned on (active) immediately after import. Preset names are not changed on import, so two presets can end up with the same name.

Supported import formats:

- A full `soundtweaks_presets.json` or preset export (reads the `"presets"` array)
- A JSON array of preset objects
- A single preset object (a JSON object with a `"name"` field)

Active and favorite lists in the imported file are ignored. Only the presets themselves are imported.

### Preset ID conflicts

Every preset has an integer `"id"`. If an imported preset has an ID that is already used by one of your presets, it is given a new ID automatically, and a warning shows how many presets had conflicting IDs. A preset in the file with no `"id"` also gets a new ID, but doesn't count as a conflict. Nothing is lost, and no action is needed from you. See [Managing Presets](https://github.com/scr0ols/SoundTweaks/wiki/Managing-Presets) for details and for how to edit IDs by hand.

### Older exports

Exports from before Minecraft 26.3 store shortcuts as GLFW key codes and have no `"keyCodes"` marker. When you import a file without the marker, its shortcuts are converted to SDL scancodes automatically. A shortcut that uses a key with no SDL equivalent is removed, and a warning is written to the log.

---

## Exporting / sharing

From the **Presets screen**, click **Export** in the footer to save all your presets to a JSON file (default name `soundtweaks_presets_export.json`). The file contains all presets, with their sounds, blocks, shortcuts and colors. It doesn't include which presets are active or favorited.

The main screen has no export button. Sound and block configs are exported through the in-game Import / Export screen described above (the Export button there), or by copying the files directly.

You can also share the files directly from `.minecraft/config/`:

| File                       | What it contains                                                                 |
| -------------------------- | -------------------------------------------------------------------------------- |
| `soundtweaks.json`         | Your sound volume overrides                                                      |
| `soundtweaks_blocks.json`  | Your block volume overrides                                                      |
| `soundtweaks_presets.json` | All presets, their sounds/blocks, shortcuts, colors, active state, and favorites |

The recipient can import them using the buttons described above.

---

## Opening the config folder

From the **Presets screen**, click **Open Config Folder** in the footer. This opens `.minecraft/config/` in your system's file manager.

---

## Manual editing

> [!IMPORTANT]
> All config files are formatted JSON and can be edited in any text editor while the game is **closed**.

### soundtweaks.json / soundtweaks_blocks.json

Simple key-value maps. Keys are sound event IDs or block IDs, values are floats between 0 and 1.

```json
{
  "minecraft:entity.villager.ambient": 0.0,
  "minecraft:block.piston.extend": 0.3,
  "minecraft:entity.ender_dragon.growl": 0.5
}
```

A value of `1.0` means default volume. Entries at `1.0` are not written to the file. Only overrides are stored.

### soundtweaks_presets.json

```json
{
  "keyCodes": "sdl",
  "presets": [
    {
      "id": 0,
      "name": "Trading Hall",
      "colorIndex": 2,
      "shortcutKey": 21,
      "shortcutHeldKey": 224,
      "shortcutHeldKey2": 0,
      "sounds": {
        "minecraft:entity.villager.ambient": 0.0,
        "minecraft:entity.villager.trade": 0.0
      },
      "blocks": {
        "minecraft:bell": 0.2
      }
    }
  ],
  "activePresets": [0],
  "favoritePresets": [0]
}
```

In this example, `21` is the SDL scancode for R and `224` is Left Ctrl, so the shortcut is `Ctrl+R`.

Root fields:

- `keyCodes`: format marker. `"sdl"` means the shortcut fields are SDL scancodes. A file without it is treated as old (GLFW) and its shortcuts are converted on load or import
- `presets`: the list of presets
- `activePresets`: list of the IDs of the presets that are on
- `favoritePresets`: list of the IDs of favorited presets, in the order shown in the favorites panel

Key fields per preset:

<details><summary>Field reference</summary>

- `id`: integer ID, unique per preset. Active and favorite lists refer to presets by ID, so renaming a preset doesn't change its state
- `name`: display name
- `colorIndex`: index into the built-in colour palette (0–17), or 18 for custom
- `customColor`: ARGB integer, only present when `colorIndex` is 18
- `shortcutKey`: SDL scancode for the trigger key (0 = no shortcut)
- `shortcutHeldKey` / `shortcutHeldKey2`: SDL scancodes for held keys (0 = unused)
- `sounds`: map of sound event ID → volume float
- `blocks`: map of block ID → volume float

</details>

Exports (from the Export button) use the same format, but contain only `keyCodes` and `presets`; they have no `activePresets` or `favoritePresets`.
