In the game's deck editor, when you look at a card there's a **Related cards** panel: "Related to: Blue-Eyes", "Supports Dragon" and so on. This page edits what shows up there.

It's built from two things:

- **Tags** — a reusable rule with a meaning ("Related to: Dark Magician", or "the related card affects ATK <= 1000 monsters"). There are about 1,800 of them.
- **A card's related cards** — a list of other cards, each one with the tag that explains *why* it's related.

Where it's saved:

- **Standard:** the game's tags and the game's cards' lists go into `bin\tagdata.bin` and `bin\taginfo_<lang>.bin`.
- **Additional:** a custom card's related cards go into its `cards.json` entry; new tags, and related cards that are custom or use a new tag, go into `Yu-Gi-Oh-Ex\relatedcards.json`. Both need **Yu-Gi-Oh-MoreCards**.

---

You'll Need

- **WolfX**, with the game open
- **Yu-Gi-Oh-MoreCards**, for anything custom

---

![WolfX -> Related cards](.RES/WolfX_RelatedCards.png)

## The Toolbar

| Control | What it does |
|---|---|
| `Save` | The game's tags and cards into `tagdata.bin` / `taginfo`, new tags and custom cards into `relatedcards.json` (`Ctrl+S`). |
| `Text language:` | Which language the tag texts are shown and edited in. |

The status line counts everything, e.g. *"10028 cards with related cards (1076180 links), 1802 tags, languages EFGIJS"*.

## The Cards Tab

![WolfX -> Related cards -> Cards](.RES/WolfX_RelatedCards_Cards.png)

**Left:** the cards. `Show:` (`Cards with related cards`, `Changed`, `All cards`), `Find:`, `New card...` (give related cards to a card that has none, like a custom card), and the list (`Konami id`, `Card`, `Related`).

**Right:** the picked card's related cards, *"Related to Blue-Eyes White Dragon (4007):"*, with `Konami id`, `Related card`, `Tag` and `Why`.

| Button | What it does |
|---|---|
| `Add related cards...` | Pick the cards, then pick the tag that says why they're related. |
| `Change tag...` | Give the selected related cards a different tag. |
| `Remove` | Remove the selected related cards. |
| `Show tag` | Jump to the selected row's tag on the Tags tab. |

The tag picker has a filter box (*"Filter: tag id, key or text..."*) and shows every tag with its meaning.

## The Tags Tab

![WolfX -> Related cards -> Tags](.RES/WolfX_RelatedCards_Tags.png)

**Left:** every tag (`Id`, `Group`, `Key`, `Text`, `Cards`), `Find:`, plus:

| Button | What it does |
|---|---|
| `New tag` | Adds a tag after the game's. Set it up on the right, then `Apply`. |
| `Duplicate` | A copy of the selected tag. |

**Right:** the picked tag.

| Field | What it means |
|---|---|
| `Group:` | **Name** (`"Related to: ..."`, shows the Text), **Affects** (`{AD}`: the related card affects...), or **Matches** (`{FIND}`: the related card matches...). |
| `Flag1:` | A flag value the game stores with the tag. |
| `Condition 1 - 8` | Up to 8 conditions, each a `Type`, an `Op` and a `Value` (ATK `<=` 1000, ATTR `=` DARK, DECK `=` MAIN...). |
| `Key:` + `From conditions` | The tag's key, like `{AD}ATK:<=1000 DECK:MAIN`. `From conditions` builds it from the conditions above. |
| `Language` / `Text` | The text per language. *Only Name tags show it; the game builds the others from the conditions.* |
| `Apply` / `Revert` | Keep or throw away your edits to this tag. |
| `Cards using it` | Lists which cards' related lists use this tag. |

## Making A Custom Support Card Show Up

Say you've made a custom card that supports Blue-Eyes.

1. On **Cards**, find `Blue-Eyes White Dragon`.
2. `Add related cards...`, pick your custom card.
3. Pick a tag. A Name tag like "Related to: Blue-Eyes White Dragon" is usually right. If there isn't a good one, make it on the **Tags** tab with `New tag`, set the Group to Name, give it a text, `Apply`, and come back.
4. `Save`.

*The Related cards tab on the [Card Manager](WolfX-‐-Card-Manager) is this same Cards editor, showing just the picked card.*

## Things To Know

- `tagdata.bin` is indexed by internal id, so the page needs `CARD_IntID.bin` (see [Card Ids](WolfX-‐-Card-Ids)).
- Old `relatedcards.json` entries for custom cards move into `cards.json` on the next save.
- `relatedcards.json` is deleted when there's nothing left in it.
