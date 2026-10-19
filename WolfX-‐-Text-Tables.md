The game has two small tables of words it uses all over the place, in every language side by side:

- **WORD** — the words on card frames: the brackets, attributes (`LIGHT`, `DARK`...), types (`Dragon`, `Warrior`...), card kinds (`Fusion`, `Effect`...) and so on, grouped by number (attributes from 10, types from 100, kinds from 200...).
- **DLG** — the duel's prompts and messages.

- **Standard:** changes to the game's entries go into `bin\WORD_` / `DLG_` `Indx` + `Text` files, per language, in the patch.
- **Additional:** entries you **add** after the game's (for custom card kinds, types or prompts) go into `Yu-Gi-Oh-Ex\text.json`, which **Yu-Gi-Oh-Core** (always on) gives to the game.

---

You'll Need

- **WolfX**, with the game open

---

![WolfX -> Text tables](.RES/WolfX_TextTables.png)

## The Layout

| Control | What it does |
|---|---|
| `Save` | Changes to the game's entries into its files, added entries into `text.json` (`Ctrl+S`). |
| `Table:` | `WORD (card frame words)` or `DLG (duel prompts)`. |
| `Find:` | Shows only rows containing this, in any language. |
| `Add entry` | Adds an entry at the end, in **every** language. The English text is copied to the others until you translate them. |
| `Remove last added` | Removes the last entry **you** added. The game's own entries can't be removed, the game reads them by number. |

The grid has `#`, `For` (what the entry is, e.g. `attribute 1`, `bracket 2`), and a column per language: English, French, German, Italian, Japanese, the reading (R) and Spanish. Changed rows are marked `(changed)` and added ones `(new)`.

**Click a cell in a language column** to edit it in the box underneath. The dark box under that is a **preview** of the text with the game's colours (`⤢` opens it larger).

## Markup

- `@0` - `@9` and `@A` - `@G` are colours (`@0` = back to normal).
- `%s` is a card name the game fills in (the preview shows `[Card Name]`).
- New lines are kept as you type them.

## Adding A Word For A Custom Card Type

1. `Table:` `WORD (card frame words)`.
2. `Add entry`. WolfX says *"Added WORD 246. Type the text for each language; the others keep this text until translated."*
3. Type your word in English, and in the other languages if you can.
4. `Save`. The entry goes into `text.json`.

Then use its number wherever the custom card needs it.
