New packs for the Card Shop: packs the game never had, with their own name, price, picture, unlock rule and cards. Custom cards included, which makes this **the way to make your custom cards buyable**. You can also add whole new **shop rows** (tabs) after the game's 6.

This is mostly **additional content**: `Yu-Gi-Oh-Ex\packs.json`, applied by **Yu-Gi-Oh-Core** (always on). There's one twist, see [Where A New Pack Is Saved](#where-a-new-pack-is-saved).

*The game's own packs are edited on [Packs](WolfX-‐-Packs).*

---

You'll Need

- **WolfX**, with the game open (**and the game closed** if your pack goes in one of the game's rows)
- **Yu-Gi-Oh-Core** (always on)
- **Yu-Gi-Oh-MoreCards**, if your pack has custom cards

---

![WolfX -> New packs](.RES/WolfX_NewPacks.png)

## New Shop Rows

The box at the top left is **"New shop rows (tabs after the game's 6)"**.

| Control | What it does |
|---|---|
| `Add row` | A new row, e.g. "Row 7". |
| `Remove row` | Removes the selected row. |
| `Name:` | The row's name, drawn over its banner. |
| `Banner:` | Which game row's banner it borrows, or `(default)`. |

A row holds at most **6 packs**, as many as the game's fullest row.

## The Pack List

| Button | What it does |
|---|---|
| `New pack` | A new pack in a free pack id. |
| `Remove new pack` | Removes the selected pack. |

The list shows `name - title (id N)`.

## A Pack's Fields

| Field | What it means |
|---|---|
| `Common cards (card ids, separated by commas or spaces):` | The commons, as Konami ids. `Add common cards by name...` picks them by name for you. |
| `Rare cards:` | The rares. `Add rare cards by name...`. **A pack needs both**, the game draws from each. |
| `Name (letters, digits, _):` | Its short name. Part of its file and picture names, so letters, digits and `_` only. |
| `Pack id (free slot, keep it):` | The id it gets. The game has 128 slots, keep the one WolfX picked unless you know you need another. |
| `Shop row (tab):` | `Automatic` (the first new row with room), one of the game's rows, or one of your new rows. Each shows how full it is, e.g. `7: TEST (new) [5/6]`. |
| `Cost (DP):` | Its price. |
| `Picture (pdui\PackWrappers):` | Which pack picture it shows: a game pack's, or one you've added to the sheet on [Sprite Sheets](WolfX-‐-Sprite-Sheets) (`Add sprite from PNG...` named `wrap_<yourpack>`). `(none)` uses `wrap_<name>` if the sheet has it. |
| `Unlocked:` | `From the start`, `Never (stays locked)`, or `With pack <name>` (it unlocks with another pack). |
| Title / text grid | `Language`, `Title`, `Text`. *A language left empty uses English*, but it needs an English title. |

## Where A New Pack Is Saved

The line at the top of the pack tells you, and it depends on the row:

- **In one of the game's 6 rows:** *"saved into the game's pack files (Ex patch); Yu-Gi-Oh-Core adds its picture and unlock."* The game can show those itself, so WolfX writes the pack into `packdefdata_<lang>.bin` (every language) and its cards into `packs.zib`, in the patch, and keeps a copy in `packs.json` marked `"native": true`.
- **In a new row (or Automatic):** *"saved in packs.json, which Yu-Gi-Oh-Core adds to the shop."* The game can't show those on its own, so they live only in `packs.json`.

## Selling Your Custom Cards

1. `Add row` and call it something, e.g. "My Cards" (optional, you can use a game row).
2. `New pack`.
3. Give it a `Name:` (`mycards_1`), an English title, a cost and a picture.
4. `Add common cards by name...` and `Add rare cards by name...` with your custom cards.
5. Pick its `Shop row (tab):`.
6. `Save`, start the game, and look in the Card Shop.

## Saving

`Save` checks every new pack first and lists every problem:

- the name must be letters, digits or `_`, and not used by another pack;
- the id can't be a game pack's or another new pack's;
- it needs common **and** rare cards;
- it needs an English title;
- a row can't have more than 6 packs.

*packs.json can also add cards to (or replace the cards of) the game's own packs. That's kept as it is, but the game's packs are now edited directly on [Packs](WolfX-‐-Packs).*
