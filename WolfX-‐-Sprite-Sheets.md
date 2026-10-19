The game cuts most of its UI pictures out of big sprite sheets: one PNG with lots of pictures on it, and a `.dfymoo` file listing each picture's name and rectangle (see [DFYMOO Files](DFYMOO-Files)). This page edits those lists over their picture: draw, move and resize rectangles with the mouse, rename them, trim them, find sprites automatically, and **replace or add pictures**.

That last part is how you give things new art: a new pack picture (`wrap_<pack>`), a new campaign series logo (`logo_<key>`), a replaced button, and so on.

- **Standard:** the game's sheets go back into the game data, the `.dfymoo` and its `.png` when you give it a new picture (in the patch).
- **Additional:** a brand new sheet is saved as `Yu-Gi-Oh-Ex\sprites\*.json`. *No plugin reads those yet.*

---

You'll Need

- **WolfX**, with the game open
- PNG pictures, if you're adding or replacing sprites

---

![WolfX -> Sprite sheets](.RES/WolfX_SpriteSheets.png)

## The Toolbar

| Button | What it does |
|---|---|
| `New from PNG...` | Starts a sprite list for a picture. You give it a resource name (`folder\name`, no extension, e.g. `pdui\mySheet`), pick the PNG, and it offers to find the sprites on it automatically. |
| `Open...` | Opens a `.dfymoo` from anywhere on disk (its `.png` must be next to it). |
| `Open from game...` | Opens one of the game's sheets (or one of yours from `Yu-Gi-Oh-Ex\sprites`). A searchable list. |
| `Save` | `Ctrl+S`. A game sheet goes back into the game data, a new one into `Yu-Gi-Oh-Ex\sprites`. |
| `Save as...` | Saves somewhere else. |
| `Undo` / `Redo` | `Ctrl+Z` / `Ctrl+Y`. |
| `Fit to pixels` | Shrinks the selected sprite to its visible pixels. |
| `Find sprites` | Adds a sprite for every island of pixels no sprite covers yet (named `sprite_1`, `sprite_2`...). |
| `Duplicate` | `Ctrl+D`. |
| `Delete` | `Del`. |
| `Replace sprite image...` | Paints a PNG into the selected sprite's place, stretched to fit. E.g. a new `logo_classic` or `wrap_1_1`. |
| `Add sprite from PNG...` | Grows the sheet and adds a PNG as a new named sprite. E.g. `logo_mynew` (a new campaign series logo) or `wrap_mypack` (a new pack's art). |
| `Grid:` | Grid size. |
| `Snap to edges` | Snaps rectangles to edges. |
| `Names` | Shows the sprite names on the sheet. |
| `Fit view` | Shows the whole sheet. |

## Working On The Sheet

- **Drag on empty space** to draw a new sprite (hold `Ctrl` to draw over another one).
- **Mouse wheel** zooms, **middle drag** or **Space** pans, **Alt** turns snapping off.
- Drag a rectangle to move it, drag its edges to resize it.
- The bottom of the view shows the pixel under the mouse and its colour (`120, 45 rgba 255 255 255 255`).

On the right is the **sprite list** (with a filter), the selected sprite's properties (name, position, size), and a preview of the sprite as the game draws it.

## Giving A New Pack Its Own Picture

1. `Open from game...` and pick `pdui\PackWrappers`.
2. `Add sprite from PNG...` and pick your pack art.
3. Name it `wrap_<yourpackname>`.
4. `Save`. The sheet and its new picture go into the patch.
5. On [New Packs](WolfX-‐-New-Packs), your sprite now shows up in `Picture (pdui\PackWrappers):`.

The same idea works for a new campaign series logo on `pdui\SeriesLogo` (`logo_<key>`), which [Campaign Series](WolfX-‐-Campaign-Series) then offers.

## Things To Know

- Every sprite needs a name, and no two can share one. `Save` tells you if they do.
- If you `Add sprite from PNG...` with a name the sheet already has, it tells you to pick that one and use `Replace sprite image...` instead.
- New sheets (`Yu-Gi-Oh-Ex\sprites`) are saved, but nothing in the game reads them yet. Replacing and adding sprites on **the game's** sheets works now.
