This is an advanced page. It edits `bin\CARD_IntID.bin`, the table that maps every **Konami id** (the id everyone uses, `4007` for Blue-Eyes) to the **internal id** (the card's row in the game's other card files, `101` for Blue-Eyes).

Most people only need it for one thing: `Copy next free id`, when you want an id for a new card. Or to un-delete a card you deleted on the [Card Manager](WolfX-‐-Card-Manager).

**Custom cards never go in this table.** Yu-Gi-Oh-MoreCards gives them their own slots. This page only *lists* them, from `cards.json`.

---

You'll Need

- **WolfX**, with the game open

---

![WolfX -> Card ids](.RES/WolfX_CardIds.png)

## The Layout

| Control | What it does |
|---|---|
| `Save` | Saves the table into the game data (`Ctrl+S`). |
| `Copy next free id` | Copies the first Konami id in the custom range (**15300 - 19999**) that no card in `cards.json` uses yet. Handy for a new card. |
| `Show:` | `All ids`, `Cards`, `Reserved ids (no card)`, `Problems`, or `Your cards (cards.json)`. |
| `Find:` | A Konami id, an internal id or part of a name. |
| The list | `Konami id`, `Internal id`, `Name`. |
| `Internal id (0 = no card):` + `Set` | Changes the picked Konami id's internal id. 0 means "no such card", which is how deleting a card works. |

The status line tells you how many cards and reserved ids there are, any problems, and the next free id for a new card.

## Reserved Ids

904 Konami ids in the game's range have **no card**, but the game still keeps data for them (effects and the like). They're shown as *"reserved: the game keeps data for this id (effects...), not free"*. If you try to map one, WolfX warns you: *"a card put here inherits that"*. Don't reuse them, use 15300 and up for new cards.

## Un-deleting A Card

If you deleted a game card on the [Card Manager](WolfX-‐-Card-Manager) and want it back:

1. Find its Konami id here (it shows internal id 0).
2. Type its old internal id into `Internal id (0 = no card):` and `Set`.
3. `Save`.

*If you don't know the old internal id, `File -> Remove WolfX's patch` puts every game file back the way it was, but that undoes your other changes too.*

## Things To Know

- The game ignores the file unless it stays exactly **22,138 bytes**. WolfX keeps it that size for you.
- If your table has problems (an internal id used twice, an id past the game's table), `Save` lists them and asks *"Save anyway?"*.
