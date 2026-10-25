This is where you make your own cards: brand new cards with their own ids, art, text and effects, that the game never shipped with.

This page is **additional content**. Your cards are saved in `Yu-Gi-Oh-Ex\cards.json`, with their art copied next to it, and **Yu-Gi-Oh-MoreCards** adds them to the game when it starts. Nothing in the game's own files is changed. If you haven't read [Opening The Game In WolfX](WolfX-‐-Opening-The-Game) yet, please do: it explains the difference between standard and additional content.

---

You'll Need

- **WolfX**, with the game open
- **Yu-Gi-Oh-MoreCards** turned on (the [Config Editor](WolfX-‐-Opening-The-Game#the-config-editor) or the in-game Plugins menu)
- **Yu-Gi-Oh-Effects** too, if your card does anything (see [Effects](WolfX-‐-Effects))
- An image editing program, for the art (Photoshop, GIMP, Paint.NET...)

---

![WolfX -> New cards](.RES/WolfX_NewCards.png)

## The Layout

It's laid out like the [Card Manager](WolfX-‐-Card-Manager): your cards on the left, the preview at the top right, and the tabs underneath.

### The Card List

`Find:` filters by id or name, and the `Kinds` drop-down hides kinds of card you don't want to see (the same as on the [Card Manager](WolfX-‐-Card-Manager#the-card-list-left)). The list shows `Id`, `Name` and `Kind`, and the line under it tells you how many custom cards are in which `cards.json`.

### The Toolbar

| Button | What it does |
|---|---|
| `Save` | Saves `cards.json` and copies any new art next to it (`Ctrl+S`). |
| `New card` | A new card in the next free id, as a Level 4 LIGHT Warrior Normal Monster called "New Card". |
| `Duplicate` | A copy of the selected card in the next free id, called "... (copy)". It keeps the archetypes, genres, related cards, links and other languages, but **not** the password (that's one card's only). |
| `Delete...` | Deletes the card. *Its art file is left in the folder.* |
| `In Card Manager` | Shows the card on the [Card Manager](WolfX-‐-Card-Manager). |

### The Preview

Drawn exactly the way a game card is drawn, frame, stars, icons and all. Under it: `Konami id 15300   custom card (cards.json)`, the password if it has one, and *"new art, copied when saved"* if you've picked art you haven't saved yet. `⤢` opens it larger.

## Properties

![WolfX -> New cards -> Properties](.RES/WolfX_NewCards_Properties.png)

| Field | What it means |
|---|---|
| `Card id:` | **15300 to 65534**, so room for just over 50,000 cards. `New card` picks the next free one for you. Don't use 14969 - 15234, the game keeps effect data for those. *The game's save only has room for card ids up to 19999; Yu-Gi-Oh-Core keeps who owns the higher ones in your save for you, so you don't need to do anything.* |
| `Kind:` | Every kind the game has (46 of them). **The kind decides the frame**, so an Xyz Effect is drawn as one, and which other fields apply. |
| `Attribute:` / `Type:` | LIGHT, DARK... and Warrior, Dragon... Spells and Traps have neither, the plugin fills those in. |
| `Level:` / `Rank:` / `Link rating:` | The label follows the kind. |
| `ATK:` / `DEF:` | Multiples of 10. The `?` box is the game's unknown value (shows `?`, counts as 0). |
| `Spell / Trap icon:` | Normal, Counter, Field, Equip, Continuous, Quick-Play or Ritual. |
| `Link arrows:` | The 3 x 3 picker, saved as `linkmarkers` (top-left, top, top-right, left, right, bottom-left, bottom, bottom-right). |
| `Pendulum scale:` | One scale per card, as the game does it. Saved as `scale`. |
| `Archetypes:` + `Edit archetypes...` | Any number of archetypes. A **new** archetype gets the next free code from 419 up, and is added to `Archetypes.json`. |
| `Same name as:` | The card whose name this one counts as, **always** or **while an effect says so** (`Pick card...` / `Own name`). If you pick another custom card, the game compares ids, so only cards treated as the same custom card match each other. |
| `Password:` | 8 digits (0 = none). *Enter Password in the Card Shop unlocks it*, see [Page Scripts](WolfX-‐-Page-Scripts) and the Card Store example. |
| `Limitation:` | Forbidden, Limited, Semi-Limited or Unlimited. |
| `Owned from the start:` | How many copies every profile has from the beginning (0 - 3). |

## Text

![WolfX -> New cards -> Text](.RES/WolfX_NewCards_Text.png)

| Field | What it means |
|---|---|
| `Language:` | English is the card's own name and text. Another language left empty shows the English one, so you only need to fill in the ones you translate. |
| Name / text | The card's name and its card text. |
| `Sort as:` | The name the deck editor sorts it under (empty = its name). Yu-Gi-Oh-MoreCards places it among the game's cards by this. |
| `Index letters:` + `From name` | The first 3 letters of the name (Japanese: of its reading, in hiragana). Empty = worked out from the name. Only the Japanese build reads them. |

## Art

![WolfX -> New cards -> Art](.RES/WolfX_NewCards_Art.png)

| Control | What it does |
|---|---|
| `Choose art...` | Pick the card's picture (PNG, JPG or JPEG). It's **copied next to `cards.json` when you save**, not when you pick it. |
| Uncensored picture `Choose...` / `Remove` | An optional second picture, shown when the game runs in Japanese, like the game's own uncensored art. |

The art should be:
* **304 x 304** pixels
* **24 bit** colour
* a **JPG**

Anything else is stretched to fit, and WolfX warns you in red under the picture (and in the status bar), e.g. *"this image is 512 x 512, not 304 x 304 - expect distortion in the game"*. *Without art the game shows a placeholder.*

## Summoning, Genres, Related cards And Links

These four tabs work exactly as they do on the [Card Manager](WolfX-‐-Card-Manager#summoning), except that for a custom card everything goes **into the card's own entry in `cards.json`**:

- **Summoning** — Fusion materials, Ritual Spell / Monsters, Synchro, Xyz and Link materials. See [Card Manager - Summoning](WolfX-‐-Card-Manager#summoning).
- **Genres** — see [Card Genres](WolfX-‐-Card-Genres).
- **Related cards** — see [Related Cards](WolfX-‐-Related-Cards).
- **Links** — see [Card Links](WolfX-‐-Card-Links).

## Saving

`Save` checks every card first and lists *every* problem instead of saving half of them:

- *"ID 15300 is used by more than one card."*
- *"Password 12345678 is used by more than one card: ..."*
- *"... : the ID must be between 15300 and 65534."*
- *"ID 15301: the name is empty."*
- *"... : ATK and DEF must be multiples of 10."*
- *"... : a password has at most 8 digits."*

Fix them, then save again. Fields this page doesn't show (for example the extra fields a YGOPRODeck import brings along) are **kept as they are** when saving, so you never lose data by editing here.

## Making Your First Card

1. Click `New card`.
2. On **Properties**, pick the `Kind:` (say `1: Effect`), the attribute, type, level, ATK and DEF.
3. On **Text**, give it a name and its card text.
4. On **Art**, `Choose art...` and pick a 304 x 304 JPG.
5. If it does something, go to [Effects](WolfX-‐-Effects) and give it an effect.
6. `Save`.
7. **Make it obtainable!** A custom card on its own isn't in any deck, pack or collection. Give it to people with:
   - `Owned from the start:` on Properties, or the [Unlocks](WolfX-‐-Unlocks) page
   - a pack on [New Packs](WolfX-‐-New-Packs)
   - a deck on [Decks](WolfX-‐-Decks)
8. Start the game and find it in the deck editor.

*Tip: Duplicate an existing card to make variants quickly, it keeps everything but the password.*
