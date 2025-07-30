Welcome to the first step of modding Yu-Gi-Oh! Legacy of the Duelist: Link Evolution.

This covers the **PC version (Steam)** only — it's not tested, but it *should work for dumped Switch files* if you know where to look. This guide assumes you’re using the **WolfX** tool. If you haven't already, get the latest [Release](https://github.com/Arefu/Yu-Gi-Oh-Ex/releases), be sure to run from the **Release** folder! 

---

## 🔧 Step 1: Open WolfX

Start up **WolfX** — it’s the main tool used for exploring and unpacking game data.

Look at the toolbar along the top:

![WolfX -> Tools -> Extract Game](.RES/WolfX_Tools_ExtractGame.png)

Click the **"Extract Game"** button, you can also use the shortcut as seen `Ctrl+E`

---

## 📁 Step 2: Find Your Game Folder

Navigate to where Steam installs your games. Unless you’ve changed the install location, it’s usually:
>C:\Program Files (x86)\Steam\steamapps\common\Yu-Gi-Oh! Legacy of the Duelist Link Evolution\  

![WolfX -> Tools -> Extract Game Path](.RES/WolfX_Tools_ExtractGamePath.png)

From there, select the `YGO_2020.toc` file, and click "Open".

![Yami-Yugi Extracting Files](.RES/YamiYugi_ExtractingFiles.png)

You will then have to wait while WolfX's sister program Yami-Yugi extracts the content from the DAT file. You can find the extracted files in the same directory you ran WolfX from, inside the newly created YGO_2020 folder. Refer to [this](Game's-File-Strucutre-for-Content) page if you wish to know what each follder inside it is likely to contain.

Continue with:  
Baby's First Mod – [Changing a Card’s Art](Changing-A-Card's-Art)