This is the page to read before any of the other WolfX guides. It covers opening the game's data, how the window works, the menus, how saving works and, most importantly, **where your changes actually go**. Most of the "why didn't my change show up" questions come back to something on this page.

If you've modded the game before, the big change is that **you don't have to extract or repack the game any more**. WolfX opens `YGO_2020.dat` directly and saves your changes next to it.

---

You'll Need

- **WolfX** — get the latest [Release](https://github.com/Arefu/Yu-Gi-Oh-Ex/releases), or run it from `Binaries\Debug\Tools` if you want the newest (possibly unfinished) features. Be sure to run it from the folder it came in, it needs the DLLs next to it.
- The game installed through [Steam](https://store.steampowered.com/app/1150640/YuGiOh_Legacy_of_the_Duelist__Link_Evolution/)
- The latest [VC++ Redistributables](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170) and [.NET](https://dotnet.microsoft.com/en-us/)
- The **Yu-Gi-Oh-Ex launcher and plugins**, if you want to see your changes in game. **Yu-Gi-Oh-Core** is the one that loads WolfX's changes, and it's always on.

---

## The Two Kinds Of Content

Everything in WolfX saves by one rule, and every page tells you which one it uses in the grey line under the page's title.

| | What it is | Where it's saved | Needs a plugin? |
|---|---|---|---|
| **Standard** | A change to something the game already has: Blue-Eyes' ATK, a deck's cards, a menu string | Back into the game's own file, in the game's own format, inside WolfX's **patch archive** | Only Yu-Gi-Oh-Core, which is always on |
| **Additional** | Something the game's files can't hold: a new card id, a 241st character, a brand new pack | JSON files in the **`Yu-Gi-Oh-Ex`** folder | Yes, the page header names it |

For example, changing Blue-Eyes' ATK on the [Card Manager](WolfX-‐-Card-Manager) is standard, and works with nothing but Core. Making a brand new card on [New cards](WolfX-‐-New-Cards) is additional, and needs **Yu-Gi-Oh-MoreCards**.

## Step 1: Opening The Game

When nothing is open, WolfX shows a start screen with:

- **Open the Steam install** — if WolfX found your Steam install of the game, this opens it in one click. *"It is never written: changes go to a small patch archive next to it."*
- **Open YGO_2020.dat...** — browse for the game's archive yourself.
- **Open an extracted folder...** — a copy of the files taken out of `YGO_2020.dat`, any folder name.
- **Recent** — the things you've opened before.

You can also **drag and drop** the game folder, `YGO_2020.dat` / `YGO_2020.toc` or an extracted folder onto the window. Whatever you had open last is opened again next time you start WolfX, **except a mod**: if you were editing a mod when you closed WolfX, it starts back on your own files (the game's `YGO_2020.dat` and your `Yu-Gi-Oh-Ex` folder). You only ever edit a mod by opening it on purpose with `File -> Edit a mod`, so you can't save into one by accident. See [Making A Mod](WolfX-‐-Making-A-Mod).

The title bar always tells you what's open:

> WolfX - YGO_2020.dat - C:\Program Files (x86)\Steam\steamapps\common\Yu-Gi-Oh! Legacy of the Duelist Link Evolution

### YGO_2020.dat vs An Extracted Folder

| | The game's **YGO_2020.dat** | An **extracted folder** |
|---|---|---|
| What it is | The game's 1.5 GB archive in the Steam folder | A copy of the files taken out of it |
| How to open it | `File -> Open YGO_2020.dat...` (`Ctrl+O`) | `File -> Open extracted folder...` (`Ctrl+Shift+O`) |
| Where saves go | Into a small **patch archive** next to it (`YGO_2020-Ex.toc` / `.dat`) | As loose files in that folder |
| How to undo | `File -> Remove WolfX's patch` | Your own backup |
| Good for | Almost everyone | Modders who keep their files in git or like to compare versions |

**I strongly recommend opening `YGO_2020.dat`** unless you have a reason not to.

## The Patch Archive

When you save, WolfX writes **only the files you changed** into `YGO_2020-Ex.dat` with its own `YGO_2020-Ex.toc`, next to the game's archive. Think of it like an IPS patch.

- The game's own `YGO_2020.dat` and `.toc` are **never** written. Steam never needs to "verify" them, and you don't need a backup of a 1.5 GB file any more.
- **Yu-Gi-Oh-Core** loads the patched files over the game's archive whenever the patch files exist. Launch the game without the mods and it's vanilla.
- `File -> Remove WolfX's patch (back to the game's own data)...` deletes the two patch files, which undoes **every** standard change at once. It doesn't touch your `Yu-Gi-Oh-Ex` JSON.
- The game's patch name and loading order can be changed on [Game Files & Loading](WolfX-‐-Game-Files-And-Loading).

*If an extracted folder is missing files that pages need (the card bins, the art and deck/pack `.zib` files), the status bar shows a **"N required files missing"** link. Click it for the list.*

## The Yu-Gi-Oh-Ex Folder

Additional content lives in `<game folder>\Yu-Gi-Oh-Ex\` (for an extracted folder, it's next to it). `File -> Show the Yu-Gi-Oh-Ex folder` opens it in Explorer. You'll find files like `cards.json` (and its art), `genres.json`, `characters.json`, `decks.json`, `packs.json`, `pages\`, `menus\`, `music.json`, `voices.json`, `movies\` and so on, depending on what you've made.

WolfX also keeps a **`content.json`** in there up to date by itself. It lists which plugins each file needs, so when the game starts the launcher can switch those plugins on and tell you about any that aren't installed. That means a `Yu-Gi-Oh-Ex` folder copied to another PC says what it needs.

*A JSON file is deleted when there's nothing left in it, e.g. if you remove your last custom genre.*

## The Window

![WolfX -> Card Manager](.RES/WolfX_CardManager.png)

- **The list on the left** is every page, grouped: **Cards**, **Campaign**, **Shop**, **Text**, **Art & menus**, **Sound** and **Files**. Each page has its own guide, see the sidebar.
- **The page header** is the page's name and the grey `Standard: ...` / `Additional: ...` line that tells you where it saves and which plugin it needs.
- **The status bar** at the bottom says what just happened (*"Saved 2 files into YGO_2020-Ex.dat"*), plus links for missing files and removing the patch.
- **Show larger (`⤢`)** — almost every preview has a small `⤢` button in its corner (double-clicking usually works too). It moves the live preview into its own larger window, shaped like what it shows. It keeps updating while you edit, and `Esc` or closing it puts it back.
- **Find boxes** match a name or an id. **Show** boxes filter the list, and most have a `Changed` option, the quickest way to review your edits before saving.
- Small windows scroll instead of squashing everything together.

## The File Menu

![WolfX -> File](.RES/WolfX_Menu_File.png)

| Item | What it does |
|---|---|
| `Open YGO_2020.dat...` (`Ctrl+O`) | Open the game's archive. |
| `Open extracted folder...` (`Ctrl+Shift+O`) | Open a folder of extracted files. |
| `Edit a mod` | Every mod in your `Mods` folder (with its version, and `(off)` if it's switched off in the Mod Manager). Pick one and every page reads and saves **that mod's** files instead of yours. While you're in a mod, the top item is `Your own files (Yu-Gi-Oh-Ex folder)`, which takes you back. See [Making A Mod](WolfX-‐-Making-A-Mod). |
| `Mod details...` | Only there while you're editing a mod: its version and author. |
| `Open recent` | What you've opened before. |
| `Save all` (`Ctrl+Shift+S`) | Saves every page that has changes. |
| `Show the open folder` | Opens the game folder (or extracted folder) in Explorer. |
| `Show the Yu-Gi-Oh-Ex folder` | Opens the additional content folder in Explorer. |
| `Remove WolfX's patch (back to the game's own data)...` | Deletes the patch archive. Greyed out when there isn't one. |
| `Export as mod...` | Packs what you've saved (the Yu-Gi-Oh-Ex content and the changed game files) into a `.zip` other people can install with the Mod Manager. |
| `Export changed game files (DAT)...` | Copies WolfX's patch archive as a `.toc` / `.dat` pair, if you want to share just the game file changes. Greyed out when there's no patch. |
| `Open the Mod Manager` | Starts the Mod Manager. |
| `Exit` | Closes WolfX (it asks first if anything isn't saved). |

## The Tools Menu

![WolfX -> Tools](.RES/WolfX_Menu_Tools.png)

| Item | What it does |
|---|---|
| `Config Editor` | Edits the game's `Config.ini`, every plugin's settings. See below. |
| `Extract Game` (`Ctrl+E`) / `Pack Game` (`Ctrl+P`) | The old extract and repack workflow through `Yami-Yugi.exe`. With the patch archive you won't usually need these, but extracting is still handy if you want an extracted folder to open: pick `YGO_2020.toc`, and Yami-Yugi extracts it into a `YGO_2020` folder next to WolfX. |
| `Set Game Path` | Writes your game's install path to the registry, for the launcher. Needed if your copy isn't from Steam, see [Home](Home). |
| `Verify Extracted Files` | Checks an extracted folder against the game's archive. |
| `Language` | The language the older pages ([Forbidden & Limited](WolfX-‐-Forbidden-And-Limited)) use. |
| `Check for updates...` | Looks for a newer Yu-Gi-Oh-Ex release on GitHub and installs it for you (it asks first, and asks about anything you haven't saved). WolfX also checks by itself when it starts, at most once every 8 hours. |

## The Help Menu

![WolfX -> Help](.RES/WolfX_Menu_Help.png)

`Help -> About WolfX...` shows which version you have, when it was built and where it's installed, plus a list of **everything installed with it** (the launcher and every plugin, with their versions and dates). If something's acting weird, a screenshot of this is the most useful thing you can send me.

![WolfX -> Help -> About WolfX](.RES/WolfX_About.png)

*"(local build)" means you built it yourself or are running it from `Binaries\Debug`, rather than a Release download. It also has its own `Check for updates...` button.*

## The Config Editor

![WolfX -> Tools -> Config Editor](.RES/WolfX_ConfigEditor.png)

`Tools -> Config Editor` opens **Plugin Settings (Config.ini)**. This is every setting of every plugin, with a description of each, so you never need to edit `Config.ini` by hand.

- **The path at the top** is the `Config.ini` being edited, normally the one in your game folder. `Browse...` picks a different one.
- **`Filter:`** — type a plugin, a setting, or a word from its help (`ban`, `speed`, `music`...).
- **The list on the left** is every plugin with how many settings it has, e.g. `Yu-Gi-Oh-AnimeCards (23)`.
- **The grid** has `Setting`, `Value`, `Default` and `Set in Config.ini` (whether the line is actually in the file, or you're just seeing the default). The first row, **Load this plugin**, switches the whole plugin on or off.
- **The box underneath** explains the setting you've clicked.
- `Reset plugin` puts **every** setting of the plugin picked on the left back to its default (not its "Load this plugin" line). `Reset to default` does the same for just the setting you've clicked. `Discard changes` and `Save`.
- **A setting at its default is taken out of `Config.ini` when you save.** Not set means the plugin's own default (vanilla), so your file only holds what you actually changed. The status line says how many lines it took out.
- **Settings in blue** are being set by a mod you have switched on: the mod's value is used instead of yours while it's on. Hover over its last column to see which mod.
- **While you're editing a mod** (`File -> Edit a mod`), the Config Editor edits **that mod's own** `Config.ini` instead of yours. The last column becomes `Set by the mod`, and settings a mod isn't allowed to change (plugin switches, multiplayer, save slots) aren't shown. See [Making A Mod](WolfX-‐-Making-A-Mod#step-3-settings-the-mod-needs).

*Plugins that ship a manifest (`<DLL>.json`) bring their own settings with them, so a new plugin shows up here without WolfX needing an update. If you make plugins, see [Making My Own Stuff](Yu‐Gi‐Oh‐GUI-Plugins-vs-Yu‐Gi‐Oh_Loader-Plugins-‐-What-Do-They-Do).*

## Saving

- Every page has its own `Save` button (`Ctrl+S` while you're on that page). `File -> Save all` (`Ctrl+Shift+S`) saves every page that has changes.
- If you try to open something else or close WolfX with unsaved pages, it asks **Save / Don't save / Cancel** and names the pages.
- After you save, other pages that show the same files reload them. For example, rename a card on the Card Manager and [Name Sort](WolfX-‐-Name-Sort) sees the new name.
- **The game must be closed** to save game files: it keeps the patch open. WolfX will refuse and tell you, rather than half-saving.
- **Restart the game** to see changes. Nothing is live-reloaded.
- Pages that find problems list them all instead of saving, e.g. *"Fix these before saving"*.

## Card Ids (Everyone Mixes These Up)

| Id | Blue-Eyes White Dragon | Where it matters |
|---|---|---|
| **Konami id** | `4007` | The id everything in WolfX and the plugins uses. The game's cards are 3900 - 14968. |
| **internal id** | `101` | The row in the game's card files. The [Card Ids](WolfX-‐-Card-Ids) page maps Konami ids to these. |
| **password** | `89631139` | The 8 digits printed on the card, for the in-game password machine. |
| **custom card id** | `15300` - `65534` | Your new cards. **Don't use 14969 - 15234**: the game keeps effect data for those "ghost" ids. 65535 means "no card" to the game. |

## Languages

The game has 7 text languages: **E** English, **F** French, **G** German, **I** Italian, **J** Japanese, **S** Spanish, and **R**, which **isn't Russian**: it's the Japanese reading (ruby) text some tables use. Pages that edit text have a language picker, and most JSON files fall back to English when a language is left empty.

## For Power Users

WolfX has a few command line options:

| Option | What it does |
|---|---|
| `WolfX.exe --page "Card genres"` | Opens on that page. |
| `WolfX.exe --card 4007` | Opens the Card Manager on that card. |
| `WolfX.exe --compile <script> <result>` | Compiles an EffectScript without opening the window. |
| `WolfX.exe --compile-page` / `--decompile-page` | Compiles a BOB page script to a page file, or turns one back. |
| `WolfX.exe --render-pages <game> <out> [zoom]` | Renders the page designer's pages to PNG. |

---

From here, pick the page you want from the sidebar. If you're brand new, I'd suggest the [Card Manager](WolfX-‐-Card-Manager) next.
