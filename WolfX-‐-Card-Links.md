`CARD_Link.bin` is a table of which cards, archetypes and counters each card's text **mentions**. Pot of Greed mentions nothing; "Dark Magician Girl" mentions Dark Magician; a Spell Counter card mentions Spell Counters.

**Be aware:** the game loads this file but, as far as anyone has found, **never actually uses it**, and no plugin reads `cardlinks.json` yet either. So editing it doesn't change anything in game right now. It's documented here so the page makes sense, and so the data is right if something starts using it.

- **Standard:** links between things the game has go into `bin\CARD_Link.bin`.
- **Additional:** a custom card's links go into its `cards.json` entry, and other links with custom cards or custom archetypes into `Yu-Gi-Oh-Ex\cardlinks.json`.

---

You'll Need

- **WolfX**, with the game open

---

![WolfX -> Card links](.RES/WolfX_CardLinks.png)

## The Layout

| Control | What it does |
|---|---|
| `Save` | Game links into `CARD_Link.bin`, links with custom cards or archetypes into `cardlinks.json` (`Ctrl+S`). |
| `New card...` | Give links to a card that has none yet. |
| `Show:` | `All cards with links`, `Changed`, or `Problems`. |
| `Find:` | A Konami id or part of a name. It matches the card **or** one of its targets. |
| The card list | `Konami id`, `Card`, `Links`. |
| Targets (right) | *"Blue-Eyes White Dragon (4007) mentions:"* with `Target`, `Kind` and `Name`. |
| `Add card...` | Add cards the text mentions. |
| `Archetypes...` | Tick the archetypes it mentions (unticking one removes it). |
| `Add counter...` | Add a counter kind. Pick a known one, or type any number 1000 and up as the `Code:`. |
| `Remove` | Remove the selected targets. |

## The "Problems" Filter

`Problems` lists entries that are wrong **in the game's own file** (Konami left a few odd ones in). If your changes add problems, `Save` lists them and asks *"Save anyway?"*.
