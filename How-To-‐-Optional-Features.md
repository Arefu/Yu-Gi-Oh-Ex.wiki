There's a lot in Yu-Gi-Oh-Ex now, and almost all of it is optional. This page is the **how to** for every optional thing: what it does, how **you** turn it on or off as a player, and how a **mod** turns it on or off for the people playing it. If you only read one bit, read [How Switching Works](#how-switching-works); everything after that is the same three ideas over and over.

---

You'll Need

- The game, started **at least once** through `Yu-Gi-Oh_Loader.exe`. That first start writes your `Config.ini` (in the game folder) with every plugin it found. Until then there's nothing to switch.
- **WolfX** (`Tools\WolfX.exe`) if you'd rather not edit `Config.ini` by hand: `Tools -> Config Editor`.
- For mods: the [Mod Manager](Mod-Manager), and [Making A Mod](WolfX-‐-Making-A-Mod) if you're making one.

---

## How Switching Works

Everything optional is one of three things:

| Kind | What it is | You switch it | A mod switches it |
|---|---|---|---|
| **A plugin** | A DLL in the loader's `Plugins` folder (Media, Tag Duel, Anime Cards...) | In game: `Help & Options -> Plugins`. Or `Config.ini`, `[Yu-Gi-Oh-Core]`, `Yu-Gi-Oh-Media=1`. Or the Config Editor's **Load this plugin** row | `"requires"` in its `mod.json`. The loader switches those plugins on when the mod is on |
| **A setting** | A line in `Config.ini` that changes how a plugin behaves (`MaxPacksPerPurchase=999`) | The Config Editor, or `Config.ini` by hand | Its own `Config.ini`, next to its `mod.json`. **The mod's value wins while the mod is on** |
| **Content** | Files a plugin reads: `cards.json`, `packs.json`, `music.json`, pages, menus... | Make it in WolfX (it lands in your `Yu-Gi-Oh-Ex` folder) | Put it in the mod's own `Yu-Gi-Oh-Ex` folder |

A few rules that hold everywhere:

- **Core and RIX are always on.** They can't be switched off, so everything they do on their own has a setting instead (see [Core](#core-always-on)).
- **Plugins only ever get switched on for you, never off.** Your content's `content.json` (WolfX writes it) and a switched-on mod's `requires` turn on what they need. Anything missing gets named in a message box when the game starts.
- **A plugin that needs another one won't load without it** (Tag Duel and Multiplayer need RIX, Funky needs GUI). Its manifest says so; you don't have to remember.
- **Changes apply the next time the game starts.** The in-game Plugins list offers to restart for you.
- **A mod's settings never touch your own `Config.ini`.** Switch the mod off and your values are back. If you don't want mods changing settings at all, put `ModConfig=0` under `[Yu-Gi-Oh-Core]` in your `Config.ini`.

*If you've never started the game through the loader, the Config Editor has no **Load this plugin** rows yet (there's no plugin list to switch). Start it once, close it, then open the Config Editor.*

### What A Mod Can't Set

A mod's `Config.ini` can set **any** plugin's setting except these (Core skips them and says so in `console.log`):

- the plugin switches themselves (`Yu-Gi-Oh-*=`, `YGO-Ex/*=`). Use `"requires"` instead;
- `PluginsPath`, `ModConfig`, `GameSaveName`, `SaveSlot`, `ReplacedNotice` (your install and your saves are yours);
- anything in `[Yu-Gi-Oh-MP]` (a mod can never change your server or your sign-in).

### Checking What's Actually On

- `console.log` (switch on **Console**) lists every setting a mod set: `[Section] Key=Value (from mod '...')`.
- The **Config Editor** shows the settings a switched-on mod overrides in **blue**, with the mod's value.
- The **Mod Manager** lists each mod's settings and the plugins it needs (✓ installed, ✗ missing).

---

## Worked Example: Buying Many Booster Packs

This is the one I get asked about, so here it is end to end.

**What it does:** in the Card Shop, when you can afford more than one of a pack, the buy box gets a count: `«  ‹  3 packs  ›  »`. Click the single arrows (or Left / Right) for one more or less, the double arrows (or Up / Down) for ten. Hold an arrow to keep going. It wraps round at both ends. **Yes** opens them all at once: one wrapper, one flip of eight cards (no extra wait before the rare any more), then a grid with every card you pulled listed **once**, new cards first, then rares, then the ones you got most of. The grid has a page bar under it, the mouse wheel scrolls it, and everything wraps.

