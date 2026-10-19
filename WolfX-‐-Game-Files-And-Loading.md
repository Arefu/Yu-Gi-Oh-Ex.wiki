This page answers **"which copy of a file does the game actually load?"** The game's files can come from three places, and this page is where you choose the order and see what's coming from where:

1. **Loose files** — files in `<game>\YGO_2020\...` (the loose folder), when loose loading is on.
2. **WolfX's patch** — `YGO_2020-Ex.toc` / `.dat`, where WolfX saves your standard changes.
3. **The game's own archive** — `YGO_2020.dat`, for everything else.

The settings live in the game's `Config.ini` under `[Yu-Gi-Oh-Core]`, and **Yu-Gi-Oh-Core** (always on) reads them when the game starts. WolfX reads files by the same rules, so what WolfX shows is what the game loads.

---

You'll Need

- **WolfX**, with the game open

---

![WolfX -> Game files & loading](.RES/WolfX_GameFilesLoading.png)

## The Toolbar

| Button | What it does |
|---|---|
| `Refresh` | Reads the folders and the patch again. |
| `Remove WolfX's patch...` | Deletes the patch archive, so the game uses its own data (and your loose files) again. It tells you how many changed files that throws away, and asks first. **Your Yu-Gi-Oh-Ex JSON and loose files aren't touched.** |
| `Open the loose folder` | Shows the loose folder in Explorer. |
| `Open the game folder` | Shows the game folder in Explorer. |
| `Check content compatibility...` | A report of your additional content: which plugins each file needs, which are missing, and anything that can't be exported. *It checks files on disk, so still check your changes in game.* |
| `Retired plugins...` | Plugins left over from an older Yu-Gi-Oh-Ex (renamed, merged or retired): see why, and move them to `Plugins\_retired`. |
| `All plugin settings...` | Every `Config.ini` setting of every plugin, the same as `Tools -> Config Editor` (see [Opening The Game In WolfX](WolfX-‐-Opening-The-Game#the-config-editor)). |

## The Settings

| Setting | What it means | Config.ini |
|---|---|---|
| `When both have a file:` | **Loose files win** (a file in the loose folder beats WolfX's patch), or **WolfX's patch wins** (your WolfX edits beat loose files). | `FileOrder` |
| `Loose files:` `Load loose files from the folder` | Turns loose loading on, and picks the folder (in the game folder). | `LooseLoading`, `FolderName` (default `YGO_2020`) |
| `WolfX's patch:` | The patch archive's name, a `.toc` / `.dat` pair next to `YGO_2020.dat`. Empty = no patch. | `PatchArchive` (default `YGO_2020-Ex`) |
| `Apply` | Saves them into `Config.ini`. *"The game uses it from its next start; WolfX already does."* |

## The File List

Under the settings is a summary, e.g. *"WolfX's patch (YGO_2020-Ex) changes 12 file(s); the loose folder (YGO_2020) has 2. Everything else comes from YGO_2020.dat."*, then every file that **isn't** the game's own:

| Column | What it means |
|---|---|
| `File` | The file's path in the game. |
| `The game loads` | Which copy wins: the loose file, WolfX's patch, or `YGO_2020.dat (loose loading is off)`. |
| `Also in` | Where else there's a copy. |

*An extracted folder is all loose files, so there's nothing to choose between and the page says so.*

## Overriding A Game File By Hand

Sometimes you want to drop a file in without WolfX, for example a sharper font picture (see [Fonts](WolfX-‐-Fonts#sharper-fonts-bigger-atlases)).

1. Tick `Load loose files from the folder` and leave it as `YGO_2020`, then `Apply`.
2. Put your file in `<game>\YGO_2020\` at the **same path** it has in the game, e.g. `<game>\YGO_2020\fontbin\FONT_ID_CARD_ATKDEF.png`.
3. `Refresh`: your file shows in the list with *the loose file* under `The game loads`.
4. Start the game.

*These are overrides of the game's files, so they go in `YGO_2020`. New content (cards, packs, pages...) goes in `Yu-Gi-Oh-Ex`.*
