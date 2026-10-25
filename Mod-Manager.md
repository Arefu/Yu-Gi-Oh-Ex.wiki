The **Mod Manager** is how you install mods, switch them on and off, and pick which one wins when two change the same thing. It's a separate program from WolfX: `ModManager.exe`, in the same `Tools` folder. You can also open it from WolfX with `File -> Open the Mod Manager`.

If you want to **make** a mod rather than install one, see [Making A Mod](WolfX-‐-Making-A-Mod).

---

You'll Need

- **ModManager.exe** — it comes with the [Release](https://github.com/Arefu/Yu-Gi-Oh-Ex/releases), next to WolfX
- The game installed, and started at least once with **Yu-Gi-Oh_Loader** (so the Mod Manager can find the Plugins folder)
- A mod `.zip` to install

---

![Mod Manager](.RES/ModManager.png)

## The Window

- **The top line** is the game folder and the Plugins folder it's using. `Change game folder...` picks a different install. It finds the Steam install by itself, and remembers whatever you pick.
- **The list** is every installed mod, in **load order**: `Mod`, `Version`, `Author`, `Changes` (e.g. *"20 new cards, 702 card changes, 8 content files"*) and `Status`.
- **The tick** switches a mod on or off.
- **The last row, `Your own files (Yu-Gi-Oh-Ex folder)`**, is what you made in WolfX. It's always on and always loads last, so your own changes win over every mod.
- **The right side** is the selected mod's details: its description, what it changes, the settings it sets, the plugins it needs (✓ installed or ✗ missing, with a link to get them), and anything that clashes.
- **Things to know about the mods that are on**, at the bottom, is every problem and clash in one place. Double-click a line to jump to that mod, or to open its link.

Everything is **saved straight away**, there's no save button. Changes apply the next time the game starts.

## The Buttons

| Button | What it does |
|---|---|
| `Move up` / `Move down` | Changes the load order. **A mod lower in the list wins** when two mods change the same thing. |
| `Install...` | Pick one or more mod `.zip` files. You can also **drag them onto the window**. |
| `Remove` | Deletes the mod's folder (it asks first). Plugins it installed stay, other mods may need them. |
| `Open folder` | Opens the mod's folder in Explorer. |
| `Export .zip...` | Packs an installed mod back into a `.zip`, e.g. to share the version you've been editing. |
| `Create mod...` | Makes a mod from your own files. The same window as WolfX's `File -> Export as mod...`, see [Making A Mod](WolfX-‐-Making-A-Mod#step-1-export-your-own-files-as-a-mod). |
| `Refresh` | Reads the `Mods` folder again, e.g. after you copied a mod in by hand. |
| `Play` | Starts the game through `Yu-Gi-Oh_Loader`, with the mods that are on. |

## Step 1: Install A Mod

1. Click `Install...` (or drag the `.zip` onto the window).
2. If the mod brings **plugins**, it asks first: plugins are programs that run inside the game, so **only install them from people you trust**. `Yes` installs the mod and its plugins, `No` installs the mod without them, `Cancel` doesn't install anything.
3. The mod shows up in the list, **switched off**. Tick it to turn it on.

Installing a newer copy of a mod you already have asks if you want to replace it, and keeps its place in the list and whether it was on.

*Mods made the old way (a zip with just an `Info.ini`) still install. The Mod Manager writes a `mod.json` for them.*

## Step 2: Switch Mods On And Put Them In Order

- Tick the mods you want. Mods load from the **top down**, and a later mod wins any clash.
- Changes that don't touch each other **merge**: two mods that change different cards in the same game file both work. Only when two mods change the *same* thing does the order matter.
- Some mods are **exclusive** (big overhauls, like Forbidden Memories): while one is on, it loads alone, and nothing else (not even your own files) is read.
- Some overhauls need **a new save** made with them. The game's save screen only shows saves that match the mods you have on.

## Step 3: Check "Things To Know"

| Line | What it means |
|---|---|
| **Problem** (red) | Something's missing, usually a plugin the mod needs. The details pane has a link to get it. |
| **Clash** (orange) | Two mods change the same thing. The lower one in the list wins. Most of the time that's fine, but have a look. |
| **Note** | Just so you know. |
| **Leftover** | An old plugin that's been replaced by a newer one. Double-click to move it to `Plugins\_retired`. |

The one clash to really watch for is **two mods adding cards with the same id**. Only one of them can exist, and since your save remembers owned cards by id, swapping between those mods turns your copies into the other mod's cards.

*"Nothing: every mod that is on has what it needs, and none of them clash."* means you're good to go.

## Step 4: Play

Click `Play` (the game has to be closed first). The launcher also checks when the game starts: a mod that's on switches on the plugins it needs, and tells you about any that are missing.

---

*If you edit a mod's files by hand, click `Refresh` (or `Play`) so the Mod Manager rebuilds its merged copy. The game will tell you in its log if it's out of date.*
