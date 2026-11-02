Starting at `0x140ACD4D0` there is a list of 11 Cards that require 4 or more Monsters to Summon, they are not all targeting direct cards, some use Attributes and types. There are two interpretations of the struct that you can use to represent them depending on which one you're wishing to use. It should be treated like the [Card Effect ‐ Cards That Require Three Monsters To Fusion Summon](https://github.com/Arefu/Yu-Gi-Oh-Ex/wiki/Card-Effect-%E2%80%90-Cards-That-Require-Three-Monsters-To-Fusion-Summon) list, but instead has 4 or more monsters, E.G. [Five-Headed Dragon](https://yugipedia.com/wiki/Five-Headed_Dragon) requires 5 [Dragon](https://yugipedia.com/wiki/Dragon) Monsters.

Much like the 3 Monster List, there are the two assumed structs, they can have a third where it is a mix of expected card and type, for cleanliness we're not going to show that one since the expected type could be any one of the required targets.

Needs Specific Cards:
```cpp
struct YGO::Effects::CardsThatRequireFourPlusMonstersToFusionSummon
{
  Cards Summons;
  Cards _TargetOne;
  Cards _TargetTwo;
  Cards _TargetThree;
  Cards _TargetFour;
  Cards _TargetFive;
};
```

Needs Specific Attributes:
```cpp
struct YGO::Effects::CardsThatRequireFourPlusMonstersToFusionSummon
{
  Cards Summons;
  __int16 _TargetOne;
  __int16 _TargetTwo;
  __int16 _TargetThree;
  __int16 _TargetFour;
  __int16 _TargetFive;
};
```


If you're unsure what a Requirement means, check out the [material codes](https://github.com/Arefu/Yu-Gi-Oh-Ex/blob/main/docs/EffectSystem.md#36-fusion-materials-generic-codes-combined-materials-recipes-from-card-text-2026-10-02), or the [Cards](https://github.com/Arefu/Yu-Gi-Oh-Ex/blob/main/Dependencies/Yu-Gi-Oh-Ex/Cards.h) list.

E.G. 1 Is a [Dragon](https://yugipedia.com/wiki/Dragon) Monster.
| Address |  Summons | Requirement #1 | Requirement #2 | Requirement #3 | Requirement #4 | Requirement #5 |
|   ---   |    ---   |     ---      |       ---      |       ---      |       ---      |       ---      |  
 | `0x140ACD4D0` | Five_Headed_Dragon | 1 | 1 | 1 | 1 | 1 |
 | `0x140ACD4DC` | Elemental_HERO_Electrum | 18A6 | 18A7 | 18A8 | 18F9 | 0 |
 | `0x140ACD4E8` | Super_Vehicroid___Stealth_Union | 1A57 | 1A4F | 18F3 | 1A55 | 0 |
 | `0x140ACD4F4` | Elemental_HERO_Divine_Neos | 7A | 6F | 7E | 9C | 9C |
 | `0x140ACD500` | Barbaroid_the_Ultimate_Battle_Machine | 61 | 61 | 61 | 61 | 61 |
 | `0x140ACD50C` | Chaos_Ancient_Gear_Giant | 74 | 74 | 74 | 74h | 0 |
 | `0x140ACD518` | Supreme_King_Z_ARC | 5B | 4C | 5C | 5Dh | 0 |
 | `0x140ACD524` | Cyberdarkness_Dragon | 1A7 | 1A7 | 1A7 | 1A7 | 1A7 |
 | `0x140ACD530` | Rainbow_Overdragon | 82 | 82 | 82 | 82 | 82h |
 | `0x140ACD53C` | Quintet_Magician | 12 | 12 | 12 | 12 | 12h |
 | `0x140ACD548` | Elemental_HERO_Cosmo_Neos | 19FD | 61 | 61 | 61 | 0 |