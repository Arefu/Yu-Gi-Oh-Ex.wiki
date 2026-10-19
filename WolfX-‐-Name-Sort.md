When you sort by name in the game's deck editor, the order doesn't come from the names. It comes from two files per language, `bin\CARD_Sort_<lang>.bin` and `bin\CARD_Sort2_<lang>.bin`. So **if you rename cards, the order goes out of date**, and this page fixes it.

**Custom cards don't go in these files.** Yu-Gi-Oh-MoreCards places them among the game's cards from their `cards.json` names (or their `Sort as:` name on [New cards](WolfX-‐-New-Cards)).

---

You'll Need

- **WolfX**, with the game open

---

![WolfX -> Name sort](.RES/WolfX_NameSort.png)

## The Layout

| Control | What it does |
|---|---|
| `Save` | Saves the languages you've rebuilt into the game data. |
| `Language:` | Which language's order you're looking at. |
| `Rebuild from names` | Sorts this language's cards by their names again. |
| `Rebuild all` | Rebuilds every language that sorts by the name as written: **E F G I S**. |
| The list | `Position`, `Internal id`, `Konami id`, `Name`, with cards that are out of order marked. |

The status line tells you how the language looks:

> English: 10165 cards, the two files agree, 3 out of name order

or *"the two files DON'T agree (rebuild them)"*.

## After Renaming Cards

1. Rename your cards on the [Card Manager](WolfX-‐-Card-Manager). Its preview line will say *"(out of place after a rename: rebuild it on Name sort)"*.
2. Come here, pick the language, `Rebuild from names` (or `Rebuild all` if you renamed in several languages).
3. `Save`.

## Things To Know

- **Japanese** is sorted by the card's reading, not its name, so it's shown as *"sorted by the Japanese reading (not rebuilt here)"*.
- If you haven't rebuilt anything, `Save` just says *"Nothing to save."*.
