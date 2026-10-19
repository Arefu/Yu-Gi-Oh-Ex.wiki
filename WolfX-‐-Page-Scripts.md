**BOB** is a small language for making your own pages in the game: menus, buttons, settings, and real game widgets like the card grid, the card details panel or a deck picker. Pages can also *do* things: charge DP, give cards, unlock things, show messages, open other pages. The whole Card Store is written in BOB, no C++ involved.

This page is the BOB editor. You write the script on the left, and on the right you see exactly what **Yu-Gi-Oh-RIX** will get.

This page is **additional content**. Saving writes:

- `Yu-Gi-Oh-Ex\pages\<name>.bob` — your script,
- `Yu-Gi-Oh-Ex\pages\<name>.json` — the page file RIX runs,
- `Yu-Gi-Oh-Ex\menus\bob-<name>.json` — only if your script puts a button on a game menu.

---

You'll Need

- **WolfX**, with the game open
- **Yu-Gi-Oh-RIX**

---

![WolfX -> Page scripts](.RES/WolfX_PageScripts.png)

## The Layout

| Control | What it does |
|---|---|
| `Page:` | Every page in `Yu-Gi-Oh-Ex\pages`. A page file with no script (made by the [Pages](WolfX-‐-Pages) designer, or by hand) **opens as a script made from it**, and saving writes the script beside it. |
| `New...` | A new page. You give it a name (letters, digits, `.`, `_`, `-`), and it starts with an example script. |
| `Save` | Compiles and saves (`Ctrl+S`). **If the script has an error nothing is saved.** |
| `Delete` | Deletes the script, its page file and its menu file, after asking. |
| `Reference` | A quick reference of everything BOB can say. |

The editor colours the script and puts a red squiggle under any error, and the line at the bottom tells you whether it compiles: *"card-store-password: compiles (4 widgets)."*. **"What RIX gets"** on the right updates as you type.

## Your First Page

`New...` gives you this to start from:

```
header "My Page";
button on main "My Page" "Opens my page." -> page("my-page");

menu choices at 160, 200 size 660, 500 {
    button "Buy a Blue-Eyes" "1,000 DP for one copy." -> take_dp(1000) -> { give_card(4007); message("Bought!"); } else message("Not enough DP.");
    choice "Difficulty" ["Easy", "Normal", "Hard"] bind var:difficulty default "Normal";
    toggle "Show extra text" bind var:extra;
    button "Back" -> back;
}

text "You have {game:dp} DP. Difficulty: {var:difficulty}" at 1000, 220 width 760 textSize 26;
text "The extra text." at 1000, 300 width 760 if var:extra;
```

What each bit does:

- `header` — the title at the top of the page.
- `button on main ...` — puts a **"My Page"** button on the game's main menu that opens this page.
- `menu ... { }` — a menu (the same button list as the game's Help & Options) at x 160, y 200, 660 wide and 500 tall. Inside it:
  - a **button** that takes 1,000 DP, and if you had it gives you a Blue-Eyes and says "Bought!", otherwise "Not enough DP.";
  - a **choice** that cycles Easy / Normal / Hard, stored in `var:difficulty`;
  - a **toggle** (Off / On) stored in `var:extra`;
  - a **Back** button.
- `text ...` — text with live values in it, `{game:dp}` is your DP. The second one only shows `if var:extra` is on.

`Save`, restart the game, and your button is on the main menu.

## The Reference

### Page lines

```
header "Title";
button on main "Label" "help" -> action;       (a button on a game menu)
edit cardShop -> page("my-page");               (changes one of the game's main menu buttons)
use "other-page";                               (use another page's values)
value name = "text {var:x}";                    (read as {value:name}, value:name, or by name inside {= ...})
```

### Widgets

`menu`, `text`, `image`, `slider`, `digits`, `card` (card details), `cards` (the deck editor's card grid), `box` (a box of cards from a list of ids), `decks`, `deck`, `series`, `characters`, `user` (the player's name, avatar and DP), `related`.

Fields go after the widget: `at x, y`, `size w, h`, `bind var:x`, `default v`, `if <condition>`, `-> action`, `onchange action`, and **any other field as `name value`** (`textSize 26`, `align left`, `colour "#FFFFFFFF"`, `cols 4`, `rows 2`...).

Inside a menu: `button "A" "help" -> ...;`, `choice "B" ["x", "y"] bind var:b;`, `toggle "C" bind var:c;`, and `rows "plugin.list";` (a plugin fills the menu).

### Actions

| Action | Does |
|---|---|
| `page("name")`, `back`, `goto(deckEditor)`, `quit` | Navigate. |
| `video("intro")` | Plays a video (needs Yu-Gi-Oh-Media). |
| `call("plugin.action")` | Runs an action a plugin registered. |
| `set(var:x, "text")`, `toggle(var:x)`, `add(var:x, 1)` | Change a variable. |
| `message("..")`, `confirm("..") -> action` | Message box, Yes / No box. |
| `if <condition> -> action else action` | Branch. |
| `popup "Title" { button ... }` | A small popup menu. |
| `show_card(4007)`, `reset_filter`, `sound(39)` | Card details, reset the card grid's filter, play a sound. |
| `give_dp(500)`, `take_dp(500) -> action else action` | DP. |
| `give_card(4007, 1)`, `take_card(4007) -> .. else ..` | Cards. |
| `unlock(card_shop)`, `lock(..)`, `unlock_character(12)` | Unlocks (card_shop, battle_packs, duelist_challenge). |
| `{ a; b; c; }` | Runs several in order. |

### Conditions

`var:x`, `not var:x`, `var:x = "v"`, `var:x != "v"`, `game:dp >= 1000`, `game:dp < 1000`, joined with `and`.

### Values In Text

`{var:x}`, `{config:Section/Key}`, `{game:dp}`, `{game:owned.4007}`, `{game:cardname.4007}`, `{game:unlocked.card_shop}`, `{game:character.12}`, `{game:language}`.

Card values: `{game:atk.ID}` and `def`, `level`, `kind`, `spell`, `trap`, `monster`, `link`, `known`, `rare`, `rarity`, plus `{game:median.VALUE.rare}`. `{name|fallback}` gives a fallback when a value is empty.

Maths: `{= clamp(round(ATK * 1.8 / 5), 100, 999999)}`, with `if(test, a, b)`, `min`, `max`, `round`, `floor`, `ceil`, `abs`, `exp`, `log`, `sqrt`, and `<`, `<=`, `==`, `!=`, `and`, `or`, `not`.

The full reference is `docs\PageScript.md` in the repo, and the Card Store example is in `docs\examples\card-store`.

## Things To Know

- Menu buttons (`button on main`, `edit`) show after the game **restarts**.
- A script with an error is never saved, so you can't break a working page by saving a half-written one.
- BOB is also built with **BAB** (Build-a-Block) blocks in places; it's the same language either way.
