If you've just updated and the game asked you about left over plugin files, this is why, and the answer is almost always **Yes**.

---

## What Changed

The **More Cards** plugin is now just **Cards**. `Yu-Gi-Oh-MoreCards.dll` became `Yu-Gi-Oh-Cards.dll`. It does the same job (and it's had foil and buying many packs since 1.6.0), it just has a shorter name.

Your cards, decks and saves don't change. Neither do your mods.

## The Box You'll See

Most people update by unzipping the new version over the old one. That leaves the old DLL sitting in `Plugins`, so the next time you start the game you'll get this:

![The left over plugins box](.RES/Loader_LeftoverPlugins.png)

The old DLL **isn't loaded either way**, and the new one has already taken over its on/off switch. All you're deciding is what happens to the old files.

| Button | What it does |
|---|---|
| `Yes` | **Pick this one.** Moves the old files to `Plugins\_retired\<today's date>`. The game then carries on starting and you won't see the box again. |
| `No` | Leaves them where they are. You'll be asked again next time you start the game. |
| `Don't ask again` | Leaves them where they are and stops asking. You'll only be asked again if a different plugin gets left over later. |

*Nothing gets deleted. Once you're happy everything works, you can delete the `_retired` folder yourself. Don't move the files back, they'll just be left overs again.*

If you did a clean install, there's nothing left over and you'll never see the box.

## If Something Looks Wrong

- **"Could not move" and a list of files:** something has those files open. Close it, and start the game again. You'll get asked again.
- **You clicked `Don't ask again` and changed your mind:** either use `Files -> Game files & loading -> Retired plugins...` in [WolfX](WolfX-‐-Game-Files-And-Loading), or double-click the orange **Leftover** row in the [Mod Manager](Mod-Manager). They move the same files to the same place.
- **Buying many packs or foil cards stopped working:** those moved from Core to Cards in 1.6.0, so they need Cards switched on: `Help & Options -> Plugins`, or `Yu-Gi-Oh-Cards=1` under `[Yu-Gi-Oh-Core]` in `Config.ini`.

## Your Settings

Everything stays where it was, so you don't need to touch your `Config.ini`:

- `Yu-Gi-Oh-MoreCards=1` turns into `Yu-Gi-Oh-Cards=1` by itself the first time you start the game.
- `MaxPacksPerPurchase` and the `Shiny` settings are still under `[Yu-Gi-Oh-Core]`.
- `PreserveUnavailableCards` is still under `[Yu-Gi-Oh-MoreCards]`. **That's on purpose,** the old name stays so that nobody's setting quietly switches off when they update, because off resets saved copies of cards from a mod that's switched off.

## If You Make Mods Or Plugins

- A mod's `mod.json` that says `"requires": ["Yu-Gi-Oh-MoreCards"]` still works, the loader follows the rename. Change it to `Yu-Gi-Oh-Cards` next time you're in there.
- If your own plugin looks up the DLL by name to call its `Cards_*` exports, it's now `Yu-Gi-Oh-Cards.dll`.
- A plugin you rename yourself can do the same thing: list the old name under `"replaces"` in the new plugin's manifest and your players get this same box.
