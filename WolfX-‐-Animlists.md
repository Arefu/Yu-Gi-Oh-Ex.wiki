An animlist is a list of picture layers the game draws on screen, back to front: the **title screen animations** and the **animated arenas** are animlists (see [AnimList](Animlist-Files)). This page edits them on the game's 1920 x 1080 screen: drag layers into place, reorder them, add your own pictures, and pick which side the title menu sits on.

This page is **standard content**: the animlist and the pictures you add go into the game data (the patch). **The game only plays the animations it knows**, so you can **replace** one of the game's, you can't add a new one.

---

You'll Need

- **WolfX**, with the game open
- Your pictures (PNG or JPG)

---

![WolfX -> Animlists](.RES/WolfX_Animlists.png)

## The Toolbar

| Control | What it does |
|---|---|
| `New...` | Starts an empty animlist in a folder of your pictures (a title screen one or an arena one). |
| `Open...` | Opens an animlist file from anywhere (its pictures must be in the same folder). |
| `Open from game...` | Opens one of the game's title animations or arenas. |
| `New for game...` | **Replaces** one of the game's title animations (or arenas) with your own pictures. You pick which one yours replaces. |
| `Save` | `Ctrl+S`. Puts the animlist and the pictures you added back into the game data. |
| `Save as...` | Saves somewhere else. |
| `Undo` / `Redo` | `Ctrl+Z` / `Ctrl+Y`. |
| `Add picture...` | Adds a layer. The PNG you pick is copied in when you save. |
| `Remove` | Removes the selected layer. |
| `Forward` / `Back` | Moves the selected layer one step to the front / back. |
| `Screen:` | `Title screen` or `Arena`. Set from the file's path when it's opened; pick it by hand for files outside the game. |
| `Play slides` | Animates the layers' **slide** the way the game does: each layer bobs up and down by its slide amount, all together, one cycle about every 6.3 seconds. |
| `Title menu:` | `on the left (side 0)` or `on the right (side 1)`. Only title screens have a menu. |
| `Grid:` / `Snap to grid` / `Snap to guides` / `Show grid` | Grid and snapping. |
| `Show title menu` | Draws where the logo and menu go, so you don't cover them. |

## Working On The Screen

- **Click** picks the top visible pixel's layer (so a full screen background doesn't get in the way).
- **Drag** to move a layer. **Arrows** nudge it (`Shift` = one grid step). **Alt** turns snapping off.
- **Untick** a layer in the layer list to hide it while you work (this doesn't change the file).
- The layer list on the right is **front at the top**, like a paint program.
- `⤢` opens the preview larger.

## Replacing A Title Screen Animation

1. `New for game...` and pick which title animation yours replaces.
2. `Add picture...` for each layer, background first.
3. Drag them into place. Tick `Show title menu` to see where the menu will go, and pick its side with `Title menu:`.
4. Give layers a slide if you want them to bob, and check it with `Play slides`.
5. `Save`. It goes into that animation's folder in the patch, with your pictures. The game's own pictures stay usable too.

## Things To Know

- The game only reads the first so-many layers. If you go over, `Save` asks *"Save anyway?"*.
- A layer row in the file is `<picture name>, x, y, slide`, and the game finds `<name>.png` in the folder ignoring case.
- For a brand new animated **arena**, make it on [Arenas](WolfX-‐-Arenas) with `New animated...` first, then position its layers here.
