Play your own **mp4 videos** in the game:

- as a card's **summon cut-in** (replacing the game's for the 23 cards that have one, or adding one to any card),
- as the **Exodia finish**,
- when **something happens in a duel** (the same choices as [Voice Over](WolfX-‐-Voice-Over) lines),
- when the **game starts**,
- **before or after a story duel**,
- or from a **menu button**.

This page is **additional content**: the mp4 files in `Yu-Gi-Oh-Ex\movies` and `Yu-Gi-Oh-Ex\videos.json`, played by **Yu-Gi-Oh-Media**.

---

You'll Need

- **WolfX**, with the game open
- **Yu-Gi-Oh-Media**
- Your videos as **mp4** (H.264 always works)

---

![WolfX -> Videos](.RES/WolfX_Videos.png)

## The Toolbar

| Button | What it does |
|---|---|
| `Save` | Saves `videos.json` (`Ctrl+S`). |
| `Add video...` | Copies an mp4 into the movies folder under a name you choose (the name menus and `videos.json` call it). |
| `Add card cut-in...` | Copies an mp4 in as a card's summon cut-in: you pick the card, and it's named by the card's id. |
| `Rename...` | Renames a video, and updates everything that uses it. |
| `Delete` | Deletes the selected mp4 from the movies folder. |
| `Play` | Opens the video in Windows' player. |
| `Open movies folder` | Opens `Yu-Gi-Oh-Ex\movies`. |

The sidebar on the left has four sections, each with a count of what it holds.

## Videos

The mp4s in `Yu-Gi-Oh-Ex\movies`, with `Video`, `Plays` (what it does, in words) and `Size`.

- A video **named after a card id** (e.g. `4007`) is that card's summon cut-in.
- A video called **`exodia`** replaces the Exodia finish.
- **Any** video can also play from a menu button: on [Menus](WolfX-‐-Menus), `When pressed:` `play a video`. The `Plays` column shows the menu action for it, e.g. `menu action {"video": "4007"}`.

## In Duels

*"Plays a video full screen when something happens in a duel - the same choices as Voice Over lines. The duel waits while it plays; Esc or a click skips it."*

`Add duel video`, `Remove`, then one row per video entry:

| Column | What it means |
|---|---|
| `When` | What happens (the duel starts, a turn starts, a monster is summoned, attacks, attacks directly, an attack will win, a card is activated / Set / destroyed, damage is taken, LP fall, the duel is won / lost / a draw). |
| `Who` | The player's, their opponent's, or either. |
| `Amount` | Damage: at least this much. LP: this many or fewer. Turn start: LP at or below (0 = any). |
| `Cards (double-click)` | Only these cards (none = any). |
| `Summoned` | Only summoned this way. |
| `Card kind` | Only a monster / Spell / Trap. |
| `Chain` | Starts a chain, or in response. |
| `LP standing` | Winning / losing / even. |
| `Win by` | Won a certain way. |
| `Duelist` | Only when this character is the one doing it. |
| `Against` | Only when the other duelist is this character. |
| `Videos (double-click)` | Which videos (one is picked each time; none repeats until all have played). |
| `Chance %` | How often. |
| `Once` | Once per duel, once per turn, or every time. |

The selected row is read back as a sentence underneath: *"Plays dragon.mp4 full screen when I summon Blue-Eyes White Dragon (Special Summon)"*.

## Game Start

*"Ticked videos play full screen as the game starts, top to bottom."* Tick them and order them with `Move up` / `Move down`.

## Story Duels

Every story duel on the left (`Find a story duel...`, `Only duels with videos`), and on the right its two videos:

- `Before the duel starts:` — as the duel's engine starts.
- `After it ends:` — at its result.

Each has `Play`, and `Clear both` empties them. *Both play full screen, Esc or a click skips.*

## Adding A Summon Cut-In

1. `Add card cut-in...`.
2. Pick the card, e.g. Blue-Eyes White Dragon.
3. Pick the mp4. It's copied in as `4007.mp4`.
4. The `Plays` column now says *"Blue-Eyes White Dragon's summon cut-in"*.
5. Start the game and summon it.

## Things To Know

- `Save` checks every duel video entry: no videos picked, a chance outside 1 - 100, or a video that isn't in the movies folder.
- The game's own movies are `.bik`; these are separate mp4 files that Yu-Gi-Oh-Media plays instead.
