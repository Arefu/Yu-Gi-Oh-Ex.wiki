# Archiveless Loading

Archiveless Loading AKA. lossless loading is my way of describing where you run the game from the extracted version of the game instead of the `dat` file that typically is used. The `toc` is stilled loaded and as a result anything listed in it is presumed to be loaded by the game, and thus would be considered loadable through this method. In effect, it is a hook of the function that loads files by their name, intercepts it, and returns a buffer of the same file, but from a folder.

_This guide would mostly only be useful for modders or people wanting to quickly edit content_

To enable this feature be sure to be using the [latest release](https://github.com/Arefu/Yu-Gi-Oh-Ex/archive/refs/heads/main.zip), once you have it, extract it somewhere.

If you own the game on Steam, you can continue, if not, refer to the Wiki's [home page](wiki).

Step 2: Currently there is no way to reasonably manage what plugins load, so for now, go into the Binaries\Release\Plugins directory, and delete everything but Yu-Gi-Oh-Console.dll and Yu-Gi-Oh-BetterLoad.dll, including the YGO-Ex folder. I'd suggest trying to open Yu-Gi-Oh_Loader.exe now just to make sure it is all okay, so you can ping me at this step. If it doesn't please either open an Issue here, or contact me on the Requiem Discord.

Step 3: Go to the Game's directory, and either Create/Open Config.ini, and create the following section in the file:

> [Yu-Gi-Oh-BetterLoad]

> LooseLoading=1

You might have other things in there if you've messed with stuff in the past from me, that's fine, you can leave that there, if you're using a cracked copy of the game, you should be able to add this to a file used by them if they do with no issue.

Finally, you will want to have a copy of the extracted game in the game's directory called YGO_2020. Then, when you launch Yu-Gi-Oh_Loader.exe, it should show you that it's loading stuff from that archive.

# Troubleshooting

1: If you get an error about effects, you're running with Yu-Gi-Oh-Effects.dll which has some broken code currently that I won't ship, it was a thought experiment that I've put on hold. As per me. Don't do anything useful for ages then pop back with a random feature.
2: If you get nothing form Yu-Gi-Oh_Launcher.exe You're not likely running a Steam copy or your game hasn't registered in the Registry, launch WolfX in the Tools directory and go File->Set Path I think I called it, then do the prompts.
3: You might get an assert when you reach the title screen, check Config.ini for AutoLoadPlugins set to 1 make it a zero, or remove the line.
4: You should get errors in the console if the game can't do something, hopefully it will make sense, the folder needs to be called YGO_2020, it does not work with Archive being whatever, it is static currently.
5: contact me for other issues, I don't think you should since if you use my stuff the way I made it, it's hard to purposely go off rails without knowing you're breaking something.
