The game's decks: every opponent's deck, the starter decks, the story decks. The game has **700 deck slots**. This page is the newer, easier way to do what [Editing Story Deck](How-To-Edit-Story-Deck) used to: no extracting `decks.zib`, no YDC Manager.

- **Standard:** every deck, the game's and your new ones, goes into `main\deckdata_<lang>.bin`, and its cards into `decks.zib` (both in the patch).
- **Additional:** a deck that holds **custom cards** keeps only the game's cards in its `.ydc` (the game checks deck files while it loads, before custom cards exist), and its full list goes to `Yu-Gi-Oh-Ex\decks.json`. **Yu-Gi-Oh-Campaign** puts the custom cards in once the game is running. New decks are listed there too, with their unlock flag.

---

You'll Need

- **WolfX**, with the game open (**and the game closed** when you save)
- **Yu-Gi-Oh-Campaign**, for decks with custom cards, new decks being unlocked, and shared Free Duel decks

---

![WolfX -> Decks](.RES/WolfX_Decks.png)

## The Toolbar

| Control | What it does |
|---|---|
| `Save` | The game's decks into `deckdata_*.bin` and `decks.zib`, new decks / custom cards into `decks.json` (`Ctrl+S`). |
| `Language:` | The language titles are shown in. |
| `Show:` | `All decks`, a series, `Starter decks`, or `Changed / new`. |
| `Find:` | An id, file name, title or owner. |
| `New deck` | An empty deck in the next free id. |
| `Duplicate` | A copy of the selected deck, cards and all. |
| `Delete...` | Deletes the selected deck (one you added, or one of the game's, taken out of deckdata in the patch). |
| `Import deck...` | A `.ydk` (YGOPro, EDOPro or Master Duel export, by card password) or a `.ydc` (the game's format). |
| `Export deck...` | The selected deck's cards as a `.ydk` or `.ydc`. |

The list shows `Title`, `Owner`, `Series` and `Cards`.

## A Deck's Fields

| Field | What it means |
|---|---|
| `File name (decks.zib/<name>.ydc):` | The deck's file inside `decks.zib`. |
| `Owner (character):` | Who owns it. **A character only appears in Free Duel when they own their deck**, see [Characters](WolfX-‐-Characters). |
| `Series:` | `-1: starter deck`, or the series it belongs to. |
| `Signature card:` | The card shown for the deck in menus. |
| `Content pack (sku):` | Which content pack it belongs to. |
| `Unlocked` | *(new decks)* Yu-Gi-Oh-Campaign marks it unlocked in the save. |
| `Used by:` | Read-only: whose Free Duel deck it is, which story duels use it, or that it's a starter deck. |
| Title grid | `Language`, `Title`, `Text 2 (unused by the game's menus)`, `Text 3`. |

### The Cards

`Main deck:`, `Extra deck:` and `Side deck:`, each a list with:

| Button | What it does |
|---|---|
| `Add...` | Pick cards to add (by name). |
| `Remove` | Remove the selected cards. |
| `Sort A-Z` | Sort the list by name. |
| `Clear` | Empty the list. |

The game holds at most **60 main, 15 extra and 15 side**.

The line under the cards tells you where they'll be saved: *"Saved into decks.zib as yugi.ydc."*, *"A new deck: its cards are saved to decks.json"*, or *"It holds custom cards, so its cards are saved to decks.json"*.

## Changing An Opponent's Deck

1. `Find:` their name (it matches the owner) and pick their deck.
2. `Remove` the cards you don't want, `Add...` the ones you do.
3. `Save`, start the game and duel them.

## Importing A Deck From YGOPro / Master Duel

1. Pick a deck to replace, or none.
2. `Import deck...` and pick your `.ydk`.
3. WolfX asks *"Make a new deck from ...? Yes: a new deck. No: replace the cards of ..."*.
4. It tells you what happened, e.g. *"Imported 40 / 15 / 0 cards into deck 701"*. Cards over the game's limits are left out, and passwords that match no card are listed.
5. Set the `Owner`, title and so on, and `Save`.

## Giving An Opponent A Brand New Deck

1. `New deck` (*"Deck N added. Assign it in Characters."*).
2. Set its title, `Owner`, and add its cards.
3. On [Characters](WolfX-‐-Characters), set that character's `Deck:` to it.
4. `Save` both pages.

*Yu-Gi-Oh-Campaign lets two characters share one Free Duel deck. Without it, a character needs to own their own.*

## Deleting A Deck

`Delete...` warns you if the deck is still used: *"Still used by: duelist 5 (Yugi), story duel 65"*. Give them another deck on [Characters](WolfX-‐-Characters) or the [Story Editor](WolfX-‐-Story-Editor), or they'll have none.

---

*If you want to work with the `.ydc` files themselves, see [Deck Files (.ydc)](WolfX-‐-Deck-Files).*
