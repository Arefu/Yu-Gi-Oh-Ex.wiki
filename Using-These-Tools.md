It might at first seem daunting to think you can mod the game, however I've tried to make my programs easier to use this time around, instead of nonsensical names I've opted to put all the program functionality in separate DLLs and essentially write my own event driven Form (WolfX) to integrate all of them.

Once Card Effects and Custom Card related information is documented and worked out how to do at a Detours level these tools will serve as a foundation for editing custom content that will be loaded/injected adjacently to the base game, more information on this will be provided as it is reverse engineered.

***
 [Pre-compiled](https://github.com/Arefu/Yu-Gi-Oh-Ex/tree/main/x64) builds are now available as part of the repo, you will need to have the latest [VC++ Redistribs](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170) installed and the latest [.NET](https://dotnet.microsoft.com/en-us/). Please also ensure that you run the Yu-Gi-Oh_Launcher as Administrator as it may need the privileges to setup the Detours within the game.

***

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

