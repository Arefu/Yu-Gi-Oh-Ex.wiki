The game's Steam tutorials: the scripted duels in **Help > Tutorial** that walk you through the rules. There are 26 of them, in 6 languages. This page edits them, plays them back frame by frame, and lets you make new ones.

- **Standard:** the game's tutorials (1 - 26), `duel\tutorial\steam_tutorial_NN_<lang>.bin`.
- **Additional:** new numbers (27 - 99) are saved as `Yu-Gi-Oh-Ex\tutorials\*.json`, and **Yu-Gi-Oh-Campaign** adds them to Help > Tutorial.

---

You'll Need

- **WolfX**, with the game open
- **Yu-Gi-Oh-Campaign**, for new tutorials to be listed in game

---

![WolfX -> Tutorials](.RES/WolfX_Tutorials.png)

## The Toolbar

| Control | What it does |
|---|---|
| `Open...` | Open a `steam_tutorial_NN_<L>.bin` file from anywhere on disk. |
| `Open from game` | Open the game's tutorial (or your `Yu-Gi-Oh-Ex` JSON if you saved one). |
| `Save` | `Ctrl+S`. A tutorial the game has goes into the game data; a new number goes into `Yu-Gi-Oh-Ex\tutorials` as JSON. |
| `Save as...` | Save to another file. |
| `Tutorial:` | Which tutorial. `(campaign)` marks ones the campaign uses, `(not listed)` ones that aren't in the menu. |
| `Language:` | Which language. |
| `New tutorial...` | Start a new tutorial under a number: blank, or a copy of this one. |
| `Delete tutorial...` | Deletes a **new** tutorial (27 - 99) in every language. The game's own (1 - 26) are built into Help > Tutorial and stay. |
| `Copy to languages...` | Writes this tutorial as the other languages' files too, e.g. a new tutorial before it's translated. |

For a new number you also get **Help > Tutorial** settings: `Title:` (empty = "Tutorial NN"), `Arena:`, and `Listed in Help > Tutorial`. *These are shared by every language; the English file's win.*

## The Visual Tab

![WolfX -> Tutorials -> Visual](.RES/WolfX_Tutorials_Visual.png)

### The Steps

A list of steps (`Op`, `What`, `Text`) with:

| Button | What it does |
|---|---|
| `Add step` | Insert a step after the selected one. |
| `Duplicate` | Copy the selected step and its text. |
| `Remove` | Remove the step. |
| Up / `Down` | Move it. |
| `Renumber ids` | Number the steps 0, 1, 2... *Cosmetic: the game never reads the ids.* |

### The Selected Step

`Op` (the operation), `P1` - `P4` (its parameters, labelled with what they mean for that op, e.g. "player (0 you, 1 opp.)", "frames (60 = 1 s)", "card id"), `Id (not read by the game)`, `Has text`, `Card...` (pick a card for a card id parameter), `Insert card name...`, and the text.

In text: **`$1234`** is a card's name, **`$A $B $X $Y`** are the button icons, **`@2`** green... **`@0`** normal, and new lines are as typed.

The ops the game knows:

| Op | Does |
|---|---|
| `SetupScenario` (0x00) | Deals the board for a setup built into the game (P2 picks it). Another number deals the plain decks. |
| `Message` (0x01) | Shows the text in the message box and waits for the player to read it. P3 not 0 puts the box higher. |
| `Hint` (0x02) | Shows the text on the hint line. No text hides it. |
| `SetTurnPlayer` (0x03) | Whose turn it is (P2: 0 you, 1 the opponent), and plays the turn animation. |
| `Phase` (0x04) | Changes phase (P2: 0 Draw .. 5 End). P3 not 0 only plays the banner. |
| `MoveCursor` (0x05) | Moves the cursor to player P1's zone P2, index P3. |
| `Wait` (0x06) | Waits P2 frames (60 = 1 second). |
| `WaitForAction` (0x07) | Waits until the player does something (P1: 3 select a card, 5 card menu...). Optional hint text. |
| `ShowCard` (0x0B) | Shows card P2 in the card info panel (0 clears it). |
| `PointerSimple` (0x0C) / `Pointer` (0x0D) | Points the hand pointer at a place (0 hides it). |
| `ActivateAt` (0x0E) | Activates player P1's card in zone P2, if it can be. |
| `Label` (0x11) / `Goto` (0x1E) | A place to jump to, and the jump. |
| `RetryStart` (0x12) / `RetryEnd` (0x13) | A block the game can send the player back to if they get it wrong. |
| `AllowInput` (0x14) | P2 not 0 lets the player act. |
| `StackDeck` (0x17) | Puts card P4 at index P3 of player P2's deck, so the tutorial's draws are fixed. |
| `AllowCards` (0x1C) | The cards the player may use right now (P2, P3, P4). |
| `End` (0x7F) | Ends the tutorial (P1: 0 back to the menu, 1 win the duel, 2 leave tutorial mode) and marks it done in the save. |

Zones (best guess): 0-4 monsters, 5-9 spells/traps, 10 field, 12 + a card id = that card in the hand, 14 Extra Deck, 15 Deck, 16 GY, 17 banished. A few more ops (`Flag09`, `Set0A`, `Set0F`, `Flag18`, `Set19`...) store values whose meaning isn't known yet.

### The Preview

A duel field that plays the tutorial back: `|<` (back to the start), `<<` (previous step), `<` (one frame back), `Play` / `Pause`, `>` (one frame on), `>>` (next step), a frame counter (*"frame 120/3600 2.00 s step 5"*) and `Follow in list`.

- `Message frames:` — how long playback leaves a message up before "clicking" on (the game waits for the player).
- `Action frames:` — how long it waits at a WaitForAction before carrying on as if the player did it.

`⤢` opens it larger, with the playback controls there too. If a step is never reached when the tutorial plays (after End, or skipped), WolfX tells you.

## The Script Tab

![WolfX -> Tutorials -> Script](.RES/WolfX_Tutorials_Script.png)

The whole tutorial as text, one step a line, for bulk edits:

```
id: Op p1 p2 p3 p4 | text
```

`\n` is a new line, `#` a comment, and ops can be names or `0x..` numbers. **Switching back to Visual applies it.** If there are problems, it tells you which lines and nothing is changed.

## Making A New Tutorial

1. `New tutorial...`, pick a number (27 or up) and a `Board setup:` (built into the game), or tick `Start from a copy of the open tutorial`. `Create`.
2. Write your steps.
3. Set the Help > Tutorial `Title:` and `Arena:`, and tick `Listed in Help > Tutorial`.
4. `Save`. It goes to `Yu-Gi-Oh-Ex\tutorials` (*"a new tutorial: Yu-Gi-Oh-Campaign adds it to Help > Tutorial"*).
5. `Copy to languages...` if you want it in every language before it's translated.

*Texts that no step uses are dropped when you save, and WolfX tells you how many.*
