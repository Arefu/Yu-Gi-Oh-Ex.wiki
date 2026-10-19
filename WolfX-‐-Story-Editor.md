The campaign's story duels and the scenes around them, all in one place. Each duel has its settings (who duels who, with which decks, in which arena) and up to three scenes: the **intro** before it, the **win** scene and the **lose** scene. The scene editor shows you a live preview of the game's stage, with the backgrounds and character sprites, and can play the scene back.

- **Standard:** the game's duels and every scene go into `main\dueldata_<lang>.bin` and `main\scriptdata_<lang>.bin` (in the patch). The game has **226** duel ids.
- **Additional:** duels of a **new series** (one made on [Campaign Series](WolfX-‐-Campaign-Series), which the game can't list on its own) go to `Yu-Gi-Oh-Ex\storyduels.json`, read by **Yu-Gi-Oh-Campaign**.

---

You'll Need

- **WolfX**, with the game open (**and the game closed** when you save)
- **Yu-Gi-Oh-Campaign**, for duels in new series
- **Yu-Gi-Oh-Media**, if your scenes play videos, voices or sounds

---

![WolfX -> Story editor](.RES/WolfX_StoryEditor.png)

## The Toolbar

| Control | What it does |
|---|---|
| `Save` | The game's duels and scenes into dueldata / scriptdata, new series' duels into `storyduels.json` (`Ctrl+S`). |
| `Language:` | The language titles and scene text are shown in. |
| `Series:` | `All series`, one series, or `Changed / new`. |
| `Find:` | An id, key, part of a title or a character's name. |
| `New duel` | A duel in the next free id, at the end of the shown series. |
| `Duplicate` | A copy of the selected duel (and its scenes) at the end of its series. |
| `Delete duel...` | Deletes the duel and its scenes (one you added, or one of the game's, taken out of dueldata in the patch). |
| `Remove scene` | Removes the scene on the open tab, so the duel plays without it. |

The list shows `Id`, `Series`, `#` (order in the series), `Title`, and `Player vs opponent`.

## The Duel Tab

![WolfX -> Story editor -> Duel](.RES/WolfX_StoryEditor_Duel.png)

| Field | What it means |
|---|---|
| `Key (dialog <key>_INTRO / _OUTRO / _OUTRO_LOSE):` | The duel's key. **Its scenes are found by this key**, so the scenes follow it when you rename it. |
| `Series:` | Which series it's in. |
| `Plays as tutorial:` | `The game's rule (order 1 is the series' tutorial)`, `Never a tutorial`, or a specific tutorial (a game one, or a new one from [Tutorials](WolfX-‐-Tutorials)). |
| `Order in the series (1-48):` | Its place in the series' list. The note beside it warns you if another duel has the same order (*"only one is listed"*). |
| `Player character:` / `Player deck:` / `costume:` | Who you play as, with which deck, and an optional costume for their sprite. |
| `Opponent character:` / `Opponent deck:` / `costume:` | Who you duel. |
| `Arena:` | Where. |
| `Reward pack (first win):` | A pack you get the first time you win, -1 for none. |
| `Content pack (sku):` | Which content pack it's part of. |
| `Not needed to unlock the opponent's own deck` | The game's two crossover duels have this ticked. |
| Text grid | `Language`, `Title`, `Description`, `Tip (after a loss)`. |

## The Scene Tabs (Intro / Win / Lose)

![WolfX -> Story editor -> Intro scene](.RES/WolfX_StoryEditor_IntroScene.png)

Each scene is a list of **steps**. On the left are the steps (`#`, `Who`, `Position`, `Expression`), on the right is the **stage as it looks at the selected step**, and underneath are the selected step's fields and its text in every language.

If the duel has no scene yet, you'll see *"There is no ... scene: the duel plays without it."* and a `Create ...` button. A new scene starts with the background of the duel's other scenes and the two duelists in their places.

### The Scene Toolbar

| Button | What it does |
|---|---|
| `Add line` | A character line after the selected step (the same speaker). |
| `Narrator` | A narrator line. |
| `Background` | A background change. |
| `Prop` | Shows a prop (Millennium items, cards...). |
| `Video` | A video, `Yu-Gi-Oh-Ex\movies\<name>.mp4`, full screen. *Needs Yu-Gi-Oh-Media.* |
| `Voice` | Spoken audio for the selected text line (`Yu-Gi-Oh-Ex\voices`). The line becomes its subtitle, and moving on stops it. *Needs Yu-Gi-Oh-Media.* |
| `Sound` | A sound that plays to its end while the scene goes on. *Needs Yu-Gi-Oh-Media.* |
| `Duplicate` | A copy of the selected step. |
| `Up` / `Down` | Move the step. |
| `Remove` | Remove the step. A scene needs at least one, use `Remove scene` to drop the whole thing. |
| `◀ Prev` / `▶ Play` / `Next ▶` | Step through the scene, or **play it** from the selected step, each line up for as long as it takes to read. `Space` on the list plays too, `Page Up` / `Page Down` step. The speed box beside them sets how fast Play goes. |

### A Step's Fields

| Field | What it means |
|---|---|
| `Who:` | A character key, `narrator`, or `command` (for backgrounds, props, videos, voices and sounds). |
| `Position:` | `LEFT`, `CENTER`, `RIGHT`, `NONE` (leaves the stage), `LEFT:FADEIN`, `CENTER:FADEIN`, `RIGHT:FADEIN`, `FADEOUT`. For a command: `BG`, `PROP_ON`, `PROP_OFF`, `VIDEO`, `VOICE`, `SOUND`. |
| `Expression / picture:` | The character's expression (it's a sprite: `<key>_<expression>.png`, e.g. `smile`, `anger`), or the background / prop / video / voice name for a command. |
| Text grid | `Language` and `Text ({GAMERTAG} = the player's name)`. |

### Dragging Characters

You can **drag a character on the stage** to another slot. If the selected step is theirs it moves them, otherwise a new step is added after it. Drag them off the edge of the stage and they leave (`NONE`).

*The `⤢` button on the stage opens it larger, with Play / Prev / Next there too.*

## Writing A Short Intro

1. Pick a duel and open **Intro scene** (or `Create ...` if it has none).
2. Select the first step and click `Background`. Set `Expression / picture:` to a background, e.g. `classic_school`.
3. `Add line` for the first character. Set `Who:` to their key (`yugimuto`), `Position:` to `LEFT`, an expression (`smile`) and their line in the text grid.
4. `Add line` again and change `Who:` to the opponent (`joeywheeler`), `Position:` `RIGHT`.
5. Use `Narrator` for anything nobody says out loud.
6. Press `▶ Play` and watch it.
7. `Save`.

## Things To Know

- The game's own duels go into the game's files, and so do your new duels **in the game's 6 series**. Only duels in a **new** series go to `storyduels.json`.
- `{GAMERTAG}` in text is replaced with the player's name.
- Deleting a game duel leaves a gap at its order in the series, the list just skips it.
