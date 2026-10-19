`.zib` files are archives inside the game's archive (see [ZIB Files](ZIB-Files)): the card art, the busts, `decks.zib`, `packs.zib` and so on. This page opens any of them, lists what's inside (with the card's name for card art), previews pictures, decks and pack lists, and lets you **extract**, **replace** and **add** files.

This replaces the old Archive Manager (and the extract-then-repack steps in [Changing A Card's Art](Changing-A-Card's-Art)).

This page is **standard content**: files you replace or add are saved into the `.zib` in the game data (the patch).

---

You'll Need

- **WolfX**, with the game open

---

![WolfX -> Archives (.zib)](.RES/WolfX_Archives.png)

## The Layout

| Control | What it does |
|---|---|
| `Save` | Writes the replaced / added files into the archive, in the game data (`Ctrl+S`). |
| `Find:` | Part of a file name, or a card name for card art. |
| `Extract...` | Saves the selected files to a folder. |
| `Extract all...` | Saves every file of this archive to a folder. |
| `Replace...` | Replaces the selected file with one from disk (saved on Save). |
| `Add files...` | Adds files to this archive (saved on Save). Names are at most 55 characters. |

**Left:** every `.zib` in the open game data, with its `Size`.

**Middle:** the picked archive's files, with `File`, `Size` and `What`: the card for card art (`<Konami id>.jpg`), the deck a `.ydc` is, `pack cards` / `battle pack cards` for pack lists. Replaced files show `(replaced, not saved)`.

**Right:** a preview of the picked file:

- **a picture** — the picture and its size (`⤢` opens it larger);
- **a deck** — its Main / Extra / Side lists with card names;
- **a pack list** — its common and rare cards (*"Edit the cards on the Packs page."*);
- **anything else** — a hex view.

## The Card Art Archives

`2020.full.illust_j.jpg.zib` and `2020.full.illust_a.jpg.zib` are about **600 MB each**. They open instantly here (only the index is read), but they're **view and extract only**: rewriting one would put another 600 MB into the patch. **Change card art on the [Card Manager](WolfX-‐-Card-Manager#art)'s Art tab**, which does it properly.

## Extracting Some Busts

1. Pick `busts.zib` on the left.
2. `Find:` what you want, select the files (Ctrl / Shift click).
3. `Extract...` and pick a folder.

## Replacing A File

1. Pick the archive and the file.
2. `Replace...` and pick your file.
3. `Save`. *"Saved 1 file(s) into ..."*.
