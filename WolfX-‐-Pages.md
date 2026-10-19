The **page designer**: lay out your own menu screens on the game's 1920 x 1080 screen, with the game's own art, by dragging things on. Pages are opened in game from a menu button.

This page is **additional content**: `Yu-Gi-Oh-Ex\pages\<name>.json`, opened by **Yu-Gi-Oh-RIX**.

*There's a second way to make pages: writing them in BOB on [Page Scripts](WolfX-‐-Page-Scripts). BOB pages can do a lot more (game widgets, values, buying cards...), so for anything that does something I'd use that. The designer is great for laying out how a page looks.*

---

You'll Need

- **WolfX**, with the game open (it draws widgets with the game's art)
- **Yu-Gi-Oh-RIX**

---

![WolfX -> Pages](.RES/WolfX_Pages.png)

## The Toolbars

**First row:**

| Control | What it does |
|---|---|
| `Page:` | The pages in `Yu-Gi-Oh-Ex\pages`. |
| `New` | Starts an empty page. |
| `Save` | Saves to `Yu-Gi-Oh-Ex\pages` (`Ctrl+S`). |
| `Save as...` | Saves under a new name (letters, digits, `.`, `_`, `-`). |
| `Delete` | Deletes this page's file (a `.bak` backup is kept). |
| `Widget gallery` | A page showing every widget of one group, e.g. "Booster Packs" or "Card Shop". Not saved unless you save it. Handy for seeing what there is. |
| `Undo` / `Redo` | `Ctrl+Z` / `Ctrl+Y`. |
| `Zoom:` | `Fit` or a percentage. |

**Second row:**

| Control | What it does |
|---|---|
| `Grid:` | Grid size, in game pixels. |
| `Snap to grid` | Moves and resizes land on the grid. |
| `Snap to guides` | Snaps to other elements' edges and centres, and the screen's. Hold `Alt` to place freely. |
| `Show grid` | Draws the grid. |
| `Safe area` | The middle 90% of the screen: keep text inside it. |
| `Arrange` | Align left / centre / right / top / middle / bottom, space evenly across / down, same width / height as first, usual size, bring to front `]`, send to back `[`. One element is arranged against the screen, several against the box around them. |
| `Edit` | Copy `Ctrl+C`, Paste `Ctrl+V`, Duplicate `Ctrl+D`, Delete `Del`, Select all `Ctrl+A`. |

Arrows nudge 1 px, `Shift` + arrows one grid step, `Alt` while dragging = no snapping.

## The Widget Palette (Left)

Every widget the game has, in groups: **Page (built by RIX)**, Menus and text, Settings and input, Dialogs and prompts, Cards and decks, Screens, lists and panels, Duel (YGO_FRONT) and Pictures. **Drag one onto the page** (double-click puts it in the middle).

The colours matter:

- **Green** — shows in game.
- **Orange** — the game has it, but a page can't place it yet.
- **Grey** — designer only.

## The Properties (Right)

The page's (or selected element's) properties. For the page: `Name` (its file name, and what menus use to open it), `Header`, `Background`, and how many elements will show in game. Click a property to see what it does underneath.

## The Status Line

*"My Page 5 elements, 1 not shown in game"*, so you always know what will actually appear.

## Making A Page And Opening It

1. `New`, and set the page's `Header`.
2. Drag on a **Page header** and some **Menu buttons** (they're green).
3. `Save` and give it a name, e.g. `my-page`. WolfX tells you how to open it: *"Open it from a menu button with the action {"page": "my-page"}."*
4. On [Menus](WolfX-‐-Menus), add a button with **When pressed:** `open a page` and **Which one:** `my-page`.
5. Restart the game and press your button.

*If you save a page with orange or grey widgets, WolfX tells you they won't appear in the game yet. They stay in the file, so they'll show once the game can build them.*