It's part of **Cards** (`Yu-Gi-Oh-Cards`), so it's on whenever that plugin is, up to **999** packs a purchase.

### As A Player

`Tools -> Config Editor`, type `MaxPacksPerPurchase` in `Filter`, change the value, `Save`.

![Config Editor -> MaxPacksPerPurchase](.RES/WolfX_ConfigEditor_BulkPacks.png)

| `MaxPacksPerPurchase` | What you get |
|---|---|
| `999` (default) | Up to 999 packs a purchase (or as many as your DP allows, whichever is less) |
| `100`, `50`... | A smaller cap |
| `1` | **Off.** One pack at a time, exactly like the base game, including the game's own card reveal |

Or by hand, in the game folder's `Config.ini`:

```ini
[Yu-Gi-Oh-Core]
MaxPacksPerPurchase=1
```

### As A Mod Maker

Put the same lines in your **mod's** `Config.ini` (next to its `mod.json`). While your mod is on, players get your value; switch it off and they're back to their own.

```ini
; Mods\my-mod\Config.ini
[Yu-Gi-Oh-Core]
MaxPacksPerPurchase=10
```

- A mod with its own economy that wants one pack at a time: `MaxPacksPerPurchase=1`.
- Easiest way to write it: `File -> Edit a mod -> <your mod>`, then `Tools -> Config Editor`. It edits the **mod's** `Config.ini`, not yours, and leaves out the rows a mod can't set.

![Config Editor while editing a mod](.RES/WolfX_ConfigEditor_Mod.png)

The setting stays under `[Yu-Gi-Oh-Core]`, but the feature needs Cards on, so add `"requires": ["Yu-Gi-Oh-Cards"]` if your mod counts on it.

---

## Feature By Feature

Each table is: the feature, what it does, how **you** switch it, and how a **mod** switches it. "Content" means the files in your (or the mod's) `Yu-Gi-Oh-Ex` folder that WolfX makes; no content = no change.

### Core (always on)

| Feature | What it does | You | A mod |
|---|---|---|---|
| **Your own save** | Plays on `savegame-ex.dat` in the game folder, never your Steam save | Always on (`GameSaveName` renames the file) | Can't |
| **Save slots** | A save-select screen after the title, up to 99 saves with names and pictures | `SaveSlot=0` shows the screen, `SaveSlot=1`-`99` always loads that slot and skips it | Can't (it's your save). A mod that needs a fresh save says `"newSave"` in `mod.json` |
| **New and changed booster packs** | Cards added to the game's packs, brand new packs, new shop rows | Content: `packs.json` (WolfX `Shop -> Packs / New packs`) | Content: its own `packs.json` |
| **Deck size limits** | Fewest / most Main Deck cards, most Extra and Side Deck cards | `MinMainDeck`, `MaxMainDeck`, `MaxExtraDeck`, `MaxSideDeck` | Its `Config.ini` (e.g. Speed Duel: `20` / `30` / `5`) |
| **Speed / Rush Duels** | The duel engine's own Speed and Rush rules (offline duels) | `DuelFormat=master` / `speed` / `rush` | Its `Config.ini` |
| **Keep running in the background** | The game doesn't pause when you click away | On by default; `PauseInBackground=1` pauses like the base game | Its `Config.ini` |
| **Japanese version** | The Japanese release's logo and text layouts | `JapaneseVersion=1` | Its `Config.ini` |
| **Changed game files** | WolfX's patch archive (`YGO_2020-Ex.toc/.dat`) and loose files | Automatic for the patch; loose files: `LooseLoading=1` (+ `FolderName`, `FileOrder`) | Ships its own `YGO_2020-Ex` / `YGO_2020\` |
| **More game windows** | Several copies of the game at once | `AllowMultiInstance=1` | Its `Config.ini` |
| **Master Duel engine** | Offline duels on Master Duel's own engine, so every card it knows plays with Konami's effects (experimental) | Switch on the **Master Duel Engine** mod in the Mod Manager. That's it: it brings `duel.dll` and turns `MasterDuelEngine` on. (`MasterDuelLog` for logging) | Its `Config.ini` (`MasterDuelEngine=1`) plus the engine mod on, or ship `duel.dll` in the mod's own folder |
| **Mod settings** | Mods setting plugin settings at all | `ModConfig=1` (default) / `0` | Can't |
| **Credits** | Thanks and the plugin list before Konami's credits | Content: `credits.json` adds sections | Content: its own `credits.json` |
| **More user decks** | Deck slots past the game's 32 (Toon Jinzo's DeckSlots, now in Core) | Always on | Nothing to set |
| **Card ids past 19,999** | Room for custom cards the game doesn't have | Always on, no change until a card uses it | Nothing to set |

