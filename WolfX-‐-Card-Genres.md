Genres are the little effect categories the game tags cards with: "Recover LP", "Help Draw", "Special Summon", "Search Deck" and so on. You see them on the card details page, and **the duel AI uses them too** when it decides what to play, so they're worth getting right on custom cards.

This page edits both kinds of content:

- **Standard:** every card the game has goes into `bin\CARD_Genre.bin` (in the patch).
- **Additional:** a custom card's genres go into its own entry in `cards.json`. Anything else the game has no place for goes into `Yu-Gi-Oh-Ex\genres.json`. Both need **Yu-Gi-Oh-MoreCards**.

---

You'll Need

- **WolfX**, with the game open
- **Yu-Gi-Oh-MoreCards**, for custom cards' genres

---

![WolfX -> Card genres](.RES/WolfX_CardGenres.png)

## The Layout

| Control | What it does |
|---|---|
| `Save` | The game's cards into `CARD_Genre.bin`, custom cards into `cards.json` / `genres.json` (`Ctrl+S`). |
| `New card...` | Give genres to a card that has none yet, a custom card for example. You pick the card, then tick its genres. |
| `Show:` | `Cards with genres`, `Changed`, `All cards`, or `Has: <genre>` to list every card with one genre (e.g. `Has: Help Draw`). |
| `Find:` | A Konami id or part of a card name. |
| The card list | `Konami id`, `Card` and `Genres`. |
| The tick list (right) | Every genre bit, written as `2  Help Draw  (DRAW)`: the bit number, its name, and its key. Tick and untick for the selected card. |

The status line says how many cards have genres (*"YGO_2020.dat: 9283 cards with genres"*).

### "hidden" And "unused"

Some genres in the tick list are marked:

- **hidden** — the game clears these bits when it reads the file, so setting them does nothing in game.
- **unused** — the game has a name for it, but no card uses it.

## Giving A Custom Card Genres

1. `New card...` (or pick it if it's already listed).
2. Pick your card. If it isn't in `CARD_IntID.bin` (custom cards never are), WolfX tells you it'll be saved to `cards.json` / `genres.json`.
3. Tick its genres, e.g. `2 Help Draw (DRAW)` for a draw card.
4. `Save`.

*You can do exactly the same thing on the Genres tab of the [Card Manager](WolfX-‐-Card-Manager) or [New cards](WolfX-‐-New-Cards). It's the same editor, just showing one card.*

## Things To Know

- `CARD_Genre.bin` is indexed by **internal id**, which is why the page needs `CARD_IntID.bin` to know which card is which (see [Card Ids](WolfX-‐-Card-Ids)).
- Old `genres.json` entries for custom cards move into `cards.json` the next time you save.
- `genres.json` is deleted when nothing is left in it.
