There are two options presented when you want to make plugins for these tools. The [Yu-Gi-Oh-Ex](https://github.com/Arefu/Yu-Gi-Oh-Ex/tree/main/Dependencies/Yu-Gi-Oh-Ex) project exists to expose most things that I am aware of inside the game. You are welcome to use these exports in your own program but if you are wanting to add them to work alongside my tools this page highlights important things to keep in mind.

## Yu-Gi-Oh_Loader Plugins

These plugins should be very simple. The Yu-Gi-Oh_Loader is a very primitive wrapper around the Detours ``CreateProcessWithDllsEx`` function that will scan the "*Plugins*" directory within the current folder.

It will also create the Config.ini folder at the root of the Game's directory if it doesn't exist. This file can be used by either plugin sort, but they should check for Read/Write locking to ensure the game isn't held up waiting for the file to be unlocked because a plugin is writing to it.

These plugins **should not** hook the DirectX present function if working alongside Yu-Gi-Oh-GUI as that plugin exposes the ability to draw your own Dear-ImGui through it.

They will also need to ensure that they Export a Function at [ordinal one](https://github.com/microsoft/detours/wiki/DetourCreateProcessWithDlls#remarks). If this function not exported the Game will not load.

These DLLs are also loaded and thus executed before any of the game has loaded, so if you are wanting to hook calls that happen inside the game early you will want to use this approach.

## Yu-Gi-Oh-GUI Plugins

These plugins can be as complex as you want them to be. Yu-Gi-Oh-GUI is shipped alongside the Yu-Gi-Oh_Loader and exposes multiple things to allow programs to not only draw their own Dear Im-Gui window, but also setup their own Detours.

There are **_3 Functions_** you MUST export in order for the DLL to be successfully loaded by Yu-Gi-Oh-GUI. They should be put in the `Plugins\YGO-Ex` Folder. They will NOT operated as expected if you leave them in the Plugins folder.

1. SetContext
The DLL should export SetContext and have a parameter for the ImGui Context it is to set internally. This is used so the DLL is able to draw to the already created Context.

2. ProcessWindow
The DLL should export ProcessWindow, this function is called inside the hooked Present function inside Yu-Gi-Oh-GUI for each loaded DLL so your window will be updated alongside the rest thus processing should not be done inside this function or if it needs to be done, keep it light otherwise the application will hang.

3. ProcessDetours
This function is only called when the "Load Plugins" button is clicked inside the "Yu-Gi-Oh-GUI" window. Your DLL should export and implement all Detours within this function.


These DLLs are loaded once the user clicks "Load Plugins", there will be an option to allow automatically loading plugins at a later date, this however, will still mean these plugins will at the earliest be loaded upon the hooking and implementation of the Yu-Gi-Oh-GUI hooked Present function.

***


### Notes

Be mindful of the fact there may be other DLLs in memory writing or reading what you're accessing so keep in mind to be safe when being unsafe with your code.\ The Yu-Gi-Oh-GUI PluginManager reads from the Config.ini file at the game's directory and expects a KVP Value of ``PluginsPath`` being set to the last location of the Yu-Gi-Oh_Loader launch location. If your plugin is not loading as expected, ensure that this value is set correctly. It should also be in the ``[Yu-Gi-Oh-GUI]`` section.