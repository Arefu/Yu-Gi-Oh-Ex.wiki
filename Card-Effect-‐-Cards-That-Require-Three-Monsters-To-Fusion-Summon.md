Starting at `0x140ACCAD0` until `0x140ACD4C8` there is a list of 320 Cards that require more then 3 Monsters to Summon, they are not all targeting direct cards, some use Attributes and types. There are two interpretations of the struct that you can use to represent them depending on which one you're wishing to use.

Check [Cards](https://github.com/Arefu/Yu-Gi-Oh-Ex/blob/main/Dependencies/Yu-Gi-Oh-Ex/Cards.h) for what means what.

Needs Specific Cards:
```cpp
struct YGO::Effects::CardsThatRequireThreeMonstersToFusionSummon
{
  Cards Summons;
  Cards _TargetOne;
  Cards _TargetTwo;
  Cards _TargetThree;
};
```

Needs Specific Attributes:
```cpp
struct YGO::Effects::CardsThatRequireThreeMonstersToFusionSummon
{
  Cards Summons;
  __int16 _TargetOne;
  __int16 _TargetTwo;
  __int16 _TargetThree;
};
```

*** 

The game has the following table in the relative locations in memory, if you're wishing to change a Monster's criteria for fusion summoning, I presume you should do it here.

| Address |  Summons | Requirements |
|   ---   |    ---   |     ---      |  
| 140ACCAD0 | TF_SIX_Centaur_Mina | 0E7Dh, 0E7Eh, 0 | 
| 140ACCAD8 | TF_SIX_Cenozoic_Fossil_Knight_Skullger | 47h, 61h, 0 | 
| 140ACCAE0 | TF_SIX_Mesozoic_Fossil_Knight_Skullknight | 47h, 61h, 0 | 
| 140ACCAE8 | TF_SIX_Battle_Fusion | 47h, 61h, 0 | 
| 140ACCAF0 | TF_SIX_Final_Fusion | 47h, 61h, 0 | 
| 140ACCAF8 | TF_SIX_Satellite_Laser_X_06S_Balsam | 12ACh, 12ACh, 12ACh | 
| 140ACCB00 | Flame_Swordsman | 1034h, 10CBh, 0 | 
| 140ACCB08 | Zombie_Warrior | 0FBEh, 100Ah, 0 | 
| 140ACCB10 | Gaia_the_Dragon_Champion | 0FCCh, 0FCDh, 0 | 
| 140ACCB18 | Karbonala_Warrior | 1046h, 1047h, 0 | 
| 140ACCB20 | Thousand_Dragon | 0FB6h, 0FAAh, 0 | 
| 140ACCB28 | Barox| 106Fh, 0FABh, 0 | 
| 140ACCB30 | Rabid_Horseman| 0FC0h, 1001h, 0 | 
| 140ACCB38 | Kamionwizar | 0FA8h, 100Eh, 0 | 
| 140ACCB40 | Charubin_the_Fire_Knight| 1039h, 1078h, 0 | 
| 140ACCB48 | Darkfire_Dragon | 1043h, 106Eh, 0 | 
| 140ACCB50 | Fusionist | 1076h, 10C0h, 0 | 
| 140ACCB58 | Flame_Ghost | 0FBEh, 109Ah, 0 | 
| 140ACCB60 | B_Skull_Dragon | 0FBCh, 0FF8h, 0 | 
| 140ACCB68 | Roaring_Ocean_Snake | 1129h, 122Dh, 0 | 
| 140ACCB70 | Rare_Fish | 1063h, 10A1h, 0 | 
| 140ACCB78 | Mavelus | 0FB3h, 100Bh, 0 | 
| 140ACCB80 | Dragoness_the_Wicked_Knight | 1052h, 10CEh, 0 | 
| 140ACCB88 | Labyrinth_Tan | 1142h, 11A6h, 0 | 
| 140ACCB90 | Blue_Eyes_Ultimate_Drago | 0FA7h, 0FA7h, 0FA7h | 
| 140ACCB98 | Bickuribo | 1005h, 101Eh, 0 | 
| 140ACCBA0 | Giltia_the_D_Knigh | 1092h, 10BEh, 0 | 
| 140ACCBA8 | Metal_Drago | 11D3h, 11D7h, 0 | 
| 140ACCBB0 | Kaiser_Drago | 0FADh, 1201h, 0 | 
| 140ACCBB8 | Deepsea_Shar | 115Dh, 11C5h, 0 | 
| 140ACCBC0 | Aqua_Drago | 1201h, 1218h, 112Fh | 
| 140ACCBC8 | Kaminari_Attac | 1132h, 11BFh, 0 | 
| 140ACCBD0 | Punished_Eagl | 1222h, 11C0h, 0 | 
| 140ACCBD8 | Crimson_Sunbir | 1023h, 1178h, 0 | 
| 140ACCBE0 | Soul_Hunte | 103Bh, 11D6h, 0 | 
| 140ACCBE8 | Vermillion_Sparro | 103Dh, 10C9h, 0 | 
| 140ACCBF0 | Pragtica | 11E0h, 122Ah, 0 | 
| 140ACCBF8 | Flower_Wol | 0FE7h, 11DDh, 0 | 
| 140ACCC00 | Musician_King | 11E4h, 120Ah, 0 | 
| 140ACCC08 | Cyber_Sauru | 1147h, 0FC6h, 0 | 
| 140ACCC10 | Bracchio_raidu | 0FC6h, 0FF7h, 0 | 
| 140ACCC18 | Skullbir | 11EBh, 1038h, 0 | 
| 140ACCC20 | Mystical_San | 0FF0h, 1157h, 0 | 
| 140ACCC28 | Kwagar_Hercule | 1186h, 0FDAh, 0 | 
| 140ACCC30 | Skelgo | 0FCAh, 0FB0h, 0 | 
| 140ACCC38 | Great_Mammoth_of_Goldfin | 0FCAh, 1007h, 0 | 
| 140ACCC40 | Man_eating_Black_Shar | 1180h, 122Ch, 1218h | 
| 140ACCC48 | Empress_Judg | 1221h, 122Fh, 0 | 
| 140ACCC50 | Rose_Spectre_of_Dun | 0FACh, 1212h, 0 | 
| 140ACCC58 | Twin_Headed_Thunder_Drago | 114Fh, 114Fh, 0 | 
| 140ACCC60 | Marine_Beas | 1154h, 11CCh, 0 | 
| 140ACCC68 | Warrior_of_Traditio | 10D1h, 1090h, 0 | 
| 140ACCC70 | Amphibious_Bugroth | 10B9h, 1163h, 0 | 
| 140ACCC78 | Skull_Knigh | 1048h, 1055h, 0 | 
| 140ACCC80 | Meteor_B_Drago | 0FF8h, 126Eh, 0 | 
| 140ACCC88 | Thousand_Eyes_Restric | 1281h, 1283h, 0 | 
| 140ACCC90 | Chimera_the_Flying_Mythical_Beas | 1291h, 1293h, 0 | 
| 140ACCC98 | The_Last_Warrior_from_Another_Plane | 147Dh, 148Ch, 0 | 
| 140ACCCA0 | Alligators_Sword_Drago | 0FAAh, 129Fh, 0 | 
| 140ACCCA8 | Humanoid_Worm_Drak | 13C5h, 13C4h, 0 | 
| 140ACCCB0 | St_Joa | 1457h, 1459h, 0 | 
| 140ACCCB8 | Dark_Balter_the_Terribl | 14B8h, 14CAh, 0 | 
| 140ACCCC0 | Ryu_Sensh | 14C8h, 14D7h, 0 | 
| 140ACCCC8 | Fiend_Skull_Drago | 14DBh, 14B7h, 0 | 
| 140ACCCD0 | Super_Robolad | 13D0h, 13D1h, 0 | 
| 140ACCCD8 | Super_Roboyaro | 13D1h, 13D0h, 0 | 
| 140ACCCE0 | Dragon_Master_Knigh | 1112h, 1122h, 0 | 
| 140ACCCE8 | Reaper_on_the_Nightmar | 1596h, 1597h, 0 | 
| 140ACCCF0 | XY_Dragon_Canno | 1580h, 15B0h, 0 | 
| 140ACCCF8 | XYZ_Dragon_Canno | 1580h, 15B0h, 15B3h | 
| 140ACCD00 | XZ_Tank_Canno | 1580h, 15B3h, 0 | 
| 140ACCD08 | YZ_Tank_Drago | 15B0h, 15B3h, 0 | 
| 140ACCD10 | Dark_Paladi | 0FC9h, 1377h, 0 | 
| 140ACCD18 | Dark_Flare_Knigh | 0FC9h, 0FB5h, 0 | 
| 140ACCD20 | Ojama_King | 1681h, 16B3h, 16B4h | 
| 140ACCD28 | Master_of_O | 16B6h, 16B7h, 0 | 
| 140ACCD30 | Sanwitch | 0FD6h, 11E4h, 0 | 
| 140ACCD38 | Dark_Blade_the_Dragon_Knigh | 15CDh, 15CEh, 0 | 
| 140ACCD40 | Mokey_Mokey_King | 1782h, 1782h, 1782h | 
| 140ACCD48 | Gatling_Drago | 128Dh, 174Ch, 0 | 
| 140ACCD50 | King_Dragu | 128Bh, 1859h, 0 | 
| 140ACCD58 | Elemental_HERO_Flame_Wingma | 18A6h, 18A7h, 0 | 
| 140ACCD60 | Elemental_HERO_Thunder_Gian | 18A9h, 18A8h, 0 | 
| 140ACCD68 | Steam_Gyroi | 18F1h, 18F2h, 0 | 
| 140ACCD70 | UFOroid_Fighte | 18F4h, 0Fh, 0 | 
| 140ACCD78 | Cyber_Twin_Drago | 18F6h, 18F6h, 0 | 
| 140ACCD80 | Cyber_End_Drago | 18F6h, 18F6h, 18F6h | 
| 140ACCD88 | Arcana_Knight_Joke | 157Fh, 15B7h, 15B6h | 
| 140ACCD90 | Elemental_HERO_Shining_Flare_Wingma | 18C8h, 18A9h, 0 | 
| 140ACCD98 | VW_Tiger_Catapul | 1947h, 194Bh, 0 | 
| 140ACCDA0 | VWXYZ_Dragon_Catapult_Canno | 1953h, 15B4h, 0 | 
| 140ACCDA8 | Cyber_Blade | 1952h, 1948h, 0 | 
| 140ACCDB0 | Elemental_HERO_Rampart_Blaste | 18A8h, 18A7h, 0 | 
| 140ACCDB8 | Elemental_HERO_Tempes | 18A6h, 18A9h, 18F9h | 
| 140ACCDC0 | Elemental_HERO_Wildedg | 194Eh, 194Dh, 0 | 
| 140ACCDC8 | Elemental_HERO_Mudballma | 18F9h, 18A8h, 0 | 
| 140ACCDD0 | Elemental_HERO_Steam_Heale | 18A7h, 18F9h, 0 | 
| 140ACCDD8 | D3S_Frog | 1918h, 1918h, 1918h | 
| 140ACCDE0 | Elemental_HERO_Wild_Wingma | 194Eh, 18A6h, 0 | 
| 140ACCDE8 | Elemental_HERO_Necroid_Shama | 194Eh, 197Fh, 0 | 
| 140ACCDF0 | Elemental_HERO_Phoenix_Enforce | 18A6h, 18A7h, 0 | 
| 140ACCDF8 | Elemental_HERO_Shining_Phoenix_Enforce | 19FFh, 18A9h, 0 | 
| 140ACCE00 | Elemental_HERO_Marine | 18F9h, 18A6h, 0 | 
| 140ACCE08 | NOT_IN_GAME_Gilti_Gearfried_the_Magical_Steel_Knigh | 61h, 61h, 0 | 
| 140ACCE10 | Elemental_HERO_Terra_Firm | 1A4Dh, 1A48h, 0 | 
| 140ACCE18 | Chimeratech_Overdrago | 18F6h, 7, 0 | 
| 140ACCE20 | Super_Vehicroid_Jumbo_Dril | 18F2h, 18F3h, 1A52h | 
| 140ACCE28 | Ambulance_Rescueroi | 1A59h, 1A50h, 0 | 
| 140ACCE30 | Elemental_HERO_Dark_Neo | 19FDh, 1A74h, 0 | 
| 140ACCE38 | Elemental_HERO_Aqua_Neo | 19FDh, 1A70h, 0 | 
| 140ACCE40 | Elemental_HERO_Flare_Neo | 19FDh, 1A75h, 0 | 
| 140ACCE48 | Cyberdark_Drago | 1AAEh, 1AAFh, 1AB0h | 
| 140ACCE50 | Cyber_Ogre_2 | 1AC6h, 1AC6h, 0 | 
| 140ACCE58 | Elemental_HERO_Glow_Neo | 19FDh, 1A73h, 0 | 
| 140ACCE60 | Elemental_HERO_Air_Neo | 19FDh, 1A71h, 0 | 
| 140ACCE68 | Elemental_HERO_Grand_Neo | 19FDh, 1A72h, 0 | 
| 140ACCE70 | Elemental_HERO_Infern | 1B0Fh, 1B70h, 0 | 
| 140ACCE78 | Elemental_HERO_Marine_Neo | 19FDh, 1C06h, 0 | 
| 140ACCE80 | Elemental_HERO_Darkbrigh | 18A9h, 197Fh, 0 | 
| 140ACCE88 | Elemental_HERO_Magma_Neo | 19FDh, 1A75h, 1A72h | 
| 140ACCE90 | Ojama_Knigh | 70h, 70h, 0 | 
| 140ACCE98 | Elemental_HERO_Plasma_Vic | 18A9h, 194Dh, 0 | 
| 140ACCEA0 | Evil_HERO_Inferno_Wing | 18A6h, 18A7h, 0 | 
| 140ACCEA8 | Evil_HERO_Lightning_Gole | 18A9h, 18A8h, 0 | 
| 140ACCEB0 | Evil_HERO_Dark_Gai | 3, 6, 0 | 
| 140ACCEB8 | Elemental_HERO_Chaos_Neo | 19FDh, 1A74h, 1A73h | 
| 140ACCEC0 | Superalloy_Beast_Raptinu | 48h, 48h, 0 | 
| 140ACCEC8 | Gladiator_Beast_Gaiodia | 1C73h, 87h, 0 | 
| 140ACCED0 | Gladiator_Beast_Heraklino | 1C76h, 87h, 87h | 
| 140ACCED8 | Armityle_the_Chaos_Phanto | 19A3h, 19A4h, 19A5h | 
| 140ACCEE0 | Evil_HERO_Wild_Cyclon | 18A6h, 194Eh, 0 | 
| 140ACCEE8 | Evil_HERO_Infernal_Snipe | 18A8h, 18A7h, 0 | 
| 140ACCEF0 | Evil_HERO_Malicious_Fien | 1C5Ah, 44h, 0 | 
| 140ACCEF8 | Chimeratech_Fortress_Drago | 18F6h, 7, 0 | 
| 140ACCF00 | Elemental_HERO_Storm_Neo | 19FDh, 1A71h, 1A70h | 
| 140ACCF08 | Rainbow_Neo | 19FDh, 90h, 0 | 
| 140ACCF10 | Destiny_End_Dragoo | 1BB8h, 1A65h, 0 | 
| 140ACCF18 | Ultimate_Ancient_Gear_Gole | 18ABh, 74h, 74h | 
| 140ACCF20 | Gladiator_Beast_Gyzaru | 1C75h, 87h, 0 | 
| 140ACCF28 | Multiple_Piece_Gole | 1E1Ah, 1E19h, 0 | 
| 140ACCF30 | Koalo_Koal | 1D0Dh, 1EA4h, 0 | 
| 140ACCF38 | Elemental_HERO_Gai | 6Bh, 1Eh, 0 | 
| 140ACCF40 | Elemental_HERO_Absolute_Zer | 7Eh, 1Ch, 0 | 
| 140ACCF48 | Worm_Zer | 95h, 95h, 0 | 
| 140ACCF50 | Elemental_HERO_The_Shining | 6Bh, 1Ah, 0 | 
| 140ACCF58 | Elemental_HERO_Great_Tornad | 6Bh, 1Fh, 0 | 
| 140ACCF60 | Naturia_Exteri | 1F21h, 2044h, 0 | 
| 140ACCF68 | Elemental_HERO_Neos_Knigh | 19FDh, 0Fh, 0 | 
| 140ACCF70 | Dragonecro_Nethersoul_Drago | 2, 2, 0 | 
| 140ACCF78 | Gem_Knight_Rub | 22BDh, 0B6h, 0 | 
| 140ACCF80 | Gem_Knight_Aquamarin | 22BEh, 0B6h, 0 | 
| 140ACCF88 | Gem_Knight_Topa | 22BFh, 0B6h, 0 | 
| 140ACCF90 | Dragon_Knight_Draco_Equist | 4Ch, 0Fh, 0 | 
| 140ACCF98 | Ultimate_Axon_Kicke | 4Dh, 15h, 0 | 
| 140ACCFA0 | Vision_HERO_Adoratio | 7Eh, 7Eh, 0 | 
| 140ACCFA8 | Supreme_Arcanite_Magicia | 4Eh, 12h, 0 | 
| 140ACCFB0 | Gaia_Drake_the_Universal_Forc | 1E11h, 4Fh, 0 | 
| 140ACCFB8 | Ignition_Beast_Volcanno | 7, 4, 0 | 
| 140ACCFC0 | Vision_HERO_Trinit | 7Eh, 7Eh, 7Eh | 
| 140ACCFC8 | Blaze_Fenix_the_Burning_Bombardment_Bir | 7, 4, 0 | 
| 140ACCFD0 | Gem_Knight_Citrin | 0B6h, 4, 0 | 
| 140ACCFD8 | Gem_Knight_Prismaur | 0B6h, 13h, 0 | 
| 140ACCFE0 | Elemental_HERO_Nova_Maste | 6Bh, 1Dh, 0 | 
| 140ACCFE8 | Gem_Knight_Amethys | 0B6h, 0Eh, 0 | 
| 140ACCFF0 | Gladiator_Beast_Essedari | 87h, 87h, 0 | 
| 140ACCFF8 | Gem_Knight_Zirconi | 0B6h, 6, 0 | 
| 140ACD000 | Elemental_HERO_Escurida | 6Bh, 1Bh, 0 | 
| 140ACD008 | Twin_Photon_Lizar | 0DDh, 0DDh, 0 | 
| 140ACD010 | Gem_Knight_Seraphinit | 0B6h, 1Ah, 0 | 
| 140ACD018 | Gem_Knight_Master_Diamon | 0B6h, 0B6h, 0B6h | 
| 140ACD020 | Amulet_Drago | 0FC9h, 1, 0 | 
| 140ACD028 | Panzer_Drago | 7, 1, 0 | 
| 140ACD030 | Dark_Magician_Girl_the_Dragon_Knigh | 129Eh, 1, 0 | 
| 140ACD038 | Pair_Cycroi | 7, 61h, 0 | 
| 140ACD040 | Gladiator_Beast_Nerokiu | 87h, 87h, 87h | 
| 140ACD048 | Elder_Entity_Norde | 51h, 51h, 0 | 
| 140ACD050 | El_Shaddoll_Wind | 12Ah, 1Bh, 0 | 
| 140ACD058 | El_Shaddoll_Construc | 12Ah, 1Ah, 0 | 
| 140ACD060 | Contrast_HERO_Chao | 0CDh, 0CDh, 0 | 
| 140ACD068 | Elemental_HERO_Cor | 6Bh, 6Bh, 6Bh | 
| 140ACD070 | Frightfur_Bea | 2C52h, 2C54h, 0 | 
| 140ACD078 | Frightfur_Wol | 2C52h, 132h, 0 | 
| 140ACD080 | El_Shaddoll_Gryst | 12Ah, 1Dh, 0 | 
| 140ACD088 | El_Shaddoll_Shekhinag | 12Ah, 1Eh, 0 | 
| 140ACD090 | First_of_the_Dragon | 49h, 49h, 0 | 
| 140ACD098 | Naturia_Gaiastri | 50h, 50h, 0 | 
| 140ACD0A0 | DDD_Flame_King_Genghi | 130h, 130h, 0 | 
| 140ACD0A8 | Ritual_Beast_Ulti_Apeli | 13Dh, 13Eh, 0 | 
| 140ACD0B0 | Ritual_Beast_Ulti_Pettlephi | 13Dh, 13Eh, 0 | 
| 140ACD0B8 | Ritual_Beast_Ulti_Cannahaw | 13Dh, 13Eh, 0 | 
| 140ACD0C0 | Beast_Eyes_Pendulum_Drago | 61h, 0Bh, 0 | 
| 140ACD0C8 | Rune_Eyes_Pendulum_Drago | 2BCDh, 12h, 0 | 
| 140ACD0D0 | Gem_Knight_Lady_Lapis_Lazul | 2D0Ch, 0B6h, 0 | 
| 140ACD0D8 | El_Shaddoll_Wendig | 12Ah, 1Fh, 0 | 
| 140ACD0E0 | Frightfur_Tige | 2C52h, 132h, 0 | 
| 140ACD0E8 | Schuberta_the_Melodious_Maestr | 128h, 128h, 0 | 
| 140ACD0F0 | Bloom_Diva_the_Melodious_Choi | 14Ch, 128h, 0 | 
| 140ACD0F8 | Frightfur_Le | 2DA7h, 132h, 0 | 
| 140ACD100 | Frightfur_Shee | 2DA8h, 132h, 0 | 
| 140ACD108 | Frightfur_Chimer | 133h, 133h, 133h | 
| 140ACD110 | El_Shaddoll_Anoyatylli | 12Ah, 1Ch, 0 | 
| 140ACD118 | Ritual_Beast_Ulti_Gaiapeli | 14Dh, 13Dh, 13Eh | 
| 140ACD120 | Chimeratech_Rampage_Drago | 111h, 111h, 0 | 
| 140ACD128 | Dante_Pilgrim_of_the_Burning_Abys | 12Eh, 61h, 61h | 
| 140ACD130 | DDD_Oracle_King_dAr | 130h, 130h, 0 | 
| 140ACD138 | Gem_Knight_Lady_Brilliant_Diamon | 0B6h, 0B6h, 0B6h | 
| 140ACD140 | Archfiend_Black_Skull_Drago | 54h, 55h, 0 | 
| 140ACD148 | Infernoid_Tierr | 2D13h, 2DBBh, | 140h | 
| 140ACD150 | Elder_Entity_Nts | 4Bh, 52h, 0 | 
| 140ACD158 | Timaeus_the_Knight_of_Destin | 2B8Dh, 2E69h, 2E6Fh | 
| 140ACD160 | Frightfur_Sabre_Tooth | 133h, 61h, 0 | 
| 140ACD168 | DDD_Wave_Oblivion_King_Caesar_Ragnaro | 131h, 131h, 0 | 
| 140ACD170 | Odd_Eyes_Vortex_Drago | 11Fh, 53h, 0 | 
| 140ACD178 | Goyo_Empero | 61h, 61h, 0 | 
| 140ACD180 | Buster_Blader_the_Dragon_Destroyer_Swordsma | 1377h, 1, 0 | 
| 140ACD188 | Dinoster_Power_the_Mighty_Dracoslaye | 151h, 53h, 0 | 
| 140ACD190 | DDD_Dragonbane_King_Beowul | 131h, 130h, 0 | 
| 140ACD198 | Sky_Galloping_Gaia_the_Dragon_Champio | 142h, 1, 0 | 
| 140ACD1A0 | Blue_Eyes_Twin_Burst_Drago | 0FA7h, 0FA7h, 0 | 
| 140ACD1A8 | Bloom_Prima_the_Melodious_Choi | 14Ch, 128h, 0 | 
| 140ACD1B0 | Lunalight_Cat_Dance | 170h, 170h, 0 | 
| 140ACD1B8 | Lunalight_Panther_Dance | 301Eh, 170h, 0 | 
| 140ACD1C0 | Lunalight_Leo_Dance | 301Fh, 170h, 170h | 
| 140ACD1C8 | Metalfoes_Adamant | 175h, 61h, 0 | 
| 140ACD1D0 | Metalfoes_Orichal | 175h, 175h, 0 | 
| 140ACD1D8 | Metalfoes_Crimsonit | 175h, 61h, 61h | 
| 140ACD1E0 | Neo_Blue_Eyes_Ultimate_Drago | 0FA7h, 0FA7h, 0FA7h | 
| 140ACD1E8 | Crimson_Nova_Trinity_the_Dark_Cubic_Lor | 30EAh, 30EAh, 30EAh | 
| 140ACD1F0 | Imperion_Magnum_the_Superconductive_Battlebo | 138Ah, 3120h, 0 | 
| 140ACD1F8 | A_to_Z_Dragon_Buster_Canno | 312Eh, 15B4h, 0 | 
| 140ACD200 | ABC_Dragon_Buste | 3126h, 3127h, 3128h | 
| 140ACD208 | Starving_Venom_Fusion_Drago | 61h, 61h, 0 | 
| 140ACD210 | Fullmetalfoes_Alkahes | 175h, 49h, 0 | 
| 140ACD218 | Metalfoes_Mithriliu | 175h, 53h, 0 | 
| 140ACD220 | Meteor_Black_Comet_Drago | 56h, 61h, 0 | 
| 140ACD228 | Destiny_HERO___Dangerou | 6Ch, 61h, 0 | 
| 140ACD230 | Performapal_Odd_Eyes_Metal_Cla | 11Fh, 12Ch, 0 | 
| 140ACD238 | Destiny_HERO___Dystopi | 6Ch, 6Ch, 0 | 
| 140ACD240 | Brave_Eyes_Pendulum_Drago | 18Eh, 0Fh, 0 | 
| 140ACD248 | Windwitch___Crystal_Bel | 31EAh, 18Ch, 0 | 
| 140ACD250 | Ancient_Gear_Howitze | 74h, 74h, 0 | 
| 140ACD258 | Predaplant_Chimerafflesi | 191h, 1Bh, 0 | 
| 140ACD260 | Greedy_Venom_Fusion_Drago | 191h, 45h, 0 | 
| 140ACD268 | Frightfur_Krake | 14Ah, 132h, 0 | 
| 140ACD270 | Invoked_Calig | 322Bh, 1Bh, 0 | 
| 140ACD278 | Invoked_Raidji | 322Bh, 1Fh, 0 | 
| 140ACD280 | Invoked_Cocytu | 322Bh, 1Ch, 0 | 
| 140ACD288 | Invoked_Purgatri | 322Bh, 1Dh, 0 | 
| 140ACD290 | Invoked_Magellanic | 322Bh, 1Eh, 0 | 
| 140ACD298 | Invoked_Mechab | 322Bh, 1Ah, 0 | 
| 140ACD2A0 | Invoked_Elysiu | 193h, 58h, 0 | 
| 140ACD2A8 | Predaplant_Dragostapeli | 59h, 1Bh, 0 | 
| 140ACD2B0 | Sea_Monster_of_Theseu | 5Ah, 5Ah, 0 | 
| 140ACD2B8 | Frightfur_Daredevi | 14Ah, 132h, 0 | 
| 140ACD2C0 | Performapal_Gatlinghou | 12Ch, 46h, 0 | 
| 140ACD2C8 | Lyrilusc___Independent_Nightingal | 329Dh, 19Ah, 0 | 
| 140ACD2D0 | DDD_Flame_High_King_Genghi | 57h, 130h, 0 | 
| 140ACD2D8 | Supreme_King_Dragon_Starving_Veno | 5Eh, 5Eh, 0 | 
| 140ACD2E0 | DDD_Super_Doom_King_Purple_Armageddo | 131h, 131h, 0 | 
| 140ACD2E8 | Odd_Eyes_Venom_Drago | 1A6h, 11Fh, 0 | 
| 140ACD2F0 | Amazoness_Pet_Lige | 160Fh, 68h, 0 | 
| 140ACD2F8 | Amazoness_Empres | 2303h, 68h, 0 | 
| 140ACD300 | Gladiator_Beast_Andabat | 2B33h, 87h, 87h | 
| 140ACD308 | Gladiator_Beast_Tamer_Edito | 61h, 61h, 0 | 
| 140ACD310 | Destiny_HERO___Dusktopi | 61h, 6Ch, 0 | 
| 140ACD318 | Red_Eyes_Slash_Drago | 0FF8h, 0Fh, 0 | 
| 140ACD320 | Super_Vehicroid___Mobile_Bas | 61h, 78h, 0 | 
| 140ACD328 | Secret_Six_Samurai___Riha | 61h, 61h, 61h | 
| 140ACD330 | Dark_Magician_the_Dragon_Knigh | 0FC9h, 1, 0 | 
| 140ACD338 | Chimeratech_Megafleet_Drago | 111h, 61h, 0 | 
| 140ACD340 | Mudragon_of_the_Swam | 61h, 61h, 0 | 
| 140ACD348 | Millennium_Eyes_Restric | 1281h, 4Ah, 0 | 
| 140ACD350 | Armed_Dragon_Catapult_Canno | 1954h, 17DBh, 0 | 
| 140ACD358 | Ancient_Gear_Megaton_Gole | 74h, 74h, 74h | 
| 140ACD360 | Idaten_the_Conqueror_Sta | 61h, 61h, 0 | 
| 140ACD368 | Shura_the_Combat_Sta | 3608h, 61h, 0 | 
| 140ACD370 | Cyber_Eternity_Drago | 111h, 7, 7 | 
| 140ACD378 | Elemental_HERO_Nebula_Neo | 19FDh, 1A72h, 1A74h | 
| 140ACD380 | Archfiends_Manifestatio | 0FBCh, 1Bh, 0 | 
| 140ACD388 | Cyberse_Clock_Drago | 3640h, 5Fh, 0 | 
| 140ACD390 | Gravekeepers_Supernaturalis | 65h, 65h, 0 | 
| 140ACD398 | Thunder_Dragon_Colossu | 114Fh, 13h, 0 | 
| 140ACD3A0 | Thunder_Dragon_Tita | 1CAh, 1CAh, 1CAh | 
| 140ACD3A8 | Diplexer_Chimer | 17h, 17h, 0 | 
| 140ACD3B0 | Trishula_the_Dragon_of_Icy_Imprisonmen | 61h, 61h, 61h | 
| 140ACD3B8 | Prank_Kids_Rocket_Rid | 1CFh, 1CFh, 0 | 
| 140ACD3C0 | Prank_Kids_Weather_Washe | 1CFh, 1CFh, 0 | 
| 140ACD3C8 | Prank_Kids_Battle_Butle | 36C4h, 36C5h, 36C6h | 
| 140ACD3D0 | Trickstar_Band_Sweet_Guita | 61h, 1A1h, 0 | 
| 140ACD3D8 | Salamangreat_Violet_Chimer | 1C7h, 5Fh, 0 | 
| 140ACD3E0 | Elemental_HERO_Brave_Neo | 19FDh, 61h, 0 | 
| 140ACD3E8 | Lunalight_Sabre_Dance | 170h, 170h, 170h | 
| 140ACD3F0 | Dark_Cavalr | 0FC9h, 0Fh, 0 | 
| 140ACD3F8 | Elemental_HERO_Grandmerg | 61h, 61h, 0 | 
| 140ACD400 | Dinowrestler_Chimera_T_Wrextl | 61h, 1C8h, 0 | 
| 140ACD408 | Destiny_HERO___Dominanc | 6Ch, 6Ch, 6Ch | 
| 140ACD410 | World_Chalice_Guardragon_Almarduk | 5Fh, 5Fh, 5Fh | 
| 140ACD418 | Starving_Venemy_Lethal_Dose_Drago | 5Eh, 5Eh, 5Eh | 
| 140ACD420 | Dangerous_Frightfur_Nightmar | 14Ah, 132h, 132h | 
| 140ACD428 | Phantasm_Emperor_Trilojig | 61h, 61h, 61h | 
| 140ACD430 | Blue_Eyes_Alternative_Ultimate_Drago | 0FA7h, 0FA7h, 0FA7h | 
| 140ACD438 | Evil_HERO_Malicious_Ban | 8Ah, 30h, 0 | 
| 140ACD440 | Predaplant_Triphyoverutu | 61h, 61h, 61h | 
| 140ACD448 | Borreload_Furious_Drago | 61h, 61h, 0 | 
| 140ACD450 | Gladiator_Beast_Domitianu | 3930h, 87h, 87h | 
| 140ACD458 | NOT_IN_GAME_Brotherhood_of_the_Fire_Fist_Swa | 0Ch, 0Ch, 0 | 
| 140ACD460 | House_Dragonmai | 1EAh, 1, 0 | 
| 140ACD468 | Earth_Golem_Igniste | 17h, 5Fh, 0 | 
| 140ACD470 | NOT_IN_GAME_Oneiros_the_Dream_Mirror_Erlking, 61h, 61h, 0 | 
| 140ACD478 | The_Dark_Magician | 61h, 12h, 0 | 
| 140ACD480 | Elemental_HERO_Sunris | 61h, 61h, 0 | 
| 140ACD488 | NOT_IN_GAME_Red_Eyes_Dark_Dragoo | 0FC9h, 61h, 0 | 
| 140ACD490 | NOT_IN_GAME_Elemental_HERO_Neos_Kluge | 19FDh, 1CF1h, 0 | 
| 140ACD498 | El_Shaddoll_Apkallon | 61h, 61h, 0 | 
| 140ACD4A0 | NOT_IN_GAME_Invoked_Augoeide | 322Bh, 59h, 0 | 
| 140ACD4A8 | NOT_IN_GAME_Dragonmaid_Sheo | 1EAh, 61h, 0 | 
| 140ACD4B0 | NOT_IN_GAME_Gaia_the_Magical_Knight_of_Dragon | 142h, 61h, 0 | 
| 140ACD4B8 | NOT_IN_GAME_Titaniklad_the_Ash_Drago | 3B8Dh, 61h, 0 | 
| 140ACD4C0 | NOT_IN_GAME_Frightfur_Cruel_Whal | 14Ah, 132h, 0 | 
| 140ACD4C8 | NOT_IN_GAME_The_First_Darklor | 61h, 61h, 61 |
