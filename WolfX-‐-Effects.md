This is where cards get their effects. You can write an effect as **EffectScript** (a small language made for this) or build it from **drag and drop blocks**. The two are always the same effect, just shown two ways: change one and the other follows.

There are two kinds of card you can give effects to:

- **New cards** (your custom cards) — the effect is saved with the card in `Yu-Gi-Oh-Ex\cards.json`.
- **Game cards** — you can **override** a game card's own effect with your own. That's saved in `Yu-Gi-Oh-Ex\effects.json`.

Both need **Yu-Gi-Oh-Effects** (and custom cards also need **Yu-Gi-Oh-MoreCards**).

---

You'll Need

- **WolfX**, with the game open
- **Yu-Gi-Oh-Effects** and **Yu-Gi-Oh-MoreCards** turned on
- Some custom cards made on [New cards](WolfX-‐-New-Cards), or a game card you want to change
- *For the Blocks tab:* the **Edge WebView2 Runtime**. Windows 10 and 11 already have it. If the Blocks tab shows a "needs WebView2" note, install it from Microsoft.

---

![WolfX -> Effects](.RES/WolfX_Effects.png)

## How Effects Work (The Short Version)

It's worth knowing this before you start, because it explains why some things can't be done (yet).

The game doesn't run scripts. Instead, every action you write **borrows a game card that already does that action and changes its numbers**. `draw(2)` borrows Pot of Greed, `search(deck, ...)` borrows Reinforcement of the Army, `revive(...)` borrows Monster Reborn and so on. If no game card does what you want, you'll get an error like *"there is no game card to borrow"* instead of a card that silently does half of it.

`as("Card name")` goes one step further: your card plays **as** that game card in a duel, so absolutely everything the game knows about that card applies.

## The Layout

### The Card List (left)

| Control | What it does |
|---|---|
| Show box | `Show: new cards (cards.json)`, `Show: game cards (override their effect)` or `Show: game cards I changed`. If you have no custom cards it starts on the game's cards. |
| `Filter: name, id or text` | Filters the list. |
| The list | Every card, with a **tick box** each. The ticks are what the bulk buttons work on. |
| `Check all shown` | Ticks every card the filter shows. |
| `Clear all checks` | Unticks everything. |

### The Editor (right)

Two tabs, **Blocks (drag and drop)** and **Script**, then a row of buttons, then the compiled result.

| Button | What it does |
|---|---|
| `Compile` | Compiles the script and shows the result underneath. **Always compile before saving**, an uncompiled script isn't what the game runs. |
| `Attach from card text...` | Reads card text and writes scripts for you (see below). |
| `Apply script to all checked` | Gives the script in the editor to every ticked card (the button counts them: *"Apply script to 10 checked"*). |
| `Lock...` | A continuous lock, like Jinzo or Skill Drain (see below). |
| `Use the game's effect` | *(game cards only)* Throws away your override, so the card plays its own effect again. |

Under the buttons, **"Compiled (the card's "effectClone" the game reads - read only)"** shows exactly what the game will get. You can't edit it, it's there so you can see what happened.

## The Blocks Tab

![WolfX -> Effects -> Blocks](.RES/WolfX_Effects_Blocks.png)

Drag blocks from the categories on the left onto the workspace.

| Category | What's in it |
|---|---|
| **Effect** | The hat blocks, one per effect, headed by *when* it happens: "Activate (a Spell / Trap, or a cost that says where it is used)", "When this card is [Summoned]...", "When [this card is flipped / destroyed by battle / sent to the GY]...", "During [your Standby Phase / the End Phase]", "You can (ignition)". Also "Act exactly like the game card..." (`as`). |
| **While face-up** | Continuous effects, like the Lock block. |
| **Only if** | Conditions: you control no monsters, you control (cards). |
| **Cost** | Discard N, pay N LP, Tribute N, detach N, banish / discard / Tribute this card. |
| **Actions** | Draw, gain LP, burn, search, send to GY, revive, Special Summon (hand / Deck / GY / this card), destroy, banish, return to hand, add to hand from GY / banished, gain ATK, equip. |
| **Which cards** | What a search or destroy picks: kind plus conditions (Type, Attribute, Level / ATK comparisons, archetype, card id, or a raw condition). |

Every hat block has the same slots:

- **name** (shown when the player chooses) — the effect's name, for the game's "choose an effect" prompt when a card has several.
- **only if** — a condition.
- **cost** — what you pay.
- **do** — the actions, run top to bottom.
- **only once per turn** — tick it for "You can only use this effect once per turn".

