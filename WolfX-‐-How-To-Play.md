The game's in-game manual, **Help > How to Play**: its chapters, topics, text and pictures. You can rewrite it, translate it, add chapters and topics, and add your own pictures.

This page is **standard content**: `main\howto_db\howtoplay_<lang>.bin`, one file per language, and new pictures as `main\howto_img\help_duelimg_NNN.png`, saved into the patch. There's no fixed limit on chapters or topics.

---

You'll Need

- **WolfX**, with the game open
- PNG pictures, if you're adding any

---

![WolfX -> How to Play](.RES/WolfX_HowToPlay.png)

## The Toolbar

| Control | What it does |
|---|---|
| `Open...` | Open a `howtoplay_<L>.bin` file from anywhere on disk. |
| `Open from game` | Open the game's How to Play for the chosen language. |
| `Save` | `Ctrl+S`. Puts it, and any new pictures, into the game data. |
| `Save as...` | Save to another file. |
| `Language:` | Which language's file. |
| `New language...` | Start another language's file from this one, e.g. to translate it. You type the language letter (`E`, `F`, `G`, `I`, `J`, `S`...); the game picks the file by it. |
| `Add chapter` | A new chapter after the selected one. |
| `Add topic` | A new topic in the selected chapter. |
| `Add sub-topic` | A new sub-topic, shown with a `-` in front. |
| `Remove` | Removes the selected chapter (with its topics, after asking) or topic. |
| Up / `Down` | Move the selection. |

## The Visual Tab

![WolfX -> How to Play -> Visual](.RES/WolfX_HowToPlay_Visual.png)

On the left, the chapters and topics in a tree. On the right, the selected item's fields, and a **preview** of the game's screen that follows the selection (`⤢` opens it larger).

| Field | What it means |
|---|---|
| `Title` | The chapter or topic's name. |
| `Sub-topic (the game shows it with a "-" in front)` | Makes a topic a sub-topic. |
| `Picture (0 = none):` | Which `help_duelimg_NNN.png` it shows (1 - 255). |
| `Use a picture file...` | Pick a PNG for the selected topic. It becomes the topic's picture number (or the next free one) and is written when you save. |
| `Text` | The topic's text. |

**Markup:** `@7` blue, `@B` red, `@0` back to normal, `@/` and `@|` switch to the other font and back.

## The Script Tab

![WolfX -> How to Play -> Script](.RES/WolfX_HowToPlay_Script.png)

The whole manual as text, for bulk edits:

```
# Chapter
## Topic
### Sub-topic
#! picture 12
The topic's text goes here.
```

A text line that starts with `#` or `\` needs a `\` in front. **Switching back to Visual applies it**, and if there are problems it tells you which lines and changes nothing.

## Adding A Topic With A Picture

1. Pick the chapter and `Add topic`.
2. Give it a `Title` and its `Text`.
3. `Use a picture file...` and pick your PNG. *"Picture 31 (help_duelimg_031.png) will be saved with the text."*
4. Check the preview.
5. `Save`.

## Translating It

1. Open the English one.
2. `New language...`, type the letter (e.g. `F`). *"Now editing French (F), starting from the text that was open."*
3. Translate it on the Script tab (the quickest way) or the Visual tab.
4. `Save` writes `howtoplay_F.bin`.
