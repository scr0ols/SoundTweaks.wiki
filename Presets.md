# Presets

A preset is a named collection of volume overrides. When a preset is active, its values take priority over your base config for the sounds it defines.

Multiple presets can be active at the same time. If two active presets define a volume for the same sound, the one with the bigger deviation from 100% wins. Silence always beats a small reduction.

---

## Opening the Presets screen

From the main screen, click **Presets** (top bar) to open the sidebar, then click **Manage Presets** at the bottom. On narrow windows the sidebar is a thin bar (see [Main Screen](https://github.com/scr0ols/SoundTweaks/wiki/Main-Screen)) and the button at its bottom is a small **≡** icon instead.

You can also skip the main screen: bind **Open Presets Menu** in Minecraft's Controls settings (unbound by default) to open the Presets screen directly.

---

## The Presets screen

The left side lists all your presets. Each row shows:

- A **power icon**: click to toggle the preset active/inactive (green when active, grey when inactive). It is a drawn symbol, not text, so it looks the same in every language and never overflows its box
- The **preset name** (long names are cut with `...`; hover the row to see the full name)
- The assigned **keyboard shortcut** (if any), shown as e.g. `[Ctrl+Alt+R]`
- A **favorite button**: marks/unmarks the preset for the sidebar on the main screen

Click a preset row to open its detail panel on the right.

---

## Adaptive layout

The Presets screen adapts to the window size and GUI scale, down to 320×240.

- **Wide windows:** the list is on the left and the detail panel on the right, side by side.
- **Narrow windows** (below 500 GUI pixels wide, for example a small window or a high GUI scale): the list and the detail panel are shown in two steps. The list takes the whole width; clicking a preset opens its detail on the whole width, with a **Back** button at the top left to return to the list. **Esc** also goes back to the list from the detail.
- The detail tabs wrap onto extra lines when they don't fit, footer buttons reflow, and long names are cut with a tooltip.
- The selected preset, the active tab and anything you typed are kept when the window is resized.

The same applies to the import and create dialogs. See [Main Screen](https://github.com/scr0ols/SoundTweaks/wiki/Main-Screen) for the general behavior.

---

## Creating a preset

Click **New Preset** at the bottom of the Presets screen. Enter a name and confirm.

The new preset starts with a copy of all entries in your base config that differ from 100%. If your base config has no modified sounds, the preset starts empty.

---

## Detail panel tabs

### Color

Pick one of the 18 preset colours, or select **Custom** to enter a hex value (RRGGBB format). The colour is used as an accent in the preset list and sidebar.

### Rename

Enter a new name and click **Save name**.

### Shortcut

Assign a keyboard shortcut to toggle this preset without opening the UI. See [Preset Shortcuts](https://github.com/scr0ols/SoundTweaks/wiki/Preset-Shortcuts) for details.

### Edit Sounds

Opens a full sound list scoped to this preset. Each slider modifies the preset's volume override for that sound, independently from the base config.

- Setting a slider to 100% **removes** the override for that sound, so the base config value applies instead
- Setting a slider to 0% adds a silent override
- The list has its own Category/Object filters, search bar, Simple/Detail view toggle, and mute button, same as the main screen, but with different behavior. Here the mute **writes to the preset's config**. Click once → sets all visible sounds to 0% in the preset JSON. Click again → sets them to 100%, which removes the override (100% means "use base config value").

**Import from config** (footer button): copies all sounds and blocks with volume ≠ 100% from your base config into this preset. Useful for snapshotting your current setup as a preset.

### Delete

Deletes the preset. A confirmation dialog is shown. This can't be undone.

---

## Volume resolution

When a preset is active, its overrides are applied on top of the base config. Full priority order:

1. **Volatile mute layer**: the mute button on the main screen. Takes absolute priority, not saved to disk.
2. **Active presets**: if multiple active presets define the same sound, the one with the biggest deviation from 100% wins.
3. **Base config**: `soundtweaks.json` / `soundtweaks_blocks.json`
4. **Default**: 100%, no change

---

## Favorites sidebar

Presets marked as favorites appear in the collapsible sidebar on the main screen. Each entry shows the preset name, and clicking it toggles the preset on/off. There is no ON/OFF text: an active favorite is marked by a stronger colour and a side bar, while an inactive one is dimmer. The sidebar is opened and closed with the **Presets** button in the top bar.

On narrow windows the sidebar becomes a thin 24 px bar with one square per favorite (showing its initial, with the full name as a tooltip; an active favorite has a bright outline). Click a square to toggle the preset, and scroll the mouse wheel over the bar if there are more favorites than fit.

---

## Preset state persistence

Active/inactive state is saved to `soundtweaks_presets.json` and persists across game restarts. Favorites are saved in the order you added them. Presets are tracked by a stable integer ID (since 1.2.0), not by name, so renaming a preset never resets its active or favorite state. If you delete a preset, it is removed from the favorites and active lists. See [Managing Presets](https://github.com/scr0ols/SoundTweaks/wiki/Managing-Presets) for more on preset IDs.
