# Preset Shortcuts

Each preset can have a keyboard shortcut assigned to it. Pressing the shortcut toggles that preset on/off without opening any UI.

---

## Shortcut format

A shortcut consists of up to **3 keys**:

- 1 **trigger key**: the key whose press fires the shortcut
- Up to 2 **held keys**: keys that must be held down when the trigger is pressed

Examples:

- `Ctrl`: press Ctrl alone
- `Ctrl+Alt`: hold Ctrl, then press Alt
- `Ctrl+Alt+R`: hold Ctrl and Alt, then press R

Any key can be used, including function keys, numpad keys, and modifier keys (Shift, Ctrl, Alt). There's no restriction on which keys can be held vs trigger.

---

## Assigning a shortcut

1. Open the **Presets screen** (Main screen → Presets button → Manage)
2. Click the preset you want to configure
3. Click the **Shortcut** tab in the detail panel
4. Press the keys you want to assign:
   - Press and hold your held key(s) first
   - Then press the trigger key
   - The captured combination appears in green on screen
5. Press **Enter** to confirm
6. Press **Backspace** to clear the current shortcut
7. Press **Escape** to cancel without saving

The assigned shortcut shows next to the preset name in the list, e.g. `[Ctrl+Alt+R]`.

---

## How detection works

The shortcut is checked on every game tick (client-side only):

- Keys are read with `InputConstants.isKeyDown` using SDL scancodes
- If the shortcut has held keys: all held keys must be physically held down, and the trigger key must transition from released to pressed (rising edge)
- If the shortcut has no held keys: only the trigger key's rising edge is checked

The shortcut fires once per press, not repeatedly while held.

Shortcuts only fire while **no screen or overlay is open**. While any screen is open (the SoundTweaks screens, chat, inventory, the pause menu, and so on), shortcuts are ignored.

---

## Notes

- Shortcuts work while you are playing with no screen open. The SoundTweaks screen doesn't need to be open (and can't be)
- If two presets share the same shortcut, both toggle simultaneously
- Enter, Backspace and Escape can't be assigned to a shortcut, because they confirm, clear and cancel in the capture screen
- Shortcuts are saved per-preset in `soundtweaks_presets.json` as SDL scancodes. See [Import and Export](https://github.com/scr0ols/SoundTweaks/wiki/Import-and-Export) for the file format
- Shortcuts saved by older versions (which stored GLFW key codes) are converted automatically, once, on first launch. A shortcut that uses a key with no SDL equivalent is removed, and a warning is written to the log
- Shortcut detection polls the keyboard directly and is separate from Minecraft's keybind list, so watch out for overlap if you assign keys that are also bound to something else