**Several effects = several hat blocks**, read top to bottom. The zoom buttons and the bin are on the right of the workspace.

*If a script uses something the blocks can't show yet (or has an error), the blocks are locked with a note so they never overwrite it. Use the Script tab for that card.*

## The Script Tab

![WolfX -> Effects -> Script](.RES/WolfX_Effects_Script.png)

A proper code editor: colours, line numbers, **Ctrl+Space** for what can come next at the cursor (triggers after `on`, races after `race =`, archetype names after `archetype =`...), and a red squiggle where the error is.

### Some Examples

```
draw(2);                                                   // Pot of Greed
search(deck, monster where race = Dragon and level <= 4);  // search a Level 4 or lower Dragon
revive(grave, monster where attribute = Dark);             // Monster Reborn, DARK only
destroy(all, opponent, monster where level >= 7);          // destroy all their Level 7+ monsters
draw(1) then search(deck, monster where race = Zombie);    // draw / LP steps first, then one action
```

Monster effects start with `on <trigger>:`

```
on sent_to_grave: search(deck, monster where atk <= 1500);   // Sangan
on flip: burn(500);
on special_summoned(from grave): draw(1);
```

Costs and conditions:

```
cost discard_self: search(deck, monster where race = Warrior);   // "You can discard this card; ..."
cost pay_lp(1000): special_summon(self_grave);                   // "pay 1000 LP; Special Summon this card"
if no_monsters: special_summon(self);                            // "If you control no monsters: ..."
```

Playing as a game card:

```
as("Axe of Despair") with atk 700;
```

The full language is in `docs\EffectLanguage.md` in the repo.

*Some triggers compile but haven't been confirmed in a real duel yet (flip, destroyed by battle, sent to the GY...). Test your card before you rely on it.*

## Locks

`Lock...` opens a small dialog for a continuous lock: while the card is face-up and not negated, the chosen cards can't be activated and are negated on the field. For example:

| Script | Like |
|---|---|
| `lock(trap);` | Jinzo |
| `lock(spell);` | Spell Canceller |
| `lock(monster, spelltrap_zone);` | Skill Drain |
| `lock(trap, opponent);` | only the opponent's Traps |

A card has **one** lock. For a new card (or an overridden game card) the lock is just the `lock(...)` line of its script, so the dialog, the script and the blocks always agree.

## Overriding A Game Card's Effect

1. Set the Show box to `Show: game cards (override their effect)`.
2. Pick the card. If the [Effect Library](WolfX-‐-Effect-Library) can read its effect, you'll see it as a script to start from (*"The game's own effect, as the Effect library reads it. Edit it and Compile to override it in the game."*).
3. Change it, `Compile`. The note changes to *"Overridden: the game plays this instead of the card's own effect"*.
4. Save (`File -> Save all`).

`Use the game's effect` undoes it. An override with an empty script means the card does **nothing** in duels, and WolfX asks before doing that.

## Attach From Card Text

`Attach from card text...` reads card text and writes scripts for every effect the game can run: triggers, conditions, costs and actions. If cards are ticked only those are looked at, otherwise all of them, and **cards that already have a script are left alone**. Fusion Monsters without a recipe also get one from their material line.

When it's done it tells you what it did, e.g. *"Attached 120 effect(s) to 95 of 300 card(s) (20 with text not run); 12 fusion recipe(s)."*. Text it couldn't turn into a script is kept on the card in `effectNotImplemented`, and details it had to drop in `effectLooser`, so **always check what it did**.

## Making Pot Of Greed (Your First Effect)

1. Make a Spell on [New cards](WolfX-‐-New-Cards) and save it.
2. Pick it here.
3. On **Blocks**, drag an **Activate** hat onto the workspace, then from **Actions** drag **draw** into its `do` slot and set it to 2.
4. Switch to **Script**: it now says `draw(2);`.
5. `Compile`. You should see *"Compiled OK. Saved with the rest of the cards when you use Save All."*.
6. `File -> Save all`.

## Giving Lots Of Cards The Same Effect

1. Write the script once.
2. Tick the cards (or filter and use `Check all shown`).
3. `Apply script to all checked`. It compiles once and asks *"Give this script to 10 cards?"*.
4. Save.

---

*Starting from a card that already exists is the quickest way to learn: see the [Effect Library](WolfX-‐-Effect-Library).*
