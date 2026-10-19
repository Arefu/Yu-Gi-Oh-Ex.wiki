Cards every profile owns: the player has at least this many copies, from the start and in every save. It works for the game's own cards (3900 - 14968) and your custom cards (15300 - 19999).

This page is **additional content**: `Yu-Gi-Oh-Ex\unlocks.json`, applied by **Yu-Gi-Oh-MoreCards**.

---

You'll Need

- **WolfX**, with the game open
- **Yu-Gi-Oh-MoreCards**
- *Ideally* a spare save slot to test with (see [Save Editor](WolfX-‐-Save-Editor))

---

![WolfX -> Unlocks](.RES/WolfX_Unlocks.png)

## The Layout

The grid lists `Card id`, `Card` (its name) and **`Owned at least (0 - 3)`**.

| Control | What it does |
|---|---|
| `Add by name...` | Pick cards by name. |
| `Add by id` | Add a card by its Konami id. |
| `Remove selected` | Remove the selected rows. |
| `Add from game data` | Lists what a **new profile starts with**, worked out from the game's own files and starter decks. |
| `Import JSON...` | Reads an `unlocks.json`, or a `starting_collection.json` export. |
| `Replace the game's default unlocks (a new save starts with only these cards)` | Instead of adding to what a new save gets, **this list becomes** what a new save gets. |

## Giving Everyone Your Custom Cards

1. `Add by name...` and pick your custom cards.
2. Set `Owned at least` to how many copies (up to 3).
3. Save (`File -> Save all`).

## Things To Know

- `Save` refuses a card listed twice, an id outside 3900 - 19999, or copies outside 0 - 3, and lists them all.
- **Test with a spare save slot.** Editing what a profile owns is the kind of thing you want to try somewhere safe first.
- For one custom card you can also use `Owned from the start:` on [New Cards](WolfX-‐-New-Cards).
