Welcome to the first step of modding Yu-Gi-Oh! Legacy of the Duelist: Link Evolution.

This covers the **PC version (Steam)** only — it's not tested, but it *should work for dumped Switch files* if you know where to look. This guide assumes you’re using the **WolfX** tool. If you haven't already, get the latest [Release](https://github.com/Arefu/Yu-Gi-Oh-Ex/releases), be sure to run from the **Release** folder! 

---

## Step 1: Open WolfX

Start up **WolfX** — it’s the main tool used for exploring and unpacking game data.

Look at the toolbar along the top:

![alt text](../.RES/WolfX_Tools_ExtractGame.png)
---

Once you have extracted the game, continue with:
Baby's First Mod – [Changing a Card’s Art](Changing-A-Card's-Art)

## Step 2: Extracting The Game

Select Extract Game, or use the `Ctrl+E` shortcut, then navigate to where Steam installs your games. Unless you’ve changed the install location, it’s usually:
>C:\Program Files (x86)\Steam\steamapps\common\Yu-Gi-Oh! Legacy of the Duelist Link Evolution\  

![WolfX -> Tools -> Extract Game Path](../.RES/WolfX_Tools_ExtractGamePath.png)

From there, select the `YGO_2020.toc` file, and click "Open".

![Yami-Yugi Extracting Files](../.RES/YamiYugi_ExtractingFiles.png)

You will then have to wait while WolfX's sister program Yami-Yugi extracts the content from the DAT file. You can find the extracted files in the same directory you ran WolfX from, inside the newly created YGO_2020 folder. Refer to [this](Game's-File-Strucutre-for-Content) page if you wish to know what each folder inside it is likely to contain.


## Step 2: Packing The Game


Select Pack Game, or use the `Ctrl+P` shortcut, then navigate to your extracted `YGO_2020` folder, it found in the same directory you launched WolfX from. 

![WolfX_Tools_PackingYgoFolder](../.RES/WolfX_Tools_PackingYgoFolder.png)

Click "Select Folder" with "YGO_2020" being the folder you're selecting.

![YamiYugi_PackingFiles](../.RES/YamiYugi_PackingFiles.png)

Then YamiYugi will start packing all files it finds ready for the game to use. 

![Explorer_CopyPackedFiles](../.RES/Explorer_CopyPackedFiles.png)

Copy the packed files to the game's directory.