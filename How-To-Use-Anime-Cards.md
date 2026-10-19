You might be like me and have fond memories of the Yu-Gi-Oh anime, and as a result want to go back to a time where you had anime inspired cards.
<img width="370" height="540" alt="image" src="https://github.com/user-attachments/assets/ee5915d6-e4b8-43ac-aa6a-bff616f4ed93" />

This is possible using these tools, first off ensure you have the [latest Canary release](https://github.com/Arefu/Yu-Gi-Oh-Ex/archive/refs/heads/main.zip), I don't often do version control so patches may take a few weeks to end up as a tagged release. Extract this ZIP to anywhere you would like to run the game from. If you do not own the game on Steam, or have moved it out of the normal install location without getting Steam to do so; be sure to check out the home page for what [Launcher does](https://github.com/Arefu/Yu-Gi-Oh-Ex/wiki) to find where the game is installed.

<img width="679" height="631" alt="image" src="https://github.com/user-attachments/assets/829a5d0c-0276-443c-9f20-b428f79df4c3" />
Navigate into `Binaries\Release` for simplicity, we will also remove the other all other non-essential plug-ins to this guide. Go into the Plugins folder, and remove the `YGO-Ex` folder, you should also remove `Yu-Gi-Oh-Effects.dll`, `Yu-Gi-Oh-GUI.dll`, `Yu-Gi-Oh-MoreCards.dll`, `Yu-Gi-Oh-PatchMeOut.dll`, and finally `Yu-Gi-Oh-Tracer.dll` - all of these plugins serve a purpose not relevant to us. 
<img width="658" height="146" alt="image" src="https://github.com/user-attachments/assets/a1b81899-8f9d-4162-b5e1-1466b2ac0a96" />

You should be left with those three files. Navigate to the root of the ZIP again, and go into the `Mods` folder and go into `Anime Frames` and copy the YGO_2020 folder, paste it into your game's installation directory like so
<img width="729" height="630" alt="image" src="https://github.com/user-attachments/assets/3e258343-f310-4f5a-88c5-f62c586b190a" />


Create/Open a file called "Config.ini" in this directory, and put the following content:

```
[Yu-Gi-Oh-BetterLoad]
LooseLoading=1
Folder=YGO_2020
```
```
[Yu-Gi-Oh-AnimeCards]
CustomAtkX=135.0
CustomAtkY=507.0
CustomDefX=250.0
CustomDefY=500.0
AtkTextScale=2.5
DefTextScale=2.5
CardArtScale=1.3
CardArtOffsetX=0.0
CardArtOffsetY=-50.0
```

If you already have these sections, remove them, and put this in. You can read more in [Archiveless Loading](https://github.com/Arefu/Yu-Gi-Oh-Ex/wiki/Archiveless-Loading) for what BetterLoad is doing, and [Tools Documentation](https://github.com/Arefu/Yu-Gi-Oh-Ex/wiki/Tools-Documentation) for any other config flags you might find useful.


Now return to the extracted ZIP again, and go back into `Binaries\Release` and open Yu-Gi-Oh_Loader. This will open a command window with various logs that is happening in the game. You will see warnings about missing files, this is an expected warning as we are only overriding the card frame cards and the rest are falling back to be loaded from the game's default DAT file.
<img width="972" height="513" alt="image" src="https://github.com/user-attachments/assets/39a269bb-beb4-473d-bfc5-af89c3d63126" />


If everything has worked to this point, you should see an informative loading message saying the anime frames were foudn on disk
<img width="669" height="147" alt="image" src="https://github.com/user-attachments/assets/d8c93e29-d867-4701-b784-1ed84257f6ae" />


Then now when you go into a duel or desck edit, you will see the anime card frames
<img width="1884" height="737" alt="image" src="https://github.com/user-attachments/assets/43c3bdb9-b2d7-4a47-8241-baeabee750af" />


*Yeah, currently spacing is off, I haven't bothered to get that fully working, and some cards are missing their anime frame types, but this is a WIP and demonstration of it being done*