Arenas are the duel backgrounds. The game has 14 of them, built into the exe (ids 1 - 8 and 13 - 18). This page lists those, lets you **change their pictures**, and lets you **add new arenas**.

- **Additional:** new arenas are listed in `Yu-Gi-Oh-Ex\arenas.json`, read by **Yu-Gi-Oh-Campaign**.
- **Standard:** every arena's files (`arenas\<folder>.jpg`, or `arenas\<folder>\animlist.txt` and its pictures for the animated ones) go into the patch.

---

You'll Need

- **WolfX**, with the game open (**and the game closed** when you add pictures)
- **Yu-Gi-Oh-Campaign**, for new arenas
- Your background picture(s)

---

![WolfX -> Arenas](.RES/WolfX_Arenas.png)

## The Toolbar

| Button | What it does |
|---|---|
| `Save` | Saves `arenas.json` (`Ctrl+S`). |
| `New arena...` | A new arena **copied from the selected one**. A still arena (classic, gx...) copies its picture; an animated one (blimp, vrains_dimension, vrains_2019) copies its `animlist.txt` and pictures. |
| `New from picture...` | A new still arena from any image (saved as `arenas\<folder>.jpg`). |
| `New animated...` | A new animated arena from your pictures. Each PNG is a layer of a new `animlist.txt`, back to front. |
| `Set picture...` | Changes the selected arena's background picture. Works on **the game's arenas too**. Any image, saved as a JPEG. |
| `Delete...` | Deletes the selected **new** arena (its files stay in the patch). Duelists and duels set to it fall back to the classic arena. |

The list shows the game's 14 first (`1: classic (game)` and so on), then yours.

## A New Arena's Fields

| Field | What it means |
|---|---|
| `Arena id (not 1-8, 13-18):` | Its id. Pick one above 0 that isn't a game arena's. |
| `Folder (arenas\<folder>\animlist.txt):` | A plain ASCII name: no spaces, slashes or dots. |
| Name grid | `Language` and `Name (WolfX lists; an empty language uses English)`. |

Duelists ([Characters](WolfX-‐-Characters)), story duels ([Story Editor](WolfX-‐-Story-Editor)) and [Music](WolfX-‐-Music) pick arenas by id.

## Changing A Game Arena's Background

1. Pick the arena, e.g. `1: classic (game)`.
2. `Set picture...` and pick your image.
3. Done, it's saved into the patch straight away (*"arenas\classic.jpg saved into YGO_2020-Ex.dat"*).

*An animated arena's look comes from its `animlist.txt` folder, so for those, edit it on the [Animlists](WolfX-‐-Animlists) page instead.*

## Making A New Arena

1. `New from picture...` and pick a background image (or `New arena...` to start from a copy of the selected one).
2. Give it an id, a folder name and a name.
3. `Save`.
4. Give it to a duelist on [Characters](WolfX-‐-Characters), or a story duel on the [Story Editor](WolfX-‐-Story-Editor).

For an animated one, use `New animated...` and pick your layer PNGs (back to front), then position and move them on the [Animlists](WolfX-‐-Animlists) page.
