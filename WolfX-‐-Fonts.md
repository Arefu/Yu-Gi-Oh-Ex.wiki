The game's text is drawn with **bitmap fonts**: each font is a picture full of characters (the atlas, `fontbin\FONT_ID_*.png`) and a file saying where each character is and how to place it (`fontbin\FONT_ID_*.fbin`). There are 38 of them. This page lets you look inside, change how characters are placed, and add **aliases**, characters drawn with another character's picture, so text that uses them stops showing up as `_`.

This page is **standard content**: only the `.fbin` files change, saved into the patch. **The atlas pictures aren't edited here.**

---

You'll Need

- **WolfX**, with the game open

---

![WolfX -> Fonts](.RES/WolfX_Fonts.png)

## The Toolbar

| Control | What it does |
|---|---|
| `Save` | Saves the changed fonts into the game data (`Ctrl+S`). |
| `Font:` | Which font, e.g. `FONT_ID_NOTO_23`, `FONT_ID_CARD_ATKDEF`. |
| Table box | `Glyphs` (the normal characters) or `Alternate (@/ ... @|)`, the second table the game switches to with that markup. |
| `Find:` | A character, or its code (`U+0041`, `0x41`). |
| `Show:` | `All`, `Images` (characters with their own picture), or `Aliases`. |
| `Add alias...` | A new character drawn with an existing character's picture (e.g. `Ŋ` drawn as `N`). |
| `Remove` | Removes the selected character from this table. |
| `Check text in every font...` | Which fonts can't draw the preview text, and which characters they're missing. |

## The Glyph List

`Char`, `Code`, `Draws as` (the character whose picture it uses: itself, or another for an alias), `Size`, `Offset` and `Advance`.

## The Atlas

The font's picture with every character's rectangle on it. **Click a character** to pick it. The mouse wheel zooms around the cursor and dragging pans. The info beside it tells you the face, how many glyphs and aliases it has, the atlas size and the font's metrics.

## The Selected Glyph

| Field | What it means |
|---|---|
| `Draws as:` | The character whose picture it uses. Type a character or `U+XXXX` and press Enter to make it an alias. |
| `Offset X:` | From the pen position to the picture's left edge, in pixels. |
| `Offset Y:` | From the baseline to the picture's top edge (negative = above the baseline). |
| `Advance:` | How far the pen moves on after this character. |
| `Image size` / `Outline` / `Atlas rect` / `Outline rect` | Read-only details of its picture. |

## The Preview

Type any text and see it drawn with the font exactly the way the game would: the outline first, then the character. `Preview, scale:` zooms it (1x - 4x) and `Outline` turns the outline on and off. **Characters the font doesn't have are drawn as a red `_`**, which is exactly what the game does, and they're listed above: *"Not in this font (the game draws _): ..."*.

## Adding An Alias

Say a custom card's name has `Ŋ` in it and the game shows `_`.

1. `Add alias...`.
2. `New character:` `Ŋ`, `Draws as:` `N`.
3. Tick `In every size of <face>` to do every size of the font at once.
4. `Add`. It tells you which fonts it added it to.
5. Check the preview, nudge its `Offset` / `Advance` if needed.
6. `Save`.

Use `Check text in every font...` to find which fonts still can't draw your text.

## Sharper Fonts (Bigger Atlases)

You can replace a font's **picture** with a bigger, sharper one without touching the `.fbin`, as long as it's **exactly** a whole number of times bigger (2x, 4x, 8x...). The game places characters using sizes stored as numbers in the `.fbin`, and finds them on the picture by *fraction* of its size, not by pixel. So an atlas 8x bigger draws text the same size, just sharper.

1. Make your sharper version of the PNG, exactly N times the size of the original (e.g. `FONT_ID_CARD_ATKDEF.png` is 37 x 1017, so 8x is 296 x 8136).
2. Put it in `<game>\YGO_2020\fontbin\` with the same name, and make sure `LooseLoading=1` in the [Config Editor](WolfX-‐-Opening-The-Game#the-config-editor) (or see [Game Files & Loading](WolfX-‐-Game-Files-And-Loading)).
3. Start the game.

*It's an override of the game's file, so it goes in `YGO_2020`, not in `Yu-Gi-Oh-Ex`. Very large scales (8x) may look a bit jagged when shrunk back down; 2x - 4x is the safest.*
