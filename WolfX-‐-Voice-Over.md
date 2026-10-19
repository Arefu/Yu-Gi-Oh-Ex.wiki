Give duelists **voice lines**: things they say when something happens in a duel. "Kaiba says one of these when my opponent attacks." "Yugi says this when he summons Dark Magician." Every line reads as a sentence underneath the grid, so you're never guessing what a row means.

This page is **additional content**: `Yu-Gi-Oh-Ex\voices.json`, and the audio files copied into `voices\<character id>\`, played by **Yu-Gi-Oh-Media**.

---

You'll Need

- **WolfX**, with the game open
- **Yu-Gi-Oh-Media**
- Audio files, **mp3**, **wav** or **flac**

---

![WolfX -> Voice Over](.RES/WolfX_VoiceOver.png)

## The Toolbar

| Button | What it does |
|---|---|
| `Save` | Saves `voices.json` (`Ctrl+S`). |
| `Add line...` | Pick one or more audio files: a new line for this character (one of the files is picked at random each time). |
| `Add files to line...` | More files for the selected line. *More files = less repetition.* |
| `Remove` | Removes the selected lines. |
| `Play` / `Stop` | Listen to one of the line's files. |
| `Open voices folder` | Opens the folder the files are read from. |

## The Settings Row

| Field | What it means |
|---|---|
| `Voices folder (in Yu-Gi-Oh-Ex):` | Where the files live, `voices` by default. |
| `Volume:` | The volume of the lines. |
| `Music while talking (%):` | Turns the music down while someone's talking (50 = half). |
| `Quiet time after a line (s):` | How long after a line before another one can play. |

## Who Talks (Left)

Every character, **custom characters from the [Characters](WolfX-‐-Characters) page included**. `Find a character...` filters, and `Only characters with lines` hides the rest.

## The Lines (Right)

*"Akiza Izinski (character 1) says..."*, then one row per line:

| Column | What it means |
|---|---|
| `When` | What happens (see below). |
| `Against` | Only when duelling this character. |
| `Amount` | Damage: at least this much. LP: this many or fewer. In hand: how many of the cards (0 = all of them). |
| `Cards (double-click)` | Summon / attack: only these cards. In hand: the cards to hold. Double-click to pick them. |
| `Summoned` | Summon lines: only when summoned this way (Normal / Tribute, Flip, Special, Fusion, Synchro, Xyz, Link, Ritual, Pendulum). |
| `Card kind` | Activate / Set / destroyed lines: only a monster, a Spell or a Trap. |
| `Chain` | Activate lines: only when it starts a chain, or only in response to another card (a Trap springing). |
| `LP standing` | Turn start lines: only when the speaker is winning / losing / even on LP. |
| `Win by` | Win / lose lines: only when the duel is won a certain way (Exodia, deck-out, surrender, Final Countdown...). Said **before** the finish animation. |
| `Files (double-click)` | The audio files. |
| `Chance %` | How often, 1 - 100. |
| `Once` | Once per duel, once per turn (two Dark Magicians attacking: one line), or every time. |
| `Volume` | This line's volume. |

Columns that don't apply to the line's `When` are greyed out.

### When

The duel starts; my turn starts / my opponent's turn starts; I / my opponent enter the Battle Phase; I / my opponent summon a monster; I / my opponent attack; I / my opponent attack directly; my / my opponent's attack will win the duel if it lands; I / my opponent activate a card or effect; I / my opponent Set a card; my / my opponent's card is destroyed; I / my opponent hold cards in hand; I / my opponent take damage; my / my opponent's LP fall to an amount or below; I win; I lose; the duel is a draw.

## Giving Kaiba A Line

1. Pick **Seto Kaiba** on the left.
2. `Add line...` and pick a few audio files of him saying something when attacking. *"Added a line with 3 file(s). Now choose when it's said."*
3. Set `When` to **I attack**.
4. Double-click `Cards` and pick Blue-Eyes White Dragon if it should only be for that card.
5. Read the sentence under the grid: *"Seto Kaiba says one of 3 files when I attack with Blue-Eyes White Dragon"*.
6. `Save`.

## Things To Know

- Lines play **at most once per duel** by default, and never repeat a file until all of the line's files have played.
- **Only one line plays at a time.** The duel start and the result always get through.
- `Save` checks for lines with no files, missing files (skipped in game), an "in hand" line with no cards, and a chance outside 1 - 100.
