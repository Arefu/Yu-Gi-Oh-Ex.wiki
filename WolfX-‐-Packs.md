The game's own booster packs: every pack in the Card Shop, its cost, which shop row it's in, its name, and **the cards inside it**. If you want to change what's in Grandpa Muto's pack, this is the page.

This page is **standard content**: the pack definitions are `main\packdefdata_<lang>.bin` and the card lists are files inside `packs.zib`, both saved into the patch. *To add brand new packs, use [New Packs](WolfX-‐-New-Packs).*

*This is one of the older pages, so it looks a bit different. That's expected.*

---

You'll Need

- **WolfX**, with the game open

---

![WolfX -> Packs](.RES/WolfX_Packs.png)

## The Layout

| Control | What it does |
|---|---|
| `File:` | The pack definition file being edited, e.g. `main\packdefdata_E.bin (YGO_2020.dat)`. |
| `Reload` | Reads it again (throws away unsaved changes). |
| `Save` | Saves the definitions and the card lists into the game data. |
| `packs.zib:` | Where the packs' card lists come from. |

### The Pack Grid

| Column | What it means |
|---|---|
| `Id` | The pack's id. The game has 128 slots and uses 36. |
| `Series` | Which shop row (tab) it's in. |
| `Cost` | The price in DP. |
| `Kind` | **82 = reward pack ('R'), 66 = battle pack ('B')**. |
| `Name` | Its short name, e.g. `1_1`. Its picture is `wrap_<name>`. |
| `Title` / `Text` | What the shop shows. |
| `IsReward` | Whether it's a reward pack. |
| `ContentsFile` | Its card list inside `packs.zib`, e.g. `packdata_1_1.bin`. |

### The Cards

Under the grid, the picked pack's `Common cards:` and `Rare cards:` lists, each with:

| Button | What it does |
|---|---|
| `Add...` | Pick cards to add. |
| `Remove` | Remove the selected cards. |
| `Sort A-Z` | Sort by name. |
| `Clear` | Empty the list. |

The count is shown under each list (*"248 cards"*), and the line at the bottom right tells you where the list is saved (*"packdata_1_1.bin: saved into packs.zib..."*).

## Changing A Pack's Cards

1. Click the pack in the grid, e.g. `Grandpa Muto`.
2. `Add...` cards to the commons or rares, or select some and `Remove`.
3. `Save`.

## Adding Custom Cards To A Game Pack

Custom cards can't go in `packs.zib` (the game checks the files before custom cards exist). Put them in a pack with [New Packs](WolfX-‐-New-Packs) instead.
