The Effect Library is about 1,170 of the game's own cards with their effects written out in EffectScript, plus any entries of your own. It's there to **learn the language from cards you already know**, to keep scripts you use over and over, and to start a new effect from one that already works.

Nothing here reaches the game on its own. The library is a tool for writing effects: you use an entry on a card on the [Effects](WolfX-‐-Effects) page.

---

You'll Need

- **WolfX**, with the game open (it reads the cards' genres from the game data to group them)
- The **Edge WebView2 Runtime** for the Blocks tab (Windows 10 and 11 already have it)

---

![WolfX -> Effect library](.RES/WolfX_EffectLibrary.png)

## The Layout

### The Tree (left)

The entries are grouped two ways:

- **What it does** — by the game's own effect categories (its genres, like Help Draw or Search Deck). A card with several genres is under each one.
- **Script action** — by what the script does first: search, revive, draw, `as (clone)` and so on.
- **Continuous locks** — Jinzo, Spell Canceller, Skill Drain and friends.

Each group shows how many entries it has, e.g. `Search Deck (120)`.

Marks on the entries:

| Mark | Means |
|---|---|
| **~** | The card does **more** than the script says. A note under the script lists what's missing (e.g. *"must have the same name"*, *"ATK <= 1500"*). |
| **✎** | A game entry you've changed. |
| **★** | An entry of your own. |

### The Filters

| Control | What it does |
|---|---|
| `Filter: name, text or script` | Searches names, card text and the scripts themselves. |
| `Only cards that are exactly this effect` | Hides the **~** ones, so everything left is the whole card. |
| `Spells and Traps only` | Hides monsters. |
| `Only mine and edited ones` | Just your **★** and **✎** entries. |

### The Editor (right)

The same **Blocks (drag and drop)** and **Script** tabs as the [Effects](WolfX-‐-Effects) page, with the card's text above them and a line like *"game card 4844, Spell"*.

![WolfX -> Effect library -> Script](.RES/WolfX_EffectLibrary_Script.png)

| Button | What it does |
|---|---|
| `Save to my library` | Keeps your changes and entries (`Ctrl+S`). |
| `New entry` | An entry of your own, starting from the script that was showing. Name it, write it, save it. |
| `Revert` | *(a game entry)* Puts the generated script back. |
| `Delete` | *(your entry)* Removes it, after asking. |
| `Check` | Compiles it and tells you whether the game can run it: *"OK: the game can run this script."* or *"Not runnable yet: ..."*. |
| `Use on the Effects page` | Puts the script into the editor for the card picked on the Effects page. |
| `Copy script` | Copies it to the clipboard. |

## Where It's Saved

Only **your** stuff is saved, to `%APPDATA%\WolfX\effect_library.json`, the path is shown at the top of the page. The shipped library (`effect_reference.json`, next to WolfX) is never written, which is why `Revert` always works.

*If WolfX says `effect_reference.json is missing`, your WolfX folder is incomplete, grab a fresh copy.*

## Using A Card As A Starting Point

1. On [Effects](WolfX-‐-Effects), pick the custom card you want to give an effect.
2. Come here and find a card that does roughly what you want, e.g. type `Sangan`.
3. Read the script (and the note if it has a **~**). Look at the Blocks tab if that's easier.
4. Change it if you want, then `Check`.
5. `Use on the Effects page`. WolfX switches to Effects with the script in the editor, *"Template inserted for ... Adjust it, then Compile"*.
6. `Compile` there and save.
