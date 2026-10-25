You might be like me and have fond memories of the Yu-Gi-Oh anime, and as a result want to go back to a time where you had anime inspired cards.
<img width="370" height="540" alt="image" src="https://github.com/user-attachments/assets/ee5915d6-e4b8-43ac-aa6a-bff616f4ed93" />

This is possible using these tools, first off ensure you have the [latest Canary release](https://github.com/Arefu/Yu-Gi-Oh-Ex/archive/refs/heads/main.zip), I don't often do version control so patches may take a few weeks to end up as a tagged release. Extract this ZIP to anywhere you would like to run the game from. If you do not own the game on Steam, or have moved it out of the normal install location without getting Steam to do so; be sure to check out the home page for what [Launcher does](https://github.com/Arefu/Yu-Gi-Oh-Ex/wiki) to find where the game is installed.

<img width="679" height="631" alt="image" src="https://github.com/user-attachments/assets/829a5d0c-0276-443c-9f20-b428f79df4c3" />
Navigate into `Binaries\Release`. You don't need to remove any plugins any more, just make sure `Yu-Gi-Oh-AnimeCards` is switched on (in game under Help & Options > Plugins, or in WolfX's Config Editor).

Now install the mod: copy the `Anime Frames` folder from the ZIP's `Mods` folder into your game's `Mods` folder (so you have `<game>\Mods\Anime Frames\mod.json`), then open `Binaries\Release\Tools\ModManager.exe` and tick **Anime Frames** on. Mods are off until you switch them on.


You **don't** need to touch your `Config.ini`. The mod brings its own settings (its `Config.ini`, which moves the ATK/DEF text and the art to fit the frames), and Yu-Gi-Oh-Core uses them instead of yours while the mod is on. Switch the mod off and your own settings come back.

If you want to tweak where things sit, edit `Mods\Anime Frames\Config.ini`, or in WolfX use `File -> Edit a mod`, pick Anime Frames, then `Tools -> Config Editor`. The [Feature Glossary](https://github.com/Arefu/Yu-Gi-Oh-Ex/blob/main/GLOSSARY.md#mod-settings-configini) has the details, and [Tools Documentation](https://github.com/Arefu/Yu-Gi-Oh-Ex/wiki/Tools-Documentation) has other config flags you might find useful.


Now return to the extracted ZIP again, and go back into `Binaries\Release` and open Yu-Gi-Oh_Loader. This will open a command window with various logs that is happening in the game. You will see warnings about missing files, this is an expected warning as we are only overriding the card frame cards and the rest are falling back to be loaded from the game's default DAT file.
<img width="972" height="513" alt="image" src="https://github.com/user-attachments/assets/39a269bb-beb4-473d-bfc5-af89c3d63126" />


If everything has worked to this point, you should see an informative loading message saying the anime frames were foudn on disk
<img width="669" height="147" alt="image" src="https://github.com/user-attachments/assets/d8c93e29-d867-4701-b784-1ed84257f6ae" />


Then now when you go into a duel or desck edit, you will see the anime card frames
<img width="1884" height="737" alt="image" src="https://github.com/user-attachments/assets/43c3bdb9-b2d7-4a47-8241-baeabee750af" />


*Yeah, currently spacing is off, I haven't bothered to get that fully working, and some cards are missing their anime frame types, but this is a WIP and demonstration of it being done*