The campaign has 6 series: Duel Monsters, GX, 5D's, ZEXAL, ARC-V and VRAINS. This page lets you **add your own series** after them, each with its own name, logo and unlock rule, and its own story duels.

This page is **additional content**: `Yu-Gi-Oh-Ex\campaigns.json`, read by **Yu-Gi-Oh-Campaign**. The game's own 6 series can't be renamed (the game has no file for them), but you can hide them.

---

You'll Need

- **WolfX**, with the game open
- **Yu-Gi-Oh-Campaign**

---

![WolfX -> Campaign series](.RES/WolfX_CampaignSeries.png)

## The Layout

| Button | What it does |
|---|---|
| `Save` | Saves `campaigns.json` (`Ctrl+S`). |
| `New series` | Adds a series after the last one. |
| `Delete series...` | A new series is removed. A game series is **hidden**: left out of the campaign's series list, but its duels and progress stay. |
| `Restore` | Puts a hidden game series back on the list. |

The list on the left shows the game's 6 (marked `(game)`) and then yours.

## A Series' Fields

| Field | What it means |
|---|---|
| `Series number (6-63):` | Its number. The game's are 0 - 5. |
| `Logo (pdui\SeriesLogo):` | Which logo it shows: a game series' logo, or one you've added to the sheet on [Sprite Sheets](WolfX-‐-Sprite-Sheets) (`Add sprite from PNG...` with a name like `logo_mynew`). |
| `Opens:` | `From the start`, `Never (stays locked)`, or `After the last duel of <series> is won`. |
| Name grid | `Language` and `Name (an empty language uses English)`. |

The line underneath tells you its place: *"Series 7 on the list. Its duels are the Story editor's duels with this series (orders 1-48); new series' progress is kept in the save file (Yu-Gi-Oh-Core's save extension)."*

## Making A New Series

1. `New series` (*"Series 7 added. Give it duels on the Story editor"*).
2. Give it a name and pick a logo.
3. Pick when it `Opens:`, e.g. after the last duel of VRAINS.
4. `Save`.
5. Go to the [Story Editor](WolfX-‐-Story-Editor), pick your series in `Series:` and use `New duel` to give it duels.

## Things To Know

- A new series is listed after the game's 6, and **borrows series 6's save space** while it's picked. Its progress is kept by Yu-Gi-Oh-Core in the save file's extension.
- Hiding a game series may upset things that expect it, like the overall completion % or a new series set to open after it.
- Removing a new series leaves its duels in `storyduels.json`, they just aren't listed anywhere until you move them to a series.
