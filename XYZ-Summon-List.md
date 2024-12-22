Starting at `0x140ACF2E0` there is a 220 long list of XYZ Monsters and their respective summoning conditions. I've created my own structure with the assumed form of;

```cpp
struct YGO::Cards::XYZSummonRequirements
{
  Cards _Card; //ID of the Card
  YGO::Cards::CardEffectRestrictions Requires; //What type of card it requiest to summon, E.G. DARK, Aqua, Etc.
  __int16 Required; //Number of Cards. (NOT LEVEL!)
};
```

You can see the [Cards](https://github.com/Arefu/Yu-Gi-Oh-Ex/wiki/Custom-Data-Types-%E2%80%90-Cards) and [YGO::Cards::CardEffectRestrictions](https://github.com/Arefu/Yu-Gi-Oh-Ex/wiki/Custom-Data-Types-%E2%80%90-YGO::Cards::CardEffectRestrictions) data types here, I would suggest not taking Cards as the full list in the game, I will be updating that internally until I've traversed the whole game, so ensure you keep going back to it if you wonder what a specific card is.

<details>
  <summary>XYZ Summon List</summary>

```cpp
YGO::Cards::XYZSummonRequirements <TF_SPECIAL_Antidote_Nurse, NONE, 3>
YGO::Cards::XYZSummonRequirements <TF_SPECIAL_Playmaker, NONE, 3>
YGO::Cards::XYZSummonRequirements <TF_SPECIAL_Tamato_King, Plant, 2>
YGO::Cards::XYZSummonRequirements <TF_SPECIAL_Sumo_King_Dog, Beast, 2>
YGO::Cards::XYZSummonRequirements <Vylon_Disigma, NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_34_Terror_Byte, NONE, 3>
YGO::Cards::XYZSummonRequirements <Baby_Tiragon, NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_83_Galaxy_Queen, NONE, 3>
YGO::Cards::XYZSummonRequirements <Black_Ray_Lancer, WATER, 2>
YGO::Cards::XYZSummonRequirements <Number_10_Illumiknight, NONE, 3>
YGO::Cards::XYZSummonRequirements <Evolzar_Laggia, Dinosaur, 2>
YGO::Cards::XYZSummonRequirements <Thunder_End_Dragon, Normal, 2>
YGO::Cards::XYZSummonRequirements <Constellar_Hyades, LIGHT, 2>
YGO::Cards::XYZSummonRequirements <Constellar_Pleiades, LIGHT, 2>
YGO::Cards::XYZSummonRequirements <Evilswarm_Nightmare, DARK, 2>
YGO::Cards::XYZSummonRequirements <Evilswarm_Bahamut, Iswarm, 2>
YGO::Cards::XYZSummonRequirements <Mira_the_Star_Bearer, NONE, 3>
YGO::Cards::XYZSummonRequirements <NOT_IN_GAME_King_Landia_The_Goldfang,NONE, 3>
YGO::Cards::XYZSummonRequirements <NOT_IN_GAME_Queen_Nereia_The_Silvercrown,NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_56_Gold_Rat, NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_16_Shock_Master, NONE, 3>
YGO::Cards::XYZSummonRequirements <Evolzar_Dolkka, Dinosaur, 2>
YGO::Cards::XYZSummonRequirements <Number_C39_Utopia_Ray, LIGHT, 3>
YGO::Cards::XYZSummonRequirements <Blade_Armor_Ninja, Warrior, 2>
YGO::Cards::XYZSummonRequirements <Number_96_Dark_Mist, NONE, 3>
YGO::Cards::XYZSummonRequirements <Evolzar_Solda, Dinosaur, 2>
YGO::Cards::XYZSummonRequirements <Digvorzhak_King_of_Heavy_Industry, NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_7_Lucky_Straight, NONE, 3>
YGO::Cards::XYZSummonRequirements <Tin_Archduke, NONE, 3>
YGO::Cards::XYZSummonRequirements <Constellar_Praesepe, Consteller, 2>
YGO::Cards::XYZSummonRequirements <Evilswarm_Thanatos, DARK, 2>
YGO::Cards::XYZSummonRequirements <Evilswarm_Ophion, Iswarm, 2>
YGO::Cards::XYZSummonRequirements <Evilswarm_Ouroboros, NONE, 3>
YGO::Cards::XYZSummonRequirements <Constellar_Omega, LIGHT, 2>
YGO::Cards::XYZSummonRequirements <Neo_Galaxy_Eyes_Photon_Dragon, NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_32_Shark_Drake, NONE, 3>
YGO::Cards::XYZSummonRequirements <Hieratic_Dragon_King_of_Atum, Dragon, 2>
YGO::Cards::XYZSummonRequirements <Inzektor_Exa_Stag, Insect, 2>
YGO::Cards::XYZSummonRequirements <NOT_IN_GAME_Magi_Magi_Magician_Gal,Spellcaster, 2>
YGO::Cards::XYZSummonRequirements <Heroic_Champion___Excalibur, Warrior, 2>
YGO::Cards::XYZSummonRequirements <Superdimensional_Robot_Galaxy_Destroyer,NONE, 3>
YGO::Cards::XYZSummonRequirements <Hierophant_of_Prophecy, Spellcaster, 2>
YGO::Cards::XYZSummonRequirements <Gear_Gigant_X, Machine, 2>
YGO::Cards::XYZSummonRequirements <Alchemic_Magician, Spellcaster, 3>
YGO::Cards::XYZSummonRequirements <Soul_of_Silvermountain, EARTH, 2>
YGO::Cards::XYZSummonRequirements <Fairy_King_Albverdich, EARTH, 2>
YGO::Cards::XYZSummonRequirements <Shadow_of_the_Six_Samurai___Shien, Six_Samurai, 2>
YGO::Cards::XYZSummonRequirements <Number_C32_Shark_Drake_Veiss, WATER, 4>
YGO::Cards::XYZSummonRequirements <One_Eyed_Skill_Gainer, NONE, 3>
YGO::Cards::XYZSummonRequirements <Heroic_Champion___Gandiva, Warrior,2>
YGO::Cards::XYZSummonRequirements <Heroic_Champion___Kusanagi, Warrior, 3>
YGO::Cards::XYZSummonRequirements <Number_8_Heraldic_King_Genom_Heritage,Heraldic_Beast, 2>
YGO::Cards::XYZSummonRequirements <Mermail_Abyssgaios, WATER, 2>
YGO::Cards::XYZSummonRequirements <Empress_of_Prophecy, Spellcaster, 2>
YGO::Cards::XYZSummonRequirements <Madolche_Queen_Tiaramisu, Madolche,2>
YGO::Cards::XYZSummonRequirements <Snowdust_Giant, WATER, 2>
YGO::Cards::XYZSummonRequirements <Gagagigo_the_Risen, NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_91_Thunder_Spark_Dragon, NONE, 3>
YGO::Cards::XYZSummonRequirements <NOT_IN_GAME_Legendary_Dragon_of_White,NONE, 3>
YGO::Cards::XYZSummonRequirements <NOT_IN_GAME_Legendary_Magician_of_Dark,NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_69_Heraldry_Crest, NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_88_Gimmick_Puppet_of_Leo, NONE, 3>
YGO::Cards::XYZSummonRequirements <Brotherhood_of_the_Fire_Fist___Lion_Emperor,FIRE, 2>
YGO::Cards::XYZSummonRequirements <Number_22_Zombiestein, DARK, 2>
YGO::Cards::XYZSummonRequirements <Bahamut_Shark, WATER, 2>
YGO::Cards::XYZSummonRequirements <Starliege_Paladynamo, LIGHT, 2>
YGO::Cards::XYZSummonRequirements <Giant_Soldier_of_Steel, Rock, 2>
YGO::Cards::XYZSummonRequirements <Number_92_Heart_eartH_Dragon, NONE,3>
YGO::Cards::XYZSummonRequirements <Number_53_Heart_eartH, NONE, 3>
YGO::Cards::XYZSummonRequirements <Brotherhood_of_the_Fire_Fist___Tiger_King,Beast_Warrior, 2>
YGO::Cards::XYZSummonRequirements <Hazy_Flame_Basiltrice, FIRE, 2>
YGO::Cards::XYZSummonRequirements <Mermail_Abysstrite, NONE, 3>
YGO::Cards::XYZSummonRequirements <Lightning_Chidori, WIND, 2>
YGO::Cards::XYZSummonRequirements <Coach_King_Giantrainer, NONE, 3>
YGO::Cards::XYZSummonRequirements <Artorigus_King_of_the_Noble_Knights,Nobile_Knights, 2>
YGO::Cards::XYZSummonRequirements <Infernal_Flame_Vixen, Pyro, 2>
YGO::Cards::XYZSummonRequirements <Fairy_Cheer_Girl, Fairy, 2>
YGO::Cards::XYZSummonRequirements <CXyz_Dark_Fairy_Cheer_Girl, NONE, 3>
YGO::Cards::XYZSummonRequirements <Ice_Beast_Zerofyne, Winged_Beast, 2>
YGO::Cards::XYZSummonRequirements <Battlin_Boxer_Lead_Yoke, Battlin_Boxer, 2>
YGO::Cards::XYZSummonRequirements <Number_105_Battlin_Boxer_Star_Cestus,NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_C105_Battlin_Boxer_Comet_Cestus,NONE, 4>
YGO::Cards::XYZSummonRequirements <Brotherhood_of_the_Fire_Fist___Cardinal,Fire_Fist, 2>
YGO::Cards::XYZSummonRequirements <Harpies_Pet_Phantasmal_Dragon, WIND, 3>
YGO::Cards::XYZSummonRequirements <Number_C39_Utopia_Ray_V, NONE, 3>
YGO::Cards::XYZSummonRequirements <Totem_Bird, WIND, 2>
YGO::Cards::XYZSummonRequirements <Number_C39_Utopia_Ray_Victory, NONE, 3>
YGO::Cards::XYZSummonRequirements <Shark_Caesar, NONE, 3>
YGO::Cards::XYZSummonRequirements <Starliege_Lord_Galaxion, Photon, 2>
YGO::Cards::XYZSummonRequirements <Googly_Eyes_Drum_Dragon, Machine, 2>
YGO::Cards::XYZSummonRequirements <Ice_Princess_Zereort, Winged_Beast,2>
YGO::Cards::XYZSummonRequirements <Number_102_Star_Seraph_Sentry, LIGHT, 3>
YGO::Cards::XYZSummonRequirements <Number_66_Master_Key_Beetle, DARK, 2>
YGO::Cards::XYZSummonRequirements <Number_104_Masquerade, NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_C104_Umbral_Horror_Masquerade,NONE, 4>
YGO::Cards::XYZSummonRequirements <Bujintei_Susanowo, Bujin, 2>
YGO::Cards::XYZSummonRequirements <Number_C106_Giant_Red_Hand, NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_54_Lion_Heart, NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_57_Tri_Head_Dust_Dragon, NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_87_Queen_of_the_Night, NONE,3>
YGO::Cards::XYZSummonRequirements <CXyz_Mechquipped_Djinn_Angeneral, NONE, 3>
YGO::Cards::XYZSummonRequirements <CXyz_Coach_Lord_Ultimatrainer, NONE, 4>
YGO::Cards::XYZSummonRequirements <Norito_the_Moral_Leader, Spellcaster, 2>
YGO::Cards::XYZSummonRequirements <CXyz_Simon_the_Great_Moral_Leader, NONE, 3>
YGO::Cards::XYZSummonRequirements <Comics_Hero_King_Arthur, Warrior, 2>
YGO::Cards::XYZSummonRequirements <CXyz_Comics_Hero_Legend_Arthur, NONE, 3>
YGO::Cards::XYZSummonRequirements <Battlecruiser_Dianthus, NONE, 3>
YGO::Cards::XYZSummonRequirements <CXyz_Battleship_Cherry_Blossom, NONE, 4>
YGO::Cards::XYZSummonRequirements <CXyz_Skypalace_Babylon, NONE, 3>
YGO::Cards::XYZSummonRequirements <Photon_Alexandra_Queen, Butterspy, 2>
YGO::Cards::XYZSummonRequirements <Night_Papilloperative, NONE, 3>
YGO::Cards::XYZSummonRequirements <Unformed_Void, NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_C96_Dark_Storm, DARK, 4>
YGO::Cards::XYZSummonRequirements <Number_65_Djinn_Buster, DARK, 2>
YGO::Cards::XYZSummonRequirements <Number_C65_King_Overfiend, DARK, 3>
YGO::Cards::XYZSummonRequirements <Number_46_Dragluon, Dragon, 2>
YGO::Cards::XYZSummonRequirements <Number_64_Ronin_Raccoon_Sandayu, Beast, 2>
YGO::Cards::XYZSummonRequirements <Bujintei_Kagutsuchi, Beast_Warrior,2>
YGO::Cards::XYZSummonRequirements <Crimson_Knight_Vampire_Bram, Zombie, 2>
YGO::Cards::XYZSummonRequirements <Meliae_of_the_Trees, EARTH, 2>
YGO::Cards::XYZSummonRequirements <NOT_IN_GAME_Grandopolis_The_Eternal_Golden_City,NONE, 3>
YGO::Cards::XYZSummonRequirements <NOT_IN_GAME_E_HERO_Pit_Boss, NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_73_Abyss_Splash, WATER, 2>
YGO::Cards::XYZSummonRequirements <Number_94_Crystalzero, WATER, 2>
YGO::Cards::XYZSummonRequirements <Full_Armored_Crystalzero_Lancer, WATER, 3>
YGO::Cards::XYZSummonRequirements <Full_Armored_Black_Ray_Lancer, WATER, 3>
YGO::Cards::XYZSummonRequirements <Cyber_Dragon_Nova, Machine, 2>
YGO::Cards::XYZSummonRequirements <Sacred_Noble_Knight_of_King_Artorigus,Nobile_Knights, 2>
YGO::Cards::XYZSummonRequirements <Geargiagear_Gigant_XG, NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_C101_Silent_Honor_DARK, NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_C69_Heraldry_Crest_of_Horror,NONE, 4>
YGO::Cards::XYZSummonRequirements <Number_C92_Heart_eartH_Chaos_Dragon,NONE, 4>
YGO::Cards::XYZSummonRequirements <Gorgonic_Guardian, Rock, 2>
YGO::Cards::XYZSummonRequirements <Bujintei_Tsukuyomi, LIGHT, 2>
YGO::Cards::XYZSummonRequirements <Fairy_Knight_Ingunar, NONE, 3>
YGO::Cards::XYZSummonRequirements <Downerd_Magician, Spellcaster, 2>
YGO::Cards::XYZSummonRequirements <Number_36_Chronomaly_Chateau_Huyuk,Chronomaly, 2>
YGO::Cards::XYZSummonRequirements <Number_S39_Utopia_Prime, LIGHT, 3>
YGO::Cards::XYZSummonRequirements <Number_C6_Chronomaly_Chaos_Atlandis,NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_C15_Gimmick_Puppet_Giant_Hunter,NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_C40_Gimmick_Puppet_of_Dark_Strings,NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_C88_Gimmick_Puppet_Disaster_Leo,NONE, 4>
YGO::Cards::XYZSummonRequirements <Number_C9_Chaos_Dyson_Sphere, NONE,3>
YGO::Cards::XYZSummonRequirements <Tri_Edge_Levia, NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_C107_Neo_Galaxy_Eyes_Tachyon_Dragon,NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_C103_Ragnafinity, NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_C102_Archfiend_Seraph, LIGHT, 4>
YGO::Cards::XYZSummonRequirements <Number_C80_Requiem_in_Berserk, NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_43_Manipulator_of_Souls, DARK, 3>
YGO::Cards::XYZSummonRequirements <Number_C43_High_Manipulator_of_Chaos,DARK, 4>
YGO::Cards::XYZSummonRequirements <Bujinki_Amaterasu, NONE, 3>
YGO::Cards::XYZSummonRequirements <CXyz_Barian_Hope, NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_C73_Abyss_Supra_Splash, NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_C5_Chaos_Chimera_Dragon, NONE, 3>
YGO::Cards::XYZSummonRequirements <Stellarknight_Delteros, NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_86_Heroic_Champion___Rhongomyniad,Warrior, 2>
YGO::Cards::XYZSummonRequirements <Number_99_Utopic_Dragon, NONE, 3>
YGO::Cards::XYZSummonRequirements <Stellarknight_Triverr, Tellarknight, 3>
YGO::Cards::XYZSummonRequirements <Number_F0_Utopic_Future, SPECIAL_Check_Code, 2>
YGO::Cards::XYZSummonRequirements <DDD_Wave_King_Caesar, Fiend, 2>
YGO::Cards::XYZSummonRequirements <Galaxy_Eyes_Full_Armor_Photon_Dragon,NONE, 3>
YGO::Cards::XYZSummonRequirements <Outer_Entity_Azathot, NONE, 3>
YGO::Cards::XYZSummonRequirements <Raidraptor___Rise_Falcon, Winged_Beast, 3>
YGO::Cards::XYZSummonRequirements <Stellarknight_Constellar_Diamond, LIGHT, 3>
YGO::Cards::XYZSummonRequirements <Number_95_Galaxy_Eyes_Dark_Matter_Dragon,NONE, 3>
YGO::Cards::XYZSummonRequirements <Raidraptor___Blaze_Falcon, Winged_Beast, 3>
YGO::Cards::XYZSummonRequirements <Raidraptor___Revolution_Falcon, Winged_Beast, 3>
YGO::Cards::XYZSummonRequirements <Madolche_Puddingcess_Chocolat_a_la_Mode,EARTH, 2>
YGO::Cards::XYZSummonRequirements <Cyber_Dragon_Infinity, SPECIAL_Check_Code, 3>
YGO::Cards::XYZSummonRequirements <Number_S39_Utopia_the_Lightning, LIGHT, 3>
YGO::Cards::XYZSummonRequirements <Odd_Eyes_Rebellion_Dragon, Dragon, 2>
YGO::Cards::XYZSummonRequirements <Performage_Trapeze_Magician, Spellcaster, 2>
YGO::Cards::XYZSummonRequirements <Number_S0_Utopic_ZEXAL, SPECIAL_Check_Code, 3>
YGO::Cards::XYZSummonRequirements <DDD_Duo_Dawn_King_Kali_Yuga, D_D, 2>
YGO::Cards::XYZSummonRequirements <Raidraptor___Fiend_Eagle, Raidraptor, 2>
YGO::Cards::XYZSummonRequirements <Majester_Paladin_the_Ascending_Dracoslayer,Pendulum_Monster, 2>
YGO::Cards::XYZSummonRequirements <Paleozoic_Anomalocaris, NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_93_Utopia_Kaiser, SPECIAL_Check_Code, 2>
YGO::Cards::XYZSummonRequirements <Raidraptor___Satellite_Cannon_Falcon,Winged_Beast, 2>
YGO::Cards::XYZSummonRequirements <Super_Quantal_Mech_King_Great_Magnus,NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_37_Hope_Woven_Dragon_Spider_Shark,WATER, 2>
YGO::Cards::XYZSummonRequirements <Raidraptor___Ultimate_Falcon, Winged_Beast, 3>
YGO::Cards::XYZSummonRequirements <Digital_Bug_Scaradiator, SPECIAL_Check_Code, 2>
YGO::Cards::XYZSummonRequirements <Digital_Bug_Corebage, SPECIAL_Check_Code, 2>
YGO::Cards::XYZSummonRequirements <Digital_Bug_Rhinosebus, SPECIAL_Check_Code, 2>
YGO::Cards::XYZSummonRequirements <Ebon_High_Magician, Spellcaster, 2>
YGO::Cards::XYZSummonRequirements <Raidraptor___Blade_Burner_Falcon, Winged_Beast, 2>
YGO::Cards::XYZSummonRequirements <Number_100_Numeron_Dragon, SPECIAL_Check_Code, 2>
YGO::Cards::XYZSummonRequirements <Number_51_Finisher_the_Strong_Arm, NONE, 3>
YGO::Cards::XYZSummonRequirements <Galaxy_Stealth_Dragon, Dragon, 2>
YGO::Cards::XYZSummonRequirements <Dark_Requiem_Xyz_Dragon, NONE, 3>
YGO::Cards::XYZSummonRequirements <Vola_Chemicritter_Methydraco, Gemini, 2>
YGO::Cards::XYZSummonRequirements <Darktellarknight_Batlamyus, Tellarknight, 2>
YGO::Cards::XYZSummonRequirements <Toadally_Awesome, Aqua, 2>
YGO::Cards::XYZSummonRequirements <Galaxy_Eyes_Cipher_Blade_Dragon, NONE, 3>
YGO::Cards::XYZSummonRequirements <Odd_Eyes_Raging_Dragon, Dragon, 2>
YGO::Cards::XYZSummonRequirements <Neo_Galaxy_Eyes_Cipher_Dragon, NONE, 3>
YGO::Cards::XYZSummonRequirements <Heavy_Armored_Train_Ironwolf, Machine, 2>
YGO::Cards::XYZSummonRequirements <Zoodiac_Tigermortar, NONE, 3>
YGO::Cards::XYZSummonRequirements <Zoodiac_Drident, NONE, 4>
YGO::Cards::XYZSummonRequirements <Zoodiac_Boarbow, NONE, 5>
YGO::Cards::XYZSummonRequirements <Timestar_Magician, Pendulum_Magician_Monster, 2>
YGO::Cards::XYZSummonRequirements <DDD_Stone_King_Darius, Fiend, 2>
YGO::Cards::XYZSummonRequirements <Zoodiac_Hammerkong, NONE, 3>
YGO::Cards::XYZSummonRequirements <Number_F0_Utopic_Future_Slash, SPECIAL_Check_Code, 2>
YGO::Cards::XYZSummonRequirements <Raidraptor___Revolution_Falcon___Air_Raid,Winged_Beast, 3>
YGO::Cards::XYZSummonRequirements <Supreme_King_Dragon_Dark_Rebellion,Pendulum_Monster_DARK, 2>
YGO::Cards::XYZSummonRequirements <DDD_Wave_High_King_Caesar, Fiend, 2>
YGO::Cards::XYZSummonRequirements <DDD_Super_Doom_King_Dark_Armageddon,D_D_D_Monster, 2>
YGO::Cards::XYZSummonRequirements <Raidraptor___Final_Fortress_Falcon,NONE, 3>
YGO::Cards::XYZSummonRequirements <Sacred_Noble_Knight_of_King_Custennin,Nobile_Knights, 2>
YGO::Cards::XYZSummonRequirements <Superdreadnought_Rail_Cannon_Juggernaut_Liebe,NONE, 3>
YGO::Cards::XYZSummonRequirements <Madolche_Teacher_Glassouffle, Madolche, 2>
YGO::Cards::XYZSummonRequirements <Borreload_eXcharge_Dragon, SPECIAL_Check_Code, 2>
YGO::Cards::XYZSummonRequirements <Gimmick_Puppet_Gigantes_Doll, Gimmick_Puppet, 2>
YGO::Cards::XYZSummonRequirements <Primathmech_Laplacian, NONE, 3>
YGO::Cards::XYZSummonRequirements <NOT_IN_GAME_Number_F0_Utopic_Draco_Future,SPECIAL_Check_Code, 3>
YGO::Cards::XYZSummonRequirements <NOT_IN_GAME_Virtual_World_Dragon_Longlong,SPECIAL_Check_Code, 2>
YGO::Cards::XYZSummonRequirements <NOT_IN_GAME_Melffy_Mommy, Beast, 2>
YGO::Cards::XYZSummonRequirements <0>
```

</details>

This is the internal list in the game of XYZ Monster summoning conditions, it should be assumed if you wish to change the requirements of any monster you will need to patch the the Required and Requires count respectively. [Yu-Gi-Oh-Effects](https://github.com/Arefu/Yu-Gi-Oh-Ex/tree/main/Yu-Gi-Oh_Loader%20Plugins/Yu-Gi-Oh-Effects) may provide insight onto how this should be done.