Edit a save file: your DP, stats, owned cards, unlocked characters and your 32 decks.

**Please back up your saves before you touch this page.** Editing a save the wrong way has wiped one before. Better yet, test on a spare save slot.

This page edits `savegame.dat` (the Steam save) or `savegame-ex.dat` (Yu-Gi-Oh-Core's save slots) directly. Saving fixes the checksum and bumps the save counter for you, and **backs up the previous save** first (it tells you where).

---

You'll Need

- **WolfX**
- **A backup of your save.** Steam keeps it in `<Steam>\userdata\<account>\1150640\remote\savegame.dat`, and Yu-Gi-Oh-Core's save slots are `savegame-ex*.dat` in the game folder.
- **The game closed**, and ideally Steam not syncing (Steam Cloud can put its own copy back while Steam runs)

---

![WolfX -> Save editor](.RES/WolfX_SaveEditor.png)

## Opening A Save

| Button | What it does |
|---|---|
| `Open...` | Lists the saves found on this PC: each Steam account's save, the game folder save, and each save slot, with when it was last written and its size. Or `Browse...` for one anywhere. |
| `Save` | Saves it back (and backs up the old one). |
| `Save as...` | Saves somewhere else. |

`Save file:` shows which file is open. The line at the bottom tells you whether the header and checksum are valid, the save counter, how many cards it owns and how many characters are unlocked.

## General

`Points (wallet):` — your DP.

## Stats

`Stat` and `Value`: every stat the save keeps (duels, wins and so on).

## Cards

Every card id from 0 to 65534 works here, custom cards included. The game's save only has room for ids up to 19999, so **Yu-Gi-Oh-Core** keeps the ones above that after the normal save data (its save extension). The editor reads and writes them there for you, and keeps any other plugin data in that part of the save just as it was.

| Control | What it does |
|---|---|
| The grid | `Konami id`, `Card`, `Copies (0-3)` and `Seen (not NEW)`. |
| `Add cards by name...` | Pick cards to add. |
| `or card id` + `Add / set` | Add (or set the copies of) one card by id. |
| `Remove selected` | Removes the selected cards. |
| `Mark all as seen` | Clears every "NEW" mark. |

## Characters

The characters the save has unlocked.

## Decks

Your 32 deck slots, listed as `1. My Deck [40/15/0]` (main / extra / side). Pick one and edit:

| Field | What it means |
|---|---|
| `Name:` | The deck's name. |
| `Character (0-239):` | The character shown with it. |
| `Main deck (up to 60):` / `Extra deck (up to 15):` / `Side deck (up to 15):` | Its cards. |
| `Apply to deck` | Puts your changes into that slot. |

## Things To Know

- Use a **spare save slot** to try things (see the save-select screen in game, or Yu-Gi-Oh-Core's `SaveSlot` setting).
- If you just want every profile to own some cards, [Unlocks](WolfX-‐-Unlocks) is safer than editing saves.
