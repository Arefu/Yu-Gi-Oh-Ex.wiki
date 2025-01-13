Some tools may expect things in certain places, this isn't a how to use them, more to help you work out why something is happening that you might not expect.

Due to the haphazard nature of my development style to say the least ~~I have decided to not bother with a default config maker in any program, instead I will try to jot the ones down here that are noteworthy that might cause annoyance to some users if shipped by default~~. I have changed my mind! WolfX now has a basic Config Editor that will expose the options I create in my tools, I might not update this table or code for WolfX often enough to keep up with what I add, so you should be sure to check out the Source of any given program to see if it uses a Config Parser Class.


https://github.com/user-attachments/assets/16965a1d-68f5-43ab-a08b-d37f8903d93c


You you should have the `Config.ini` file where the game is installed. E.G. `C:\Program Files (x86)\Steam\steamapps\common\Yu-Gi-Oh! Legacy of the Duelist Link Evolution`.

The Plugin is the name of the section for the INI file, E.G. Yu-Gi-Oh-GUI is [Yu-Gi-Oh-GUI].

| Name | Values | Description | _Plugin_
|---|---|---|---|
|PluginsPath| String | This should be where the WolfX tools are being executed from, Yu-Gi-Oh_Launcher _should_ set this **IT IS MANDATORY** | Yu-Gi-Oh-GUI |
|AutoLoadPlugins| BOOL | If you want Yu-Gi-Oh-GUI to automatically load plugins | Yu-Gi-Oh-GUI |
|Speed | INT | Desired Speed Hacks default Speed | Yu-Gi-Oh-SpeedHacks |
|NoAnimations | INT | Disable Duel Phase Animations | Yu-Gi-Oh-SpeedHacks |
|FreeStore| BOOL | Disables Charging for Card Shop | Yu-Gi-Oh-PatchMeOut |
|NoBan| BOOL | Disables PDLimits | Yu-Gi-Oh-PatchMeOut |
|AutoPause| BOOL | Stops the game pausing on loss of focus | Yu-Gi-Oh-PatchMeOut |
|UseJP| BOOL | Forces the JP Logo on title screen (does not set font) disabled by default. | Yu-Gi-Oh-PatchMeOut |
| NoJanken | BOOL | Disables the Rock, Paper, Scissor, mini-game to decide who starts a duel | Yu-Gi-Oh-PatchMeOut |
| PlayerOneStart | BOOL |  Will determine if P1 always starts, or if it's AI. You should have this set to `0` if you want the AI to start. | Yu-Gi-Oh-PatchMeOut |
|Archive| STRING | Tells the game which Archive to use, E.G. YGO_2020, or say, if you wanted to have [Requiem](https://www.nexusmods.com/yugiohlegacyoftheduelistlinkevolution/mods/2) installed alongside the vanilla game, or another visual overhaul you can change this to match what you call the TOC/DAT files.| Yu-Gi-Oh-BetterLoad |

