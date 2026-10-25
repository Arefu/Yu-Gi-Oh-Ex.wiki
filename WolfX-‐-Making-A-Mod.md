This guide is about turning what you make in WolfX into a **mod**: a `.zip` other people install with the [Mod Manager](Mod-Manager), and that can be switched on and off without touching anyone's own files. It also covers **editing a mod you already have installed**, which is how I'd recommend working on one.

If you haven't read [Opening The Game In WolfX](WolfX-‐-Opening-The-Game) yet, please do first: a mod is just your standard and additional content packed up, so it helps to know where those go.

---

You'll Need

- **WolfX**, with the game open
- The **Mod Manager** (`ModManager.exe`, next to WolfX in the `Tools` folder), to install and test the mod
- Whatever plugins your content needs. WolfX works that out for you (it's the `content.json` in your `Yu-Gi-Oh-Ex` folder)

---

## What's In A Mod

A mod is a `.zip` that unpacks to `<game folder>\Mods\<name>\`. Every part is optional:

| What | What it holds |
|---|---|
| `mod.json` | Its name, version, author, website, description and the plugins it needs. |
| `Yu-Gi-Oh-Ex\` | Additional content: the same files WolfX saves into your own `Yu-Gi-Oh-Ex` folder (`cards.json`, `packs.json`, art, music, pages...). |
| `YGO_2020-Ex.toc` / `.dat` | Standard content: the game files you changed, as a patch archive. |
| `YGO_2020\` | Changed game files as loose files instead, e.g. `YGO_2020\bin\pd_limits.bin`. |
| `Plugins\` | Plugin DLLs the mod brings with it (only ones you're allowed to share). |
| `Config.ini` | Plugin settings the mod needs, so players never have to edit theirs. |

Mods load on top of each other in the Mod Manager's order, and **your own files always load last**, on top of every mod.

## Two Ways To Make One

| | **Export what you've made** | **Edit an installed mod** |
|---|---|---|
| Good for | A one-off: you made some cards in your own files and want to share them | Anything you'll keep working on, or more than one mod at a time |
| How | `File -> Export as mod...` while your own files are open | `File -> Edit a mod -> <the mod>`, then `File -> Export as mod...` |
| Where your work lives | Your own `Yu-Gi-Oh-Ex` folder and patch | The mod's own folder, kept separate from everything else |

I'd go with **editing an installed mod**. Your own files stay clean, you can switch the mod off in the Mod Manager to compare, and exporting is one click.

## Step 1: Export Your Own Files As A Mod

`File -> Export as mod...` first asks *"The mod is made from what is saved. Save everything first?"*. Say **Yes** unless you meant to leave something out. Then the `Create mod` window opens. It's the same window as `Create mod...` in the Mod Manager.

![WolfX -> File -> Export as mod](.RES/WolfX_CreateMod.png)

| Field | What it's for |
|---|---|
| `Name` | What the Mod Manager calls it. It's also the start of the `.zip`'s name. |
| `Version`, `Author`, `Website` | Shown in the Mod Manager. The website is where people find updates (optional). |
| `Description` | One line. |
| `Details` | Longer text: credits, what changed, anything people should know. |
| `Content from` | The `Yu-Gi-Oh-Ex` folder to pack. Your own one, unless you `Browse...` for another. |
| `Content to include` | Everything in that folder, ticked. Untick anything you don't want in the mod. Your save slots and exported decks are **never** included. |
| `Changed game files` | Ticked when you have a WolfX patch (`YGO_2020-Ex`), with how many game files it changes. *"None (WolfX hasn't changed any game files)"* means there's nothing to include. |
| `Loose game files` | Optional: a folder laid out like the archive (`bin\pd_limits.bin`, `main\...`). |
| `Plugins to bring` | `Add plugin DLL...` for plugins that **aren't** part of Yu-Gi-Oh-Ex and that you're allowed to share. The Mod Manager installs them with the mod (after asking the player). |
| `Needs` | Filled in for you from the content. Add a link under `Where to get it` for any plugin people have to get somewhere else. Leave it empty for Yu-Gi-Oh-Ex's own plugins. |
| `Save as` | Where the `.zip` goes. Your Desktop by default. |

Click `Create` and you've got your mod.

## Step 2: Edit A Mod

Install the mod with the [Mod Manager](Mod-Manager) first (it can stay switched off). Then in WolfX, `File -> Edit a mod` lists every mod in your `Mods` folder:

![WolfX -> File -> Edit a mod](.RES/WolfX_Menu_EditAMod.png)

Pick one, and **every page** now reads and saves that mod's files (`Mods\<name>\Yu-Gi-Oh-Ex`, its `YGO_2020-Ex` patch and its `YGO_2020` folder), on top of the game's own archive. Your own files and other mods aren't read, so what you see is the game plus this mod.

The title bar and the status bar tell you, so you always know where your saves are going:

> WolfX - editing mod Ban Lists (YGO_2020.dat) - ...\Mods\Ban Lists

![WolfX -> Editing a mod](.RES/WolfX_EditingAMod.png)

While you're in a mod, the File menu changes a little:

![WolfX -> File (editing a mod)](.RES/WolfX_Menu_File_Mod.png)

- `Edit a mod` has **`Your own files (Yu-Gi-Oh-Ex folder)`** at the top. That's how you get back to your own stuff. The mod you're in is ticked.
- `Mod details...` edits the mod's `Version` and `Author`. The `Name` and `Description` are shown but can't be changed here, they're the mod's identity.

![WolfX -> File -> Mod details](.RES/WolfX_ModDetails.png)

- `Remove the mod's patch (its changed game files)...` deletes **the mod's** patch, not yours.
- `Export as mod...` just asks where to save the `.zip` (no form, the mod already has its `mod.json`), the same as the Mod Manager's `Export .zip...`.

**WolfX never starts up inside a mod.** If you close it while editing one, it opens on your own files next time, so you can't save into a mod by accident. Just pick it from `Edit a mod` again.

## Step 3: Settings The Mod Needs

If your mod needs plugin settings (say, where the ATK/DEF text goes on your new card frames), put them **in the mod**, so nobody has to edit their own `Config.ini`.

While you're editing the mod, open `Tools -> Config Editor`. It edits the **mod's own** `Config.ini` (it says *"(the mod's own settings)"* at the top), and the last column is `Set by the mod`:

![WolfX -> Tools -> Config Editor (editing a mod)](.RES/WolfX_ConfigEditor_Mod.png)

- Set what the mod needs and `Save`. Only what you set is written.
- While the mod is switched on, its values are used **instead of the player's**. Switch it off and theirs come back. If two mods set the same thing, the one lower in the Mod Manager's list wins.
- Some settings can't be set by a mod, so they aren't shown: switching plugins on and off (use `Needs` for that), the save slot and save name settings, and anything in `Yu-Gi-Oh-MP` (so a mod can never point you at a different server).
- In your own Config Editor, settings a switched-on mod is overriding show **in blue**.

*Players can turn mod settings off completely with `ModConfig` under Yu-Gi-Oh-Core in the Config Editor.*

## Step 4: Test It

1. Open the [Mod Manager](Mod-Manager) (`File -> Open the Mod Manager`).
2. Tick your mod to switch it on, and check **Things to know** at the bottom for missing plugins or clashes.
3. Click `Play`.

Changes apply the next time the game starts, like plugins.

## Things To Watch Out For

- **Card ids.** Two mods with a card on the same id can't both have it, and the save remembers owned cards **by id**, so swapping mods turns your copies into the other mod's cards. Pick ids in **15300 - 65534** that nobody else is likely to use (not just 15300!).
- **Keep the mod's folder name plain** (letters, numbers, spaces, `-`). The Mod Manager makes names like that for you.
- **Plugins** in a mod are programs that run in the game. Only bring ones you're allowed to share, and the Mod Manager asks the player before installing them.
- WolfX shows the game plus **one** mod (or your own files). It doesn't show what other mods change.

---

For installing, ordering and switching mods on and off, see the [Mod Manager](Mod-Manager) guide.
