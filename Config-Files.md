# Config Files

All SoundTweaks config files are stored in `.minecraft/config/`.

---

## File overview

| File                                | Created                                                  | Contents                                                       |
| ----------------------------------- | -------------------------------------------------------- | -------------------------------------------------------------- |
| `soundtweaks.json`                  | On first change to any sound slider (or when game closes) | Per-sound volume overrides                                     |
| `soundtweaks_blocks.json`           | On first change to any block slider (or when game closes) | Per-block volume overrides                                     |
| `soundtweaks_presets.json`          | On first preset change (or when game closes)             | All presets, active/favorite state                             |
| `soundtweaks_dedup.json`            | On first game launch                                     | Sound deduplication limits                                     |
| `soundtweaks_name_overrides.json`   | Never (optional, you create it)                          | Custom display names for sounds in the GUI                     |
| `soundtweaks_sounds.txt`            | On every game launch                                     | Auto-generated list of all registered sound IDs                |

---

## Auto-save behavior

Changes are saved automatically with a ~300ms debounce: the file is written 300ms after the last slider change. No save button needed.

If the game crashes before the debounce fires, the last change may not be saved.

---

## soundtweaks.json

Stores per-sound volume overrides. Only sounds that differ from the default (1.0) are written.

```json
{
  "minecraft:entity.villager.ambient": 0.0,
  "minecraft:block.note_block.harp": 0.5,
  "minecraft:ui.button.click": 0.1
}
```

- Keys are Minecraft sound event IDs in the format `namespace:path`
- Values are floats in the range `[0.0, 1.0]`
  * `0.0` = silent
  * `1.0` = default volume (entries at 1.0 are not written to the file)

---

## soundtweaks_blocks.json

Same structure as `soundtweaks.json` but for blocks. Keys are block IDs.

```json
{
  "minecraft:piston": 0.0,
  "minecraft:observer": 0.3,
  "minecraft:dispenser": 0.5
}
```

Values are in `[0.0, 1.0]`.

Block volume control applies to blocks that produce sounds through the block-level playback path: most farm-relevant blocks (pistons, observers, dispensers, droppers, comparators, etc.) and some decorative ones (bells, note blocks, etc.). See [Sound Categories](https://github.com/scr0ols/SoundTweaks/wiki/Sound-Categories) for the full block list.

---

## soundtweaks_presets.json

Stores all presets and their state. Presets have an integer `id`, and the active and favorite lists store those IDs. The file carries `"keyCodes": "sdl"` to mark that shortcuts are SDL scancodes. See [Import and Export](https://github.com/scr0ols/SoundTweaks/wiki/Import-and-Export) for the full format.

---

## soundtweaks_dedup.json

Settings for sound deduplication. Created with the default values on the first launch.

```json
{
  "maxPerPosition": 3,
  "maxPerSoundId": 10
}
```

Sound deduplication stops the game from starting a new copy of a sound when too many copies of it are already playing. This prevents the sound system from running out of channels when the same sound is triggered rapidly, for example by rain or fire. Master and UI sounds are never affected.

- `maxPerPosition` (default `3`): the most copies of the same sound that can play at the same block position. A new copy is skipped when this many are already playing there
- `maxPerSoundId` (default `10`): the most copies of the same sound that can play at once anywhere. A new copy is skipped when this many are already playing

Values must be 1 or higher; anything lower is ignored and the default is used. There is no in-game setting for this: edit the file while the game is **closed**. Deduplication adds no overhead when no sound hits a limit.

---

## soundtweaks_name_overrides.json

Optional. SoundTweaks doesn't create this file; add it yourself only if you want to rename sounds in the GUI. By default, sound names are generated from the sound ID (for example `minecraft:block.piston.extend` is shown as `Piston (extend)`). This file lets you replace the shown name for specific sounds.

```json
{
  "minecraft:block.note_block.basedrum": "Note Block (Base Drum)"
}
```

- Keys are sound event IDs, values are the display names to show
- It only changes the name shown for the sound in the GUI; it doesn't change any volume
- The file is read once, the first time a name is needed, so restart the game after editing it
- If the file doesn't exist, the automatic names are used

---

## soundtweaks_sounds.txt

A plain-text list of all sound event IDs registered in the current game instance, one per line. Regenerated each time the game starts. Useful as a reference if you want to write config or presets manually outside the UI.

---

## Resetting to defaults

To reset all sound volumes, delete `soundtweaks.json` (or `soundtweaks_blocks.json` for blocks). The mod will create a new empty file on the next save.

To reset presets, delete `soundtweaks_presets.json`.
