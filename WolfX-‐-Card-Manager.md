The Card Manager is where you'll probably spend most of your time. Every card the game has is in here — all 10,165 of them — plus any custom cards you've made on [New cards](WolfX-‐-New-Cards), with a preview of the card drawn the same way the game draws it.

This page edits **standard content**, that is, things the game already has. When you save, your changes go back into the game's own files (`bin\CARD_*`), inside WolfX's patch archive `YGO_2020-Ex.dat`. Your `YGO_2020.dat` is **never** written to. If you want to undo everything, use `File -> Remove WolfX's patch`. There is more on how that works in [Opening The Game In WolfX](WolfX-‐-Opening-The-Game).

---

You'll Need

- **WolfX** (latest [Release](https://github.com/Arefu/Yu-Gi-Oh-Ex/releases), or the `Binaries\Debug\Tools` build)
- The game opened in WolfX (`File -> Open YGO_2020.dat...`)
- **Yu-Gi-Oh-Core** to load the patch when the game starts (it's always on)
- *Optionally*, **Yu-Gi-Oh-Effects** if you change a card's summoning requirements (the Summoning tab)

---

![WolfX -> Card Manager](.RES/WolfX_CardManager.png)

## The Layout

The page is split into three parts.

### The Card List (left)

| Control | What it does |
|---|---|
| `Find:` | Type a **Konami id** (`4007`) or part of a name (`blue-eyes`). The list filters as you type. |
| Show box | `All cards`, `Game cards`, `Custom cards` or `Changed`. `Changed` is the quick way to see everything you've edited before you save. |
| `Kinds` | Every kind of card in the list (Normal, Effect, Fusion, Synchro, Spell, Trap, Token...), each ticked. Untick one to hide those cards, e.g. untick Tokens to get them out of your way. It only changes what this list shows, nothing is saved. When something is hidden it says so, e.g. `Kinds (2 hidden)`, and `Show all` brings them back. |
| The list | `Id`, `Name` and `Kind`. Custom cards are listed after the game's. |

The line under the list tells you how many game cards and custom cards are loaded, and which languages the card text was found in (`E F G I J R S`).

*The ids in this list are Konami ids, not the internal ids the game's files use. If you're not sure what the difference is, read [Card Ids](WolfX-‐-Card-Ids).*

### The Preview (top right)

The card is drawn the way the game draws it: the game's own frames, fonts and icons, the name, attribute, level / rank stars, the Spell / Trap icon, type line, the card text (in the biggest of the game's text sizes that still fits), the Pendulum box and scale, ATK / DEF or LINK-n, and the Link arrows. Anything you change, including art you haven't saved yet, shows on the preview straight away.

Next to the card is a summary: the name, the type line (`[Dragon / Normal]  Level 8  LIGHT`), ATK / DEF, the card's text, and a line like:

> Konami id 4007   internal id 101   password 89631139   name order 1234 of 10165

* **name order** is where the card sits when the deck editor sorts by name, in the language picked on the Text tab. If a rename has put it in the wrong place you'll see *"(out of place after a rename: rebuild it on Name sort)"*. Go to [Name Sort](WolfX-‐-Name-Sort) and rebuild.
* **changed, not saved** shows when the card has edits waiting for Save.

The small `⤢` button (top right of the card, double-click works too) opens the preview in its own larger window. It keeps updating while you edit, and `Esc` or closing it puts it back.

### The Toolbar and Tabs (bottom right)

| Button | What it does |
|---|---|
| `Save` | Saves this page (`Ctrl+S`). Game cards go into the game's files, your art into the art `.zib` files, and summoning changes into `summoning.json`. |
| `New custom card...` | Takes you to [New cards](WolfX-‐-New-Cards) with a fresh card. |
| `Delete card...` | Deletes the selected **game** card. Read [Deleting A Game Card](#deleting-a-game-card) before you touch this. |

Then the tabs: **Properties**, **Text**, **Art**, **Summoning**, **Genres**, **Related cards** and **Links**. Each one is covered below.

---

## Properties

![WolfX -> Card Manager -> Properties](.RES/WolfX_CardManager_Properties.png)

| Field | What it means |
|---|---|
| `Kind:` | The card kind, shown as `13: Spell`, `1: Normal` and so on. **The kind decides the frame**, and which of the other fields apply: the ones that don't apply to that kind are greyed out. |
| `Attribute:` | LIGHT, DARK, EARTH... (`0: (none)` for Spells and Traps). |
| `Type:` | The monster type (Dragon, Warrior...). |
| `Level:` / `Rank:` / `Link rating:` | The label follows the kind: an Xyz shows **Rank**, a Link shows **Link rating**. |
| `ATK:` / `DEF:` | Kept in steps of 10. The `?` box next to each is the game's "unknown" value (it shows as `?` and counts as 0). A Link monster has no DEF. |
| `Spell / Trap icon:` | Normal, Counter, Field, Equip, Continuous, Quick-Play or Ritual. Only for Spells and Traps. |
| `Link arrows:` | A 3 x 3 picker around the word LINK. Tick the arrows the card points to. A Link monster's DEF *is* its arrows, which is why it has no DEF. If the number of arrows doesn't match the Link rating you'll get a note like *"3 arrows - Link 2 cards normally have 2"*. |
| `Pendulum scale:` | The game only has **one** scale per card (both sides of the card show the same number). |
| `Password:` | The 8 digits printed on the card, used by the in-game password machine. |
| `Archetypes:` + `Edit archetypes...` | The archetypes the card belongs to. A card can be in as many as you like. |
| `Same name as:` | The card whose name this one counts as. Pick it with `Pick card...`, or `Own name` to clear it. The mode beside it is either **always** (the card *is* that card for every name check, like Harpie Lady 1 counting as Harpie Lady) or **while an effect says so** (Cyber Dragon Zwei style). |

Here's a Link monster, so you can see the arrows picker, the greyed-out DEF and the rating:

![WolfX -> Card Manager -> Link Arrows](.RES/WolfX_CardManager_LinkArrows.png)

*A few things worth knowing:*
- *Changing the kind changes the frame and which fields apply. Don't panic when fields grey out, that's expected.*
- *A card can't be "the same name as" itself, and the game doesn't follow chains: if A counts as B and B counts as C, A still only counts as B.*
- *"While an effect says so" may not change anything in game yet: the code that reads it hasn't been found.*

These save into `bin\CARD_Prop.bin` (stats), `bin\CARD_Pass.bin` (password), `bin\CARD_Named.bin` (archetypes) and `bin\CARD_Same.bin` (same name).

## Text

![WolfX -> Card Manager -> Text](.RES/WolfX_CardManager_Text.png)

| Field | What it means |
|---|---|
| `Language:` | Which language you're editing. The game has `E` English, `F` French, `G` German, `I` Italian, `J` Japanese, `S` Spanish, and `R`, which **isn't Russian**: it's the Japanese reading (ruby) text. The preview follows this language. |
| `Name:` | The card's name. |
| `Text:` | The card's text. For a Pendulum monster this is the monster text, then a line `[Pendulum Effect]`, then the pendulum effect. The preview splits it into the two boxes the same way the game does. |
| `Index letters:` + `From name` | The first three letters of the name (Japanese: of its reading, in hiragana). `From name` fills them in for you, and a rename updates them automatically. **Only the Japanese build of the game reads these**, so most people can ignore them. |

Saves into `bin\CARD_Name_<lang>.bin`, `CARD_Desc_<lang>.bin` and `CARD_Indx_<lang>.bin`.

*If you rename cards, the deck editor's A-Z order goes out of date. Rebuild it on [Name Sort](WolfX-‐-Name-Sort) when you're done.*

## Art

![WolfX -> Card Manager -> Art](.RES/WolfX_CardManager_Art.png)

You don't need to extract or repack anything to change card art any more, it's all done here.

A card has a **censored** picture (`2020.full.illust_j.jpg.zib`, what the game normally shows) and *some* cards also have an **uncensored** one (`2020.full.illust_a.jpg.zib`). Each is changed on its own, and each has the same buttons:

| Button | What it does |
|---|---|
| `Choose...` | Pick a picture (PNG, JPG, JPEG or BMP). |
| `Paste` | Use the picture on your clipboard. |
| `Export...` | Save the card's current picture as a JPEG. |
| `Use the game's` | Puts the game's own picture back. If you saved a new picture before, the game's comes back next time you save. |
| `Take it out` | (uncensored only) Removes an uncensored picture you added, so the game shows the censored one. |
| `Add an uncensored picture...` | Gives a card that doesn't have one an uncensored picture. |

You can also just **drag and drop** a picture onto it.

Whatever you give it is made square (it takes the middle), sized to **304 x 304** and saved as a JPEG, just like the game's own. The line under the picture tells you what state it's in: *"The game's own picture."*, *"New picture: written into the .zib when you save (Ctrl+S)."* or *"Changed, saved in ..."*.

*The censored `.zib` is about 600 MB, so saving card art takes a few seconds. That's normal.*

### How To Change A Card's Art

1. Find the card, e.g. type `Pot of Greed` in `Find:`.
2. Click the **Art** tab.
3. Click `Choose...` (or drop the picture on it) and pick your image.
4. Check the preview at the top: it shows the new art straight away.
5. Press `Save`. The status bar will say something like *"Saved 1 card picture into YGO_2020-Ex.dat"*.
6. Start the game and have a look.

## Summoning

![WolfX -> Card Manager -> Summoning](.RES/WolfX_CardManager_Summoning.png)

What a card needs to be summoned. This is the same editor as on [New cards](WolfX-‐-New-Cards), and it only shows something for **Fusion, Ritual, Synchro, Xyz and Link Monsters, and Ritual Spells** (a Spell with the Ritual icon). For anything else it says so.

Changing a game card's requirements saves to `Yu-Gi-Oh-Ex\summoning.json`, which **Yu-Gi-Oh-Effects** applies. `Use the game's` throws your change away and goes back to the game's own requirements.

### Fusion

*"Fusion Materials (2 to 5, each is one card)"*. Polymerization (and every other Fusion card) needs these. A material is either a card or a condition, like "1 Dragon monster", "1 LIGHT Warrior monster" or "1 non-Tuner".

| Button | What it does |
|---|---|
| `Add cards...` | Add named cards as materials. |
| `Add condition...` | Add a condition ("1 Dragon monster"). |
| `Edit...` | Change the selected material. |
| `Duplicate` | Copy the selected material. |
| `Remove` | Remove it. |
| `Move up` / `Move down` | Reorder. |
| `Read card text` | Reads the card's material line and fills the list in for you. If it can't read the line it tells you why. |

*A Fusion needs 2 to 5 materials. With fewer or more the game ignores the recipe, and you'll get a red `!` warning.*

### Ritual

- On a **Ritual Monster**: `Choose Ritual Spell...` picks the one Ritual Spell that summons it (with Tributes whose Levels add up to its Level). `Generic spells only` means only generic ones like Advanced Ritual Art can summon it.
- On a **Ritual Spell**: `Add monsters...` and `Remove` list the Ritual Monsters it summons. A monster only has *one* Ritual Spell, so picking it here takes it away from its old spell. `Use Black Luster Ritual's effect` gives your spell that card's effect.

### Synchro

![WolfX -> Card Manager -> Summoning (Synchro)](.RES/WolfX_CardManager_Summoning_Synchro.png)

`Tuners:` is **how many** Tuners (1 or 2) and what they have to be, and `non-Tuners:` is what the rest have to be (each can be any monster, a Type, an Attribute, an archetype, a kind, or one named card). With 2 Tuners, *both* have to meet the Tuner condition, like the game's own 2-Tuner Synchros. `Materials in all (the Tuners + the non-Tuners):` is the total, with an "exactly" option so no more non-Tuners can be used. `Read card text` fills it from the text (it understands "2 Tuners + ..." too), and `Use the generic rule` goes back to the game's normal rule (1 Tuner + 1 or more non-Tuners, or 2 Tuners for the cards that need two). A line underneath reads it back to you in plain English, e.g. *"Reads: 1 Tuner + 1 or more non-Tuner monsters"*.

### Xyz

`Each material:` (optionally all of one Type, Attribute, archetype, kind or one named card) and `Materials:` (how many). The materials are always monsters of the card's **Rank** as their Level. Without anything set, the game's generic rule applies (2 materials).

### Link

Konami puts things like "2+ Effect Monsters" or "except Tokens" in the first slot and "1 Normal Monster" / "2 Spellcaster monsters" in the second, and the game tests **both** on every material. The third, `Including at least one:`, only has to be true for one material ("including a Link Monster"). How *many* materials is the Link Rating's business. `Any monsters` clears it.

Each material box has the same picker: `Game rule`, `Any monster`, `Type`, `Attribute`, `Archetype`, `Kind`, `Level` (Link only) or `Card` (with `Pick card...`).

*The `Archetype` lists on Synchro, Xyz and Link include **your own archetypes** too (the ones you made with `Edit archetypes...`, 419 and up), not just the game's. **Yu-Gi-Oh-Effects** makes the game's checks understand them.*

## Genres, Related cards and Links

These three tabs are the [Card Genres](WolfX-‐-Card-Genres), [Related Cards](WolfX-‐-Related-Cards) and [Card Links](WolfX-‐-Card-Links) pages themselves, just showing the card you've picked. Edit here or on their own page, it's the same thing. They save by their own pages' rules, so read those guides for the details.

![WolfX -> Card Manager -> Genres](.RES/WolfX_CardManager_Genres.png)

---

## Deleting A Game Card

`Delete card...` takes a **game** card out of the game. It does this by pointing its id at internal id 0 in `bin\CARD_IntID.bin` (in the patch), which the game treats as "no such card". The card leaves the deck editor, the shop and the packs, and can't be drawn.

**Be careful.** Decks, packs, the starting collection and saves that still use the card can break, and the game may crash where it expects the card to be. This is at your own risk. If you change your mind, set its internal id back on the [Card Ids](WolfX-‐-Card-Ids) page.

*Custom cards are deleted on the [New cards](WolfX-‐-New-Cards) page, not here.*

## Custom Cards In The Card Manager

Custom cards show in the list too, but their stats, text and art live in `cards.json` and are edited on [New cards](WolfX-‐-New-Cards). The Properties, Text and Art tabs say so and give you an `Edit on New cards` button. Their Summoning, Genres, Related cards and Links tabs work here as normal, and save into the card's own `cards.json` entry.

## Saving

`Save` (or `Ctrl+S`, or `File -> Save all` / `Ctrl+Shift+S`) writes only the files that actually changed. The status bar says what went where, e.g. *"Saved 2 files into YGO_2020-Ex.dat; 1 card picture into ..."*.

- **The game must be closed** when you save. It keeps the patch file open.
- **Restart the game** to see your changes. Nothing is live-reloaded.
- If a linked tab couldn't save, you'll get *"Not fully saved: ..."* and your edits are kept so you can try again.

## Example: Rebalancing A Card

Say you want Blue-Eyes White Dragon to have 3500 ATK.

1. Type `Blue-Eyes White Dragon` (or `4007`) in `Find:` and click it.
2. On **Properties**, set `ATK:` to `3500`. The preview updates straight away.
3. Switch the Show box to `Changed` to double check what you've edited.
4. `Save`.
5. Start the game and check the card in the deck editor.

To undo it later, set it back and save again, or use `File -> Remove WolfX's patch` to undo *every* standard change at once.
