Some tools may expect things in certain places, this isn't a how to use them, more to help you work out why something is happening that you might not expect.

Due to the haphazard nature of my development style to say the least ~~I have decided to not bother with a default config maker in any program, instead I will try to jot the ones down here that are noteworthy that might cause annoyance to some users if shipped by default~~. I have changed my mind! WolfX now has a basic Config Editor that will expose the options I create in my tools, I might not update this table or code for WolfX often enough to keep up with what I add, so you should be sure to check out the Source of any given program to see if it uses a Config Parser Class.


https://github.com/user-attachments/assets/16965a1d-68f5-43ab-a08b-d37f8903d93c


You you should have the `Config.ini` file where the game is installed. E.G. `C:\Program Files (x86)\Steam\steamapps\common\Yu-Gi-Oh! Legacy of the Duelist Link Evolution`.

The Plugin is the name of the section for the INI file, E.G. Yu-Gi-Oh-GUI is [Yu-Gi-Oh-GUI].

This table only has the older, noteworthy ones. WolfX's Config Editor (`Tools -> Config Editor`) has every setting of every plugin with a description, and the [Feature Glossary](https://github.com/Arefu/Yu-Gi-Oh-Ex/blob/main/GLOSSARY.md) says what each plugin does. A mod can also bring its own `Config.ini`, so you don't edit yours for it.

| Name | Values | Description | _Plugin_
|---|---|---|---|
|PluginsPath| String | This should be where the WolfX tools are being executed from, Yu-Gi-Oh_Launcher _should_ set this **IT IS MANDATORY** | Yu-Gi-Oh-Core |
|Speed | INT | Desired Speed Hacks default Speed | Yu-Gi-Oh-SpeedHacks |
|NoAnimations | INT | Disable Duel Phase Animations | Yu-Gi-Oh-SpeedHacks |
|NoMovies| INT | Disable Movie Animations | Yu-Gi-Oh-SpeedHacks |
|PauseInBackground| BOOL | Pause the game when its window loses focus (off by default = it keeps running). Was AutoPause in PatchMeOut | Yu-Gi-Oh-Core |
|JapaneseVersion| BOOL | Acts as the Japanese release (the JP logo and Japanese-only text layouts). Was UseJP in PatchMeOut | Yu-Gi-Oh-Core |
|ModConfig| BOOL | On by default: switched-on mods can set plugin settings from their own Config.ini, so you don't edit yours. 0 = only your Config.ini is read | Yu-Gi-Oh-Core |
| NoJanken | BOOL | Disables the Rock, Paper, Scissor, mini-game to decide who starts a duel | Yu-Gi-Oh-PatchMeOut |
| StartingLP | INT | Determines the starting LP of each player in a SP Duel. | Yu-Gi-Oh-PatchMeOut |
|Archive| STRING | Tells the game which Archive to use, E.G. YGO_2020, or say, if you wanted to have [Requiem](https://www.nexusmods.com/yugiohlegacyoftheduelistlinkevolution/mods/2) installed alongside the vanilla game, or another visual overhaul you can change this to match what you call the TOC/DAT files.| Yu-Gi-Oh-Core |
| AllowMultiInstance | BOOL | Removes the Mutex Call in WinMain, you can have as many instances open as you like. | Yu-Gi-Oh-Core |
| LooseLoading| BOOL | Lets you run the game from a folder not the DAT | Yu-Gi-Oh-Core |
| FolderName| STRING | The name of the folder you want to run from (was `Folder` in the old BetterLoad plugin) | Yu-Gi-Oh-Core |
| LoadOrder | String | Determines which order to inject DLLs^ | Yu-Gi-Oh-Loader |


^ Likely doesn't actually do much as Detours creates the process in a suspended state and waits for all DLLs to be injected before resuming, however, might come in handy one day if someone else does stuff that requires a DLL to load other DLLs or significant changes in future require it.


## Yu-Gi-Oh-Console's Logging Feature

Yu-Gi-Oh-Console has got a little bit of a face lift recently, I've been thinking of doing it for awhile, and instead of working on fun stuff I'm doing easy things. This is more a QoL feature, as eventually I plan on exposing all the configs above, and some game variables to it and allow you to tweak values at runtime

Any program wishing to use, I'd suggest using this basic code.
```cpp
#define MODULE_NAME "<MODULE NAME>"
void _WriteLog(std::string Message, std::string Module, int LogLevel){}
void (*WriteLog)(std::string Message, std::string Module, int LogLevel) = _WriteLog;
void SetupLogger()
{
	WriteLog = (void (*)(std::string, std::string, int))GetProcAddress(GetModuleHandleA("Yu-Gi-Oh-Console.dll"), "WriteLog");
	if (WriteLog == nullptr)
	{
		WriteLog = _WriteLog;
	}
}
```

You can then call `WriteLog` with the Message you want, the Module it's coming from, E.G. `Yu-Gi-Oh-MoreCards`, and then the Message Level, valid values are 0 for Info (Light Blue), 1 for Warn (Light Yellow), and 2 for Error (Light red).


