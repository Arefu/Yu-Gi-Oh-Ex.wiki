Add your own buttons to the game's menus, and rename or hide the game's own main menu buttons. A button can open a screen, press one of the game's buttons, run a plugin's action, open a page you made, play a video, or quit.

This page is **additional content**: `Yu-Gi-Oh-Ex\menus\menus.json`, read by **Yu-Gi-Oh-RIX** when the game starts. (RIX reads every JSON file in that folder, this page edits `menus.json`. [Page Scripts](WolfX-‐-Page-Scripts) writes its own `bob-<name>.json` files there.)

---

You'll Need

- **WolfX**, with the game open
- **Yu-Gi-Oh-RIX**

---

## The Buttons Tab

![WolfX -> Menus -> Buttons](.RES/WolfX_Menus_Buttons.png)

The list on the left is your buttons, with `Add`, `Remove`, and up / `Down` to reorder them.

| Field | What it means |
|---|---|
| `Key (a name for you):` | Just a name so you can tell your buttons apart. |
| `Menu:` | Which menu it goes on: the main menu, or the options menu. |
| `Page (main menu):` | Which page of the main menu it's on (the main menu has 3). |
| `Label:` | The button's text. |
| `Description:` | The help text shown when it's highlighted. |
| `Look (borrowed picture):` | Borrows the picture of one of the game's buttons. |
| `When pressed:` | `goto a screen`, `press a game button`, `call a plugin action`, `quit the game`, `open a page`, or `play a video`. |
| `Which one:` | What it goes to: the screen, the game button, the plugin action (e.g. `funky.toggleTools`), the page (made on [Pages](WolfX-‐-Pages) or [Page Scripts](WolfX-‐-Page-Scripts)), or the video (`Yu-Gi-Oh-Ex\movies\<name>.mp4`, see [Videos](WolfX-‐-Videos)). |

*A button that runs several steps can only be edited in the file. This page keeps those as they are and tells you so.*

## The Game Buttons Tab

![WolfX -> Menus -> Game buttons](.RES/WolfX_Menus_GameButtons.png)

Every one of the game's own main menu buttons (`singlePlayerMenu`, `soloDuel`, `duelistChallenge`, `multiplayerMenu`, `battlePack`, `deckEditor`, `cardShop`, `helpAndOptions`, `tutorials`, `quitGame`...), with:

| Column | What it means |
|---|---|
| `New label (empty = leave)` | A new name for it. Empty keeps the game's. |
| `New description (empty = leave)` | A new help text. |
| `Hide` | Takes it off the menu. |

## Adding A Button That Opens Your Page

1. On **Buttons**, `Add`.
2. `Menu:` the main menu, pick a `Page (main menu):`.
3. `Label:` `My Page`, and a `Description:`.
4. `Look (borrowed picture):` pick one of the game's buttons.
5. `When pressed:` `open a page`, `Which one:` your page.
6. Save (`File -> Save all`) and restart the game.

`Save` won't let a button through with an empty label, or with an action that doesn't say what to run.

*Changes apply when the game starts.*
