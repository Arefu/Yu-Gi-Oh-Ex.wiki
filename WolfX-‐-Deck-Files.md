Every `.ydc` deck file inside `decks.zib`, with its card counts and which of the game's decks uses it. Most are the decks on the [Decks](WolfX-‐-Decks) page, but `decks.zib` also has files **no deck points at**. Pick one to see and edit its cards, export it, replace it, or add new ones.

This page is **standard content**: saved into `decks.zib` in the game data (the patch). *Which deck uses which file, its owner and titles are on [Decks](WolfX-‐-Decks), which is the easier page for most things.*

---

You'll Need

- **WolfX**, with the game open

---

![WolfX -> Deck files (.ydc)](.RES/WolfX_DeckFiles.png)

## The Toolbar

| Control | What it does |
|---|---|
| `Save` | Saves `decks.zib` into the game data (`Ctrl+S`). |
| `Find:` | Part of a file name or of the deck's title. |
| `Show:` | `All deck files`, `Not used by a deck`, `Used by a deck`, or `Changed`. |
| `Export .ydc...` | Saves the picked deck file to disk. |
| `Replace from .ydc...` | Replaces the picked deck's cards with a `.ydc` file's. |
| `Add .ydc...` | Adds `.ydc` files to `decks.zib`. A deck uses one when its file name is set on the [Decks](WolfX-‐-Decks) page. |
| `Unpack ZIB...` | Writes every deck file of `decks.zib` (with unsaved changes) into a folder. |
| `Repack ZIB...` | Rebuilds `decks.zib` from a folder of `.ydc` files. **Files that aren't in the folder are taken out**, and WolfX tells you which before going on. |

The list shows `File`, `Main`, `Extra`, `Side` and `Used by`.

## The Cards

`Main deck (up to 60):`, `Extra deck (up to 15):` and `Side deck (up to 15):`, each with `Add...`, `Remove`, `Sort A-Z` and `Clear`.

## Working In A Folder

If you'd rather keep decks as files (in git, say):

1. `Unpack ZIB...` into a folder.
2. Edit the `.ydc` files with whatever you like.
3. `Repack ZIB...` from that folder. *"Repacked from ...: 3 changed or new, 0 removed. Save to write decks.zib."*
4. `Save`.

*WolfX and the other tools can also read a folder of `.ydc` files **as** `decks.zib` when the `.zib` itself isn't there.*
