It might at first seem daunting to think you can mod the game, however I've tried to make my programs easier to use this time around, instead of nonsensical names I've opted to put all the program functionality in separate DLLs and essentially write my own event driven Form (WolfX) to integrate all of them. This page hopes to demonstrate how you accomplish various things using it.

Once Card Effects and Custom Card related information is documented and worked out how to do at a Detours level these tools will serve as a foundation for editing custom content that will be loaded/injected adjacently to the base game, more information on this will be provided as it is reverse engineered. You should not expect this tool to be the tool that is used to modify 'new content' only that is provided by the game.

***
 [Pre-compiled](https://github.com/Arefu/Yu-Gi-Oh-Ex/tree/main/Binaries) builds are now available as part of the repo, you will need to have the latest [VC++ Redistribs](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170) installed and the latest [.NET](https://dotnet.microsoft.com/en-us/). Please also ensure that you run the Yu-Gi-Oh_Launcher as Administrator as it may need the privileges to setup the Detours within the game. If you're having any issues running the builds I provide please submit an issue.

***

# WolfX - Downloading 

![image](https://github.com/user-attachments/assets/dd738d26-86ba-479a-939a-03cff53e535a)

Get the latest tested build here, you can also run copies in the `Binaries` folder, however those may contain issues or incomplete features. I would suggest using the Releases build as those will be marked for safe release that a feature I was working on is finished vs in development from the Binaries folder.

# WolfX - Setup

It is suggested to run the program as Administrator and, click "Tools" -> "Set Game Path" this will write the game's installation path to the registry. Then you should follow the section to extract the game's files. I would also highly suggest using the "Tools" -> "Load Game" option to prevent excess dialog boxes opening while using this tool, it has been designed to be isolated but interoperable with each component, as a result almost all buttons you press will ask you to open the specific files they need if you do not set this before doing anything.

# WolfX - Extracting the game

This is the first step to get access to all files referenced in this document, you will want to use WolfX as a front-end to extract the game context.
You're welcome to use Yami-Yugi directly from the command line, but if you're reading this chances are you're not up to speed on doing that just yet.

Open WolfX, then from the banner at the top of the screen click Tools -> Extract Game (Or press CTRL+E.), then navigate to where you've installed the game, choose the ***YGO_2020.dat***. You can find the extracted content in the directory you ran WolfX from.

https://github.com/user-attachments/assets/c994666c-7c4c-4ce5-8721-b6c06971b8e0

# WolfX - Opening / Previewing Cards

This feature is still considered under development and is currently only read-only.

Click on Open Cards from the Options menu when you are on the Card Manager tab, then open the Card_INDX_*.bin, where * is your chosen Language. (It can be chosen in the Tools menu) The default location is `YGO_2020\bin\CARD_Indx_*.bin"`, you will be then prompted to open the image bust file, as this program hasn't yet had support for loading the uncensored card art you will need to choose `2020.full.illust_j.jpg.zib` not `2020.full.illust_a.jpg.zib`, the default location is `YGO_2020\2020.full.illust_j.jpg.zib`.

https://github.com/user-attachments/assets/ea184a88-5ae1-4f76-abb8-3193a8ac9b42

# WolfX - Managing ZIB Files

The game uses ZIB files as a way of flat packing a bunch of files as a sub-archive of the massive DAT file. If you use the Archive Manager tab in WolfX you are able to view/extract/pack content back into the archive for the game to use, I highly suggest not using picture previews to load the large zib with all card art, your computer will suffer. If you click on "Open" you will be prompted to open a ZIB. Choose your desired one. The default location for all the game uses is in the base of `YGO_2020`.

https://github.com/user-attachments/assets/0d457c99-83e7-472b-b5ed-35701c3a7220

When you are wanting to pack a ZIB file, the programs expect the folder to start with a `!` and end with `.zib`, you don't need to load one in order to repack an already extracted archive, but you _do_ need to load an archive to extract it. 

# WolfX - Dfymoo Files

These files are to aid the game in splitting up one large PNG into numerous smaller ones sort of like how a sprite-sheet of yesteryear would have worked. This editor isn't super easy to use, but it is simple. You open the DFYMOO and once opened in the original window you will have the DFYMOO Pos and Size, adjust these values to wrap the pink box around the object you want chopped out for the name you selected. The majority of DFYMOO files are in the `YGO_2020\pdui` folder, but there are a few scattered in subfolders they should be treated all the same.

https://github.com/user-attachments/assets/1ae24031-3afe-440c-98ee-15838eea6e63


# WolfX - BND / String Files 

This area of the program again is currently not complete, it is supposed to handle credits and save files back, my testing shows me that should work, but don't expect credit parsing to work right away. You can find all the normal BND files in `YGO_2020\strings`. 

https://github.com/user-attachments/assets/1d08cd09-def5-455f-994b-ca813fa4bcf7


