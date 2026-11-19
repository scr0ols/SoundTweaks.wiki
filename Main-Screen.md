# Main Screen

## Opening the screen

Both keys are in Minecraft's Controls settings, under the **Sound Tweaks** category:

| Key                    | Default  | What it does                                                       |
| ---------------------- | -------- | ------------------------------------------------------------------ |
| **Open Sound Tweaks**  | **K**    | Opens this main screen                                             |
| **Open Presets Menu**  | unbound  | Opens the [Presets](https://github.com/scr0ols/SoundTweaks/wiki/Presets) screen directly, skipping the main screen |

---

## Adaptive layout / window size and GUI scale

All SoundTweaks screens (main, Presets, and the import and create dialogs) adapt to any window size and GUI scale, down to **320×240** (in GUI pixels, so a higher GUI scale makes the available space smaller). Nothing overlaps or runs off screen:

- **Filters, footers, tabs and lists reflow** to fit the space available (details below).
- **Long names are cut** with `...`, and the full name is shown in a tooltip when you hover over it.
- **Filters, typed text and scroll position are kept** when you resize the window or change the GUI scale.
- **On narrow screens the favorites sidebar becomes a thin 24 px bar** with one square per favorite. Scroll the mouse wheel over it if there are more favorites than fit.

How the main screen changes with its width:

| Width (GUI pixels) | What changes |
| ------------------ | ------------ |
| 560 or more        | The **Presets** button toggles the full favorites sidebar on the right (140 to 220 px wide). |
| Below 560          | The sidebar is replaced by the thin 24 px bar, always visible. Each favorite is one square showing its initial; hover for the full name, click to toggle. The top **Presets** button is hidden, and the **Manage Presets** button at the bottom of the bar becomes a small **≡** icon. |
| 400 or more        | The footer shows the sound count on the left and **Import Config...** and **Done** centered. |
| Below 400          | The sound count is dropped and the two buttons share the full footer width. |
| 340 or more        | The filter bar fits on one line. |
| Below 340          | The filter bar uses two lines: Category, Object and clear button on the first, the search box on the second. |

The header title is only shown when there is room left of the header buttons. The Presets screen switches to a two-step layout on narrow windows; see [Presets](https://github.com/scr0ols/SoundTweaks/wiki/Presets).

---

## Layout overview

```
[ 🔇 ] [ Simple View ] [ Presets ]            SoundTweaks
[ Category ▼ ] [ Object ▼ ] [ × ] [ Search sound...    ]
─────────────────────────────────────────────────────────
 sound list
 ...
─────────────────────────────────────────────────────────
 45 / 847 sounds      [ Import Config... ] [ Done ]
```

When the Presets sidebar is open, the list area narrows and a panel appears on the right. On narrow windows this panel is the thin bar described above.

---

## Sound list

Each row shows a sound event or block with a volume slider.

**Slider range:** 0% (silent) to 100% (game default). Dragging to 0% mutes that sound. Changes take effect immediately and are saved automatically when you close the screen (~300ms debounce).

Sounds set to 0% are shown in red so they're easy to spot.

The list has two types of entries:

- **Sound entries**: individual Minecraft sound events (e.g. `entity.creeper.hurt`)
- **Block entries**: blocks that produce sounds but don't have dedicated sound events in the normal registry (e.g. observers, droppers, the jukebox)

---

## Filters

### Category dropdown

Filters the list to a specific sound category. See [Sound Categories](https://github.com/scr0ols/SoundTweaks/wiki/Sound-Categories) for what each contains.

### Object dropdown

Available after selecting a Category. Filters further to a specific entity, item, or block within that category (e.g. Category "Entity" → Object "Creeper" shows only creeper sounds).

### Search bar

Text search across all visible sound IDs and display names. Applies on top of whatever Category/Object filter is active.

### Clear button (×)

Clears all three filters at once and resets the list to show everything.

---

## Simple View vs Detail View

Toggle between them with the button in the top-left area.

| Mode            | What's shown                                                                                       |
| --------------- | -------------------------------------------------------------------------------------------------- |
| **Simple View** | Sounds grouped by event, with one row per event (e.g. `entity.creeper.hurt`), regardless of how many `.ogg` files it contains |
| **Detail View** | Individual `.ogg` sound files within each event. The game may play any of these for a given event                        |

Simple View is the default. Detail View is useful if you want to silence a specific variant of a sound (e.g. one of several hurt sounds for a mob) rather than the whole event.

The selected view persists between screen opens within a session.

---

## Mute button

The speaker icon in the top-left mutes all currently visible sounds: everything that matches the active Category/Object/search filters.

- Click once → all visible sounds go to 0% temporarily
- Click again → restores them to their previous values

Nothing gets written to `soundtweaks.json` or `soundtweaks_blocks.json`. The mute layer is volatile: it doesn't persist across game restarts and doesn't affect your saved config at all.

Good for quickly silencing a group of sounds without touching your config.

---

## Presets sidebar

The **Presets** button in the top bar toggles a sidebar on the right (on narrow windows, a thin bar is always shown instead). It shows your favorited presets and lets you toggle them on/off with a single click. An active favorite is marked by a stronger colour and a side bar, with no ON/OFF text. See [Presets](https://github.com/scr0ols/SoundTweaks/wiki/Presets) for more detail.

---

## Filter state persistence

The Category, Object, and search filters are kept when the window is resized, and also when you close and reopen the screen within a session (the list scroll position is restored too). The **×** button clears them, and closing the game resets them.

---

## Footer

- **Sound count**: shows how many sounds are visible vs the total (e.g. `45 / 847 sounds`); hidden on narrow windows
- **Import Config...**: import a `soundtweaks.json` or `soundtweaks_blocks.json` from another instance. See [Import and Export](https://github.com/scr0ols/SoundTweaks/wiki/Import-and-Export)
- **Done**: closes the screen and saves
