There appears to be a sort of "effect builder" that goes through an assortment of lists and conditional checks to ensure that effects are able to resolve, information is currently in the early stages of understanding and documenting, expect issues and inconsistencies of understanding.

I would like to also thank "Very Sleepy Anna" on Discord for the massive amount of work they put into this stuff using HxD. It has helped my understanding beyond words even if they won't accept proper credit I am still putting them here as a thank you for the help.

***

This table is a basic layout of "lists" and "maps" of various effects, it is how the game seemingly bundles card effects together to ensure certain things happen on certain in game events, like can only activate during draw phase etc. All sizes are sourced from IDA+1, and names may change.

It should be assumed if additional cards want to use this effect they will need to be either a part of this list, or do a similar check to what the game does to expect the same behavior.

Once the region of the program dedicated to effect Lists and Tables is completely documented I hope to be able to extend lists with additional cards and apply the [C.R.U.D](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) philosophy to them.

| Start | Size | Name |
|---|---|---|
| `0x140ACCAD0` | 320 | [YGO::Effects::CardsThatRequireThreeMonstersToFusionSummon](https://github.com/Arefu/Yu-Gi-Oh-Ex/wiki/Card-Effect-%E2%80%90-Cards-That-Require-Three-Monsters-To-Fusion-Summon) |
| `0x140ACD4D0` | 11 | [YGO::Effects::CardsThatRequireFourPlusMonstersToFusionSummon](https://github.com/Arefu/Yu-Gi-Oh-Ex/wiki/Card-Effect-%E2%80%90-Cards-That-Require-Four-or-More-Monsters-To-Fusion-Summon) |
| `0x140ACD778` | 22 | [YGO::Effects::CardsThatPreventChangeOfBattlePosition](Cards-That-Relate-to-Change-of-Battle-Position) |
| `0x140ACD7A4` | 2 | *Not Named Currently* |
| `0x140ACD7A8` | 22 | YGO::Effects::CardsThatDisallowSpecialSummonAfterActivation |
| `0x140ACD7D0` | 32 | YGO::Effects::CannotBeDestroyedByEffect |
| `0x140ACE000` | 54 | [YGO::Effects::Spell_or_Trap_ThatActsLikeAmonster](Card-Effects-‐-Spells-or-Traps-That-Act-Like-A-Monster) |
| `0x140ACEF20` | 138 | YGO::Effects::OnEquipMonsterGainAtkOrDef |
| `0x140ACF260` | 12 | YGO::Effects::MonsterThatActsAsEquipToGainAtkOrDef |
| `0x140ACF2E0` | 220 | [YGO::Effects::XYZSummonRequirements](https://github.com/Arefu/Yu-Gi-Oh-Ex/wiki/Card-Effect-%E2%80%90-XYZ-Summon-List) |
| `0x140ACF808` | 16 | YGO::Effects::MakeMonsterActLikeTunerOnEffect |
| `0x140B15110` | 470 | [YGO::Effects::CardID_WithNumberOfCardsToDraw](https://github.com/Arefu/Yu-Gi-Oh-Ex/wiki/Card-ID-With-Number-of-Cards-to-Draw) |

---

For most effects, there are functions, this table aims to not compile the, but serve as a point of understanding, refinements will be made as more are discovered, as these are just in a struct in the .TEXT region, so they're not intended to be ran as is, expected parameters are missing. 

You can read the table like so;  
`Address` - The offset in the game's EXE where this function starts.  
`Effect` - Description of what takes part in game when you have this effect.  
`Information` - Ideally I aim to have one page per effect sort to describage usage, and how you can call it.

| Address | Effect | Information |
|  ---   |  ---   |  ---   |
| `0x14016D5A0` | Search your Deck | |
| `0x14015E570` | Alter Opponent Life Points | [0x14015E570](0x14015E570) |