The duelists. Everyone you can duel in Free Duel, everyone in the story, their names, bios, portraits, decks and arenas. The game has **240 character slots** and uses 191 of them, so there's room for about 50 of your own.

- **Standard:** every character, the game's and your new ones, goes into `main\chardata_<lang>.bin` (in the patch). Their art goes into the patch too.
- **Additional:** `Yu-Gi-Oh-Ex\characters.json` only remembers **which** characters are new and whether each starts unlocked. **Yu-Gi-Oh-Campaign** reads it and unlocks them in the save.

---

You'll Need

- **WolfX**, with the game open (**and the game closed** when you save, characters go into its files)
- **Yu-Gi-Oh-Campaign**, for new characters to be unlocked, for shared Free Duel decks and for starting LP
- PNG pictures, if you're giving a character new portraits

---

![WolfX -> Characters](.RES/WolfX_Characters.png)

## The Toolbar

| Control | What it does |
|---|---|
| `Save` | The game's characters into `chardata_*.bin`, new characters listed in `characters.json` (`Ctrl+S`). |
| `Language:` | The language names and bios are shown in on the list. |
| `Show:` | `All characters`, `Selectable`, or `Changed / new`. |
| `Find:` | An id, key or part of a name. |
| `New character` | A new character in the next free id. |
| `Duplicate` | A copy of the selected character in the next free id. |
| `Delete...` | Deletes the selected duelist: one you added, or one of the game's (taken out of chardata in the patch). |
| `Menu portrait...` | The character's portrait on the menus and Free Duel (see below). |
| `Story sprite...` | The character's story scene pictures (see below). |

The list shows `Id`, `Name`, `Key (portrait)`, `Series` and `Deck`.

## A Character's Fields

| Field | What it means |
|---|---|
| `Key (portrait "<key>_neutral"):` | The character's key, plain ASCII. **The key ties everything together**: the portrait `<key>_neutral`, the story scene sprites `<key>_<mood>.png`, and story scenes that name them. A new character with an existing character's key borrows their portraits. |
| `Series tab:` | Which Free Duel series tab they're under: `-1: none`, `0: Duel Monsters`, `1: GX`, `2: 5D's`, `3: ZEXAL`, `4: ARC-V`, `5: VRAINS`, then any [new campaign series](WolfX-‐-Campaign-Series). |
| `Deck:` | Their deck (a deck id from [Decks](WolfX-‐-Decks)), -1 for none. Next to it you'll see *"(owned by this character)"*, or a warning. |
| `Selectable (Free Duel opponent, counted in the collection)` | Whether they show up as a Free Duel opponent. |
| `Content pack (sku):` | Which content pack they belong to. `-1: base game` for everyone in the base game. |
| `Arena:` | The arena you duel them in (see [Arenas](WolfX-‐-Arenas)). |
| `Starting LP against them (0 = the game's):` | Give a duelist different starting LP, e.g. 16000 for a boss. Needs **Yu-Gi-Oh-Campaign** (saved in `duelistrules.json`). |
| `Unlocked from start (requires Yu-Gi-Oh-Campaign)` | *(new characters)* Whether they're unlocked straight away. |

Under that is a grid with `Language`, `Name` and `Bio` for every language.

## The Deck Rule (Important!)

**A character only appears in Free Duel when they own their deck.** The deck's `Owner` on the [Decks](WolfX-‐-Decks) page has to be this character. The note next to `Deck:` tells you what's going on:

- *(owned by this character)* — good.
- *"no deck: won't be listed in Free Duel"*
- *"shared deck (requires Yu-Gi-Oh-Campaign; original owner N)"* — they use someone else's deck, which only works with Yu-Gi-Oh-Campaign.
- *"not a deck in deckdata"* — the deck id doesn't exist.

## Portraits

### Menu portrait...

The portrait on the menus and in Free Duel, sprite `<key>_neutral` of `pdui\chars`. Pick a PNG and it's replaced (or added, for a new key) and saved into the patch straight away.

### Story sprite...

The pictures used in story scenes, `pdui\dialog_chars\<key>_<mood>.png`. Pick the `Mood` (neutral, smile, anger, surprise, shy... the moods the game's own duelists have, or type any other name), then `Pick picture...`.

*Both need the character to have a key first, and the game to be closed.*

## Making A New Opponent

1. `New character`. WolfX says *"Character N added. Its key picks the portrait (an existing character's key borrows theirs). For Free Duel it needs a deck it owns."*
2. Give them a `Key`, e.g. `myduelist`.
3. Fill in their name and bio in the grid (English at least).
4. Pick a `Series tab:` and an `Arena:`, and tick `Selectable` and `Unlocked from start`.
5. `Menu portrait...` and pick their portrait PNG. Do `Story sprite...` too if they'll be in story scenes.
6. Go to [Decks](WolfX-‐-Decks), make them a deck and set its `Owner` to your new character. Come back and set `Deck:` to it.
7. `Save` on both pages, then start the game and look in Free Duel.

## Deleting A Character

`Delete...` asks first, and tells you what else will be affected:

- Decks that name them as owner stay, but owned by nobody (set a new owner on Decks).
- Story duels that use them will show an empty character until you change them on the [Story Editor](WolfX-‐-Story-Editor).
- A game character is taken out of chardata in the patch; the original stays in `YGO_2020.dat`.