### RIX (always on)

| Feature | What it does | You | A mod |
|---|---|---|---|
| **Menus** | New menu buttons, renamed or hidden game buttons | Content: `menus\` (WolfX `Art & menus -> Menus`) | Content: its own `menus\` |
| **Pages** | Brand new screens made of the game's own widgets (the Card Store is one) | Content: `pages\` (WolfX `Pages` / `Page scripts`) | Content: its own `pages\` |
| **Plugins list** | `Help & Options -> Plugins` | Always there; `PluginsPerPage` (3-5) | Its `Config.ini` |

### Cards (`Yu-Gi-Oh-Cards`)

| Feature | What it does | You | A mod |
|---|---|---|---|
| **New cards, changed game cards** | Custom cards with art, text, archetypes; tweaks to Konami's cards | Plugin on + content: `cards.json` (WolfX `New cards`, `Card Manager`) | `"requires": ["Yu-Gi-Oh-Cards"]` + its `cards.json` |
| **Card pool** | Only the listed cards exist | Content: `cardpool.json` | Its `cardpool.json` |
| **Unlocks, starter decks** | Own cards from the start, random starters | Content: `unlocks.json` (WolfX `Unlocks`) | Its `unlocks.json` |
| **Genres, related cards, text tables** | Card details page, deck editor panel, game text | Content: `genres.json`, `relatedcards.json`, `text.json` | Its own files |
| **Buying many packs** | See the [worked example](#worked-example-buying-many-booster-packs) | `MaxPacksPerPurchase` (`1` = off) | Its `Config.ini` |
| **Keep cards from a switched-off mod** | Saved copies of a mod's cards survive switching it off | `PreserveUnavailableCards=1` under `[Yu-Gi-Oh-MoreCards]` (the old name, on purpose) | Its `Config.ini` |

### Effects (`Yu-Gi-Oh-Effects`)

| Feature | What it does | You | A mod |
|---|---|---|---|
| **Card effects** | Effects for new cards, changed effects for game cards, Fusion / Ritual / Synchro / Xyz / Link rules | Plugin on + content: `effects.json`, `summoning.json` (WolfX `Effects`, `Effect library`) | `"requires": ["Yu-Gi-Oh-Effects"]` + its files |
| **Effect tracing** | Effect diagnostics in the log | `[Yu-Gi-Oh-Effects] Trace=1` | Its `Config.ini` (please don't ship it on) |

### Campaign (`Yu-Gi-Oh-Campaign`)

| Feature | What it does | You | A mod |
|---|---|---|---|
| **Characters, decks, story duels, series, tutorials, arenas** | New duelists and everything around them | Plugin on + content: `characters.json`, `decks.json`, `storyduels.json`, `storyscripts.json`, `campaigns.json`, `tutorials\`, `arenas.json` | `"requires": ["Yu-Gi-Oh-Campaign"]` + its files |
| **Pick the opponent's deck** | Every duel asks for your deck, then the opponent's | Plugin on | `requires` |
| **Duelist Challenges with the picked deck** | Challenges use the deck you pick instead of their own | `[Yu-Gi-Oh-Campaign] ChallengePickedDeck=1` | Its `Config.ini` |

### Media (`Yu-Gi-Oh-Media`)

| Feature | What it does | You | A mod |
|---|---|---|---|
| **Music** | Your music per arena, opponent, story duel, LP pinch | Plugin on + `music.json` (WolfX `Sound -> Music`) | `requires` + its `music.json` and files |
| **Voice lines** | Characters talk during duels | `voices.json` (`Sound -> Voice over`) | Its `voices.json` |
| **Videos** | mp4 instead of the game's movies, summon cut-ins, startup and story videos | `videos.json`, `movies\` (`Sound -> Videos`) | Its own |

### Anime Cards (`Yu-Gi-Oh-AnimeCards`)

| Feature | What it does | You | A mod |
|---|---|---|---|
| **Card face layout** | Where ATK/DEF, attribute, stars, name and art sit on a card, and how big | About 30 settings under `[Yu-Gi-Oh-AnimeCards]` (Config Editor) | Its `Config.ini`. The **Anime Frames** and **Forbidden Memories** mods do exactly this |
| **Hide the field stat plate / level badge** | Cleaner cards on the field and in the hand | `HideFieldStats`, `HideLevelBadge` | Its `Config.ini` |

### Tag Duel (`Yu-Gi-Oh-TagDuel`)

| Feature | What it does | You | A mod |
|---|---|---|---|
| **Local tag and handicap duels** | 2 vs 2, 1 vs 2, 2 vs 1 from a Tag Duel button | Plugin on (needs RIX, which is always on) | `requires` |
| **Partner decks** | Separate or shared hands, fixed partner decks | `DeckMode`, `PartnerDeck`, `OpponentPartnerDeck` | Its `Config.ini` |

### Patch Me Out (`Yu-Gi-Oh-PatchMeOut`)

| Feature | What it does | You | A mod |
|---|---|---|---|
| **No rock-paper-scissors** | Offline duels skip it | Plugin on; `NoJanken=1` (default), `JankenFirst=P1` / `P2` / `random` | Its `Config.ini` |
| **Starting LP** | Life points for every duel | `StartingLP=8000` | Its `Config.ini` |

### Speed Hacks (`YGO-Ex/Yu-Gi-Oh-SpeedHacks`)

| Feature | What it does | You | A mod |
|---|---|---|---|
| **Faster duels** | Speed multiplier, no animations, no movies | Plugin on; `Speed=2`, `NoAnimations=1`, `NoMovies=1` | Its `Config.ini` |
| **Skip the logos** | Straight to the title screen | `SkipLogos=1` | Its `Config.ini` |

### Forbidden Memories rules (`Yu-Gi-Oh-FM`)

| Feature | What it does | You | A mod |
|---|---|---|---|
| **FM duel rules** | Fuse from the hand, no Tributes, Fusions in the Main Deck | Plugin on (normally via the Forbidden Memories mod); `NoTributes`, `FusionsInMainDeck` | `requires` + its `Config.ini` (the FM mod does this) |

### Multiplayer (`Yu-Gi-Oh-MP`)

| Feature | What it does | You | A mod |
|---|---|---|---|
| **More Options when hosting** | Speed / Rush Duel and any of 170 ban lists for casual lobbies | Plugin on (needs RIX) | `requires` |
| **Connect to a server** | Sign in, server ban lists, duel tracking | `ServerUrl`, `ClaimCode`, `DisplayName` | **Can't**, on purpose |
| **Duel recorder** | `Duels.log` for DuelIt | Plugin on | `requires` |

### Console, GUI, Funky (for tinkering)

| Feature | What it does | You | A mod |
|---|---|---|---|
| **Console** | The log window and `console.log` | Plugin on; `LogLevel`, `FileLogLevel` | Its `Config.ini` (but leave players' logging alone) |
| **GUI** | The F1 window other tools draw in | Plugin on | `requires` |
| **Funky** | My debug tools and duel test bench | Plugin on (needs GUI); `DemoMenuButtons`, `DuelTest*` | Please don't |
| **Load order** | Which plugin DLLs load first | `[Yu-Gi-Oh-Loader] LoadOrder` | Can't |

---

## Starting From A Clean Game

If you want to see the base game with the suite installed (or check a bug isn't mine), put this in your `Config.ini`. With every optional plugin off, these are the only differences left from a stock game:

```ini
[Yu-Gi-Oh-Core]
SaveSlot=1
PauseInBackground=1
MaxPacksPerPurchase=1
```

What's left is always-on: your save is `savegame-ex.dat` (that's what keeps your Steam save safe), the deck list has room past 32 decks, `Help & Options` has a Plugins entry, and the credits thank people before Konami's.

## For Mod Makers, The Short Version

1. **Content** goes in your mod's `Yu-Gi-Oh-Ex\` (WolfX does this when you `Edit a mod`).
2. **Plugins** you need go in `"requires"` in `mod.json`. Your `Yu-Gi-Oh-Ex\content.json` counts too.
3. **Settings** you need go in your mod's `Config.ini`. Any plugin, any setting, except [the few above](#what-a-mod-cant-set).
4. **Overhauls**: `"exclusive": true` loads your mod alone; `"newSave": "<tag>"` keeps its saves apart.
5. **Check it**: switch on Console, start the game, and look for your settings in `console.log`.

More detail: [Making A Mod](WolfX-‐-Making-A-Mod) · [Mod Manager](Mod-Manager) · in the repo, `docs\Mods.md` and `docs\NewInstall.md`.
