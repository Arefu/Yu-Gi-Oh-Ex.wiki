This page is the ban list: which cards are **Forbidden**, **Limited** and **Semi-Limited**. It edits the game's own list, `bin\pd_limits.bin`, and can also save lists for **multiplayer** lobbies.

*This is one of the older pages, so it looks a bit different from the newer ones. That's expected.*

---

You'll Need

- **WolfX**, with the game open
- **Yu-Gi-Oh-MP**, only if you want custom ban lists in multiplayer lobbies

---

![WolfX -> Forbidden & Limited](.RES/WolfX_ForbiddenLimited.png)

## The Layout

### Limited/Forbidden Information

How many cards are on each list right now: `Forbidden:`, `Limited:` and `Semi Limited:`.

### Limiter File Handler

| Control | What it does |
|---|---|
| `Reload` | Reads `pd_limits.bin` from the game data again (throws away unsaved changes). |
| `Save` | Writes the list into the game data (the patch). |
| `Load Pictures` | Shows card art in the lists. *Slower.* |
| `Use Card IDs` | Shows Konami ids instead of names. |

### Limiter Tools

| Button | What it does |
|---|---|
| `Add` | Add cards to the list on the open tab. |
| `Remove` | Remove the selected cards (pick some first). |
| `Replace` | Swap the selected card for another. |

### MP Ban List

| Button | What it does |
|---|---|
| `Save as...` | Saves the list you're looking at to `Yu-Gi-Oh-Ex\banlists\<name>.json`. The **Yu-Gi-Oh-MP** plugin lists it in its ban list picker when you host a casual match (`Create Match -> More Options -> Ban list`), next to the 82 TCG and 88 OCG lists it ships with. |
| `Open...` | Opens one of those lists. *Pressing `Save` afterwards writes it as the game's own list.* |

### The Tabs

**Forbidden**, **Semi-Limited** and **Limited**, each one a grid of the cards on that list. Anything not on a list is **Unlimited**.

![WolfX -> Forbidden & Limited -> Limited](.RES/WolfX_ForbiddenLimited_Limited.png)

## Making Your Own Format

1. Click the tab you want, e.g. **Forbidden**.
2. `Add` the cards you want banned.
3. Move to **Limited** and **Semi-Limited** and do the same.
4. To *unban* a card, find it on its tab, select it, `Remove`.
5. `Save` to make it the game's ban list, and/or `Save as...` under **MP ban list** to keep it for multiplayer.

## Things To Know

- The game's list (`Save`) is what plays everywhere in single player. It ships in your patch archive, so `Export as mod...` includes it.
- An MP ban list JSON looks like `{ "name": "...", "forbidden": [ids], "limited": [ids], "semiLimited": [ids] }`, with Konami ids. The lists that ship with Yu-Gi-Oh-MP also have `date`, `era`, `category` (TCG / OCG) and `allowed` (the card pool of the time; anything else is Forbidden), which the picker filters by. A list without them still works, it just shows up under every filter's "all".
- Want one of those real lists in **single player**? The **Ban Lists** mod has every one of them as a small mod (`PD Limits\TCG` / `PD Limits\OCG`). Copy the one you want into the game's `Mods` folder and switch it on in the [Mod Manager](Mod-Manager).
- The `Tools -> Language` menu picks the language this page's card names are shown in.
