Change the game's music: what plays on the title screen, in duels, in the VS intro, on the results screen and so on. You can set music **everywhere**, or only in **one arena**, against **one opponent**, or in **one story duel**, and give a slot several tracks so one is picked at random.

This page is **additional content**: `Yu-Gi-Oh-Ex\music.json`, and the music files copied into its music folder, played by **Yu-Gi-Oh-Media**.

---

You'll Need

- **WolfX**, with the game open
- **Yu-Gi-Oh-Media**
- Your music, as **mp3**, **wav** or **flac**

---

![WolfX -> Music](.RES/WolfX_Music.png)

## The Toolbar

| Button | What it does |
|---|---|
| `Save` | Saves `music.json` (`Ctrl+S`). |
| `Add files...` | Adds mp3 / wav / flac files to the selected slot. They're **copied into the music folder**. |
| `Add game track` | Plays one of the game's own tracks for this slot instead (e.g. use the VRAINS duel music everywhere). |
| `Remove` | Removes the selected rows. |
| `Play` / `Stop` | Listen to the selected row's file. *Windows can't play every file here (flac needs a codec), but the game still can.* |
| `Open music folder` | Opens the folder the music is read from. |

## The Defaults Row

| Field | What it means |
|---|---|
| `Music folder (in Yu-Gi-Oh-Ex):` | Where the files live, `music` by default. |
| `Volume:` | 0 - 2, 1 = normal. |
| `Fade in (ms):` / `Fade out (ms):` | How long to fade. |

*These are the defaults for rows that leave them blank.*

## Where It Plays (Left)

**"Where it plays (the most specific wins: story duel, opponent, arena, everywhere)."**

- **Everywhere** — menus and every duel.
- **Arenas** — music for one arena.
- **Opponents** — music when duelling one character.
- **Story duels** — music for one story duel.

To add one, pick the kind (`Arena`, `Opponent` or `Story duel`) and which one in the boxes underneath, then `Add`. `Remove` takes it away (with its rows).

## The Rows (Right)

| Column | What it means |
|---|---|
| `Slot` | Which of the game's music slots (see below). |
| `File` | Your file. Double-click to pick another. |
| `Or a game track` | One of the game's own tracks instead. |
| `Volume` | Overrides the default. |
| `Loop` | Whether it loops. |
| `Loop start` / `Loop end` | In seconds, 0 = the whole file. |
| `Fade in` / `Fade out` | Override the defaults. |

**Several rows for one slot means one is picked at random each time it starts.**

### The Slots

| Slot | What it is |
|---|---|
| `mus_title` | Title and menus (**Everywhere only**). |
| `mus_duel_01`, `mus_duel_03`, `duel_normal_2_t` | Duel music. |
| `mus_arc_v` | Duel music in the ARC-V arena. |
| `mus_vrains` | Duel music in the VRAINS arena. |
| `duel_1_r` / `duel_1_y` / `duel_2_r` / `duel_2_y` | The LP pinch music (two pairs). |
| `mus_vs01` | The VS intro before a duel. |
| `mus_tutorial` | Tutorial duels. |
| `system_result` | Duel end and results. |
| `system_deck` | A sound effect slot. |
| `duel` | *Shortcut:* every duel track at once. |
| `pinch` | *Shortcut:* every LP pinch track at once. |

## Giving An Opponent Their Own Theme

1. Under **Where it plays**, pick `Opponent`, then the character (e.g. Seto Kaiba), and `Add`.
2. With them selected, `Add files...` and pick your track.
3. Set its `Slot` to `duel` (every duel track).
4. `Save`, start the game and duel them.

## Things To Know

- `Save` checks every row: one with no file and no game track, a file that doesn't exist (the game would play its own track), or a loop end before its start. It lists them and asks *"Save anyway?"*.
- `music.json` is read when the game starts.
