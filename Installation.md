# Installation

## Requirements

| Dependency               | Version                      |
| ------------------------ | ---------------------------- |
| Minecraft (Java Edition) | 26.3                          |
| Fabric Loader            | ≥ 0.19.5                      |
| Fabric API               | 0.161.0+26.3 or compatible    |
| NeoForge                 | ≥ 26.3.0.76 (26.3 build only) |
| Java                     | 25 or later                   |

SoundTweaks is a **client-side only** mod for Fabric and NeoForge. You don't need to install it on a server to use it on that server. Fabric API is only needed on Fabric.

---

## Installing

**Fabric**

1. Install [Fabric Loader](https://fabricmc.net/use/installer/) for Minecraft 26.3 if you haven't already
2. Download [Fabric API](https://modrinth.com/mod/fabric-api) for 26.3 and put it in your `mods/` folder
3. Download `fabric-soundtweaks-<version>.jar` and put it in your `mods/` folder
4. Launch the game

**NeoForge**

1. Install [NeoForge](https://neoforged.net/) 26.3.0.76 or newer for Minecraft 26.3 if you haven't already
2. Download `neoforge-soundtweaks-<version>.jar` and put it in your `mods/` folder
3. Launch the game

> [!IMPORTANT]
> Use only the jar that matches your loader: `fabric-soundtweaks-<version>.jar` for Fabric, `neoforge-soundtweaks-<version>.jar` for NeoForge.

The mod is active as soon as the game starts. Press **K** (default keybind) to open the sound control screen. A second keybind, **Open Presets Menu**, opens the Presets screen directly; it is unbound by default. Both can be changed in **Options → Controls → Key Binds**.

---

## Verifying the installation

If the mod loaded correctly:

- Pressing **K** opens the SoundTweaks screen in-game
- Config files appear in `.minecraft/config/` after the first launch:
  * `soundtweaks.json`
  * `soundtweaks_blocks.json`
  * `soundtweaks_presets.json`
  * `soundtweaks_dedup.json` (sound deduplication limits, created on launch)
- Optionally, you can create `soundtweaks_name_overrides.json` yourself to override sound display names. The mod reads it if present but does not create it
- A reference file `soundtweaks_sounds.txt` is also generated listing all registered sound IDs

---

## Compatibility

SoundTweaks only changes sound volume at playback time, via mixin. It doesn't replace the sound engine, so it is expected to work alongside other audio and utility mods. Examples of mods it is expected to coexist with:

- Sodium
- ModMenu (SoundTweaks has no ModMenu config screen; use K instead)
- Litematica
- Flashback
- Mouse Tweaks
- Tweakeroo
- Xaero's Minimap / World Map
- Borderless Fullscreen

If you hit a compatibility issue, open an issue on GitHub with the full crash report or log.

---

## Uninstalling

Remove the `.jar` from your `mods/` folder. The config files in `.minecraft/config/` are left behind, so delete them manually if you want a clean uninstall:

- `soundtweaks.json`
- `soundtweaks_blocks.json`
- `soundtweaks_presets.json`
- `soundtweaks_dedup.json`
- `soundtweaks_sounds.txt`
