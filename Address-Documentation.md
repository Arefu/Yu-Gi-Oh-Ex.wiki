Most of these are either taken from the Cheat Table that is a part of this repository, or found and documented inside the IDA Database I have of the game, they should be taken lightly and I might misinterpret their use, or meaning.


| Address | Name | Description |
|---|---|---|
| `0x140D29F1C` | g_isVSyncEnabled | Whether vSync is on or not |
| `0x140D31E60` | g_hWnd | *Unknown* |
| `0x14332D420` | g_hDlg | *Unknown* |
| `0x14332D450` | g_isWindowFullScreen | Is the game/window full-screen |
| `0x140D2A0D4` | g_iDefaultSwapChainWidth | Set as part of the game window setup |
| `0x140D2A0D8` | g_iDefaultSwapChianHeight | Set as part of the game window setup |
| `0x14332A344` | g_iGameLanguageID | Language ID from Game->Properties in Steam |
| `0x14278EF18` | g_iDuelStuck | *Unknown* |
| `0x140C91C48` | g_bOnPageFirst | Will go high once opening sequence is finished alongside a debug message |
| `0x14332A348` | g_bUseJpLogo | If >1 the JP Logo will be used instead of US on the opening screen |
| `0x140C8D1C9` | g_bEngineRules | 1 = 2020 / 0 = 2019 Engine Rules |
| `0x140C8D370` | g_iStartLifePoints | Determines the solo starting life points |
| `0x140C8D1EA` | g_bIsTutorialDuel | 1 = Yes / 0 = No will determine if duel is a tutorial |
| `0x1429275D8` | g_YGOInstance | [Global YGOInstance struct](https://github.com/Arefu/Yu-Gi-Oh-Ex/wiki/YGOInstance-Structure)|
| `0x14332A391` |  g_IsRunning | Is the game currently 'running' |
| `0x140C8D364` | YGO::DuelSetup::_DuelTimerIncrement | The "step" for the timer setup function, if >0 the timer is enabled. |
| `0x140C8D368` | YGO::Duel::g_DuelTimeLimt | The time limit value (milliseconds)
| `0x140C8D384` | g_iStartingPlayer | The player who will start the duel, 0 for Player, 1 for AI. |
