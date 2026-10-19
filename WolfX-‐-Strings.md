The game's UI strings, the text on every menu, button and help line (1,213 of them per language), and the **credits**.

This page is **standard content**: `strings\Strings_STEAM_<lang>.BND` and `main\ui\credits\credits.dat`, saved into the patch. Only the files you actually change are saved.

*If you want custom credits added in front of Konami's without touching the game's file, Yu-Gi-Oh-Core can do that from `credits.json` too.*

---

You'll Need

- **WolfX**, with the game open

---

![WolfX -> Strings](.RES/WolfX_Strings.png)

## The Layout

| Control | What it does |
|---|---|
| `Save` | Saves the changed files into the game data (`Ctrl+S`). |
| `File:` | `UI strings - English` (or any other language), or `Credits (credits.dat)`. |
| `Find:` | Part of a string, or its number. |
| `Show:` | `All` or `Changed`. |
| `Add line` | *(credits only)* A new credits line after the selected one. |
| `Remove line` | *(credits only)* Removes the selected credits line. |

The list shows `#` and `Text`. Click a string and edit it in the big box underneath, which is labelled `String 0` (or `Line 0` for the credits). A changed string shows `(changed)` and what it **was** before.

The status line says what file it is, how many strings, how many you've changed, and where it came from: *"strings\Strings_STEAM_E.BND: 1213 strings - YGO_2020.dat"*.

## Things To Know

- **UI strings are found by their number, so the count never changes.** You can edit them, but not add or remove them. The credits are just lines, so those can be added and removed.
- The game's line breaks are `\n`.
- Each language is its own file: pick another one in `File:` to edit that language.

## Renaming A Menu Button

1. Pick the language in `File:`.
2. `Find:` the text you want, e.g. `Card Shop`.
3. Click it and type the new text.
4. `Save`.

*If you only want to rename the **main menu's** buttons (or add your own), [Menus](WolfX-‐-Menus) can do that without touching the strings.*
