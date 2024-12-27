Starting at `0x140ACE000` there is a 54 long list of Spells or Traps that act like monsters, this is different then them summoning tokens, or specific monsters, this is a predefined list of stats for the monster it acts like. You can use [Crusadia Krawler](https://yugipedia.com/wiki/Crusadia_Krawler) as an example as it is also in this list.

I've created my own structure with the assumed form of;
```cpp
struct YGO::Effects::Spell_or_Trap_ThatActsLikeAmonster
{
    Cards _Card;
    Attribute _Attribute;
    Type _Type;
    __int16 Level __udec;
    __int16 Atk __udec;
    __int16 Def __udec;
};
```

A value of `-1` in the ATK or DEF column denotes a special thing about that card, I would advise checking on [Yugipedia](https://yugipedia.com/) for what the card in question does, and assume somewhere else in the game's code it does a specific check on that card to ensure the effect is fulfilled.

| Address | Card Name | Monster Attribute | Monster Type | Monster Level | Attack | Defense |
|-----|-----|-----|-----|-----|-----|-----|
| `0x140ACE000` | TF_SIX_The_Rivals_Name | LIGHT | Spellcaster | 1 | 0 | 0 |
| `0x140ACE00C` | Embodiment_of_Apophis | EARTH | Reptile | 4 | 1600 | 1800 |
| `0x140ACE018` | Spirit_Message_I | DARK | Fiend | 1 | 0 | 0 |
| `0x140ACE024` | Spirit_Message_N | DARK | Fiend | 1 | 0 | 0 |
| `0x140ACE030` | Spirit_Message_A | DARK | Fiend | 1 | 0 | 0 |
| `0x140ACE03C` | Spirit_Message_L | DARK | Fiend | 1 | 0 | 0 |
| `0x140ACE048` | Metal_Reflect_Slime | WATER | Aqua | 10 | 0 | 3000 |
| `0x140ACE054` | Zoma_the_Spirit | DARK | Zombie | 4 | 1800 | 500 |
| `0x140ACE060` | Stronghold_the_Moving_Fortress | EARTH | Machine | 4 | 0 | 2000 |
| `0x140ACE06C` | Cyber_Shadow_Gardna | EARTH | Machine | 4 | -1 | -1 |
| `0x140ACE078` | Machine_King___3000_BC | EARTH | Machine | 4 | 1000 | 1000 |
| `0x140ACE084` | Tiki_Curse | DARK | Rock | 4 | 1800 | 1000 |
| `0x140ACE090` | Tiki_Soul | LIGHT | Rock | 4 | 1000 | 1800 |
| `0x140ACE09C` | Copy_Knight | LIGHT | Warrior | 0 | 0 | 0 |
| `0x140ACE0A8` | Shapesister | EARTH | Fiend | 2 | 0 | 0 |
| `0x140ACE0B4` | The_First_Monarch | DARK | Fiend | 6 | 1000 | 2400 |
| `0x140ACE0C0` | Shaddoll_Core | DARK | Spellcaster | 9 | 1450 | 1950 |
| `0x140ACE0CC` | The_Phantom_Knights_of_Shadow_Veil | DARK | Warrior | 4 | 0 | 300 |
| `0x140ACE0D8` | The_Door_of_Destiny | LIGHT | Fiend | 1 | 0 | 0 |
| `0x140ACE0E4` | Swamp_Mirrorer | SPECIAL | 0 | 4 | 1800 | 1000 |
| `0x140ACE0F0` | Quantum_Cat | SPECIAL | 0 | 4 | 0 | 2200 |
| `0x140ACE0FC` | Abyss_Stungray | LIGHT | Thunder | 5 | 1900 | 0 |
| `0x140ACE108` | Statue_of_Anguish_Pattern | EARTH | Rock | 7 | 0 | 2500 |
| `0x140ACE114` | First_Aid_Squad | EARTH | Warrior | 3 | 1200 | 400 |
| `0x140ACE120` | Paleozoic_Olenoides | WATER | Aqua | 2 | 1200 | 0 |
| `0x140ACE12C` | Paleozoic_Hallucigenia | WATER | Aqua | 2 | 1200 | 0 |
| `0x140ACE138` | Paleozoic_Canadia | WATER | Aqua | 2 | 1200 | 0 |
| `0x140ACE144` | Paleozoic_Pikaia | WATER | Aqua | 2 | 1200 | 0 |
| `0x140ACE150` | The_Prime_Monarch | LIGHT | Fairy | 5 | 1000 | 2400 |
| `0x140ACE15C` | Paleozoic_Eldonia | WATER | Aqua | 2 | 1200 | 0 |
| `0x140ACE168` | Paleozoic_Dinomischus | WATER | Aqua | 2 | 1200 | 0 |
| `0x140ACE174` | Paleozoic_Marrella | WATER | Aqua | 2 | 1200 | 0 |
| `0x140ACE180` | Paleozoic_Leanchoilia | WATER | Aqua | 2 | 1200 | 0 |
| `0x140ACE18C` | The_Phantom_Knights_of_Shade_Brigandine | DARK | Warrior | 4 | 0 | 300 |
| `0x140ACE198` | The_Phantom_Knights_of_Dark_Gauntlets | DARK | Warrior | 4 | 300 | 600 |
| `0x140ACE1A4` | The_Phantom_Knights_of_Tomb_Shield | DARK | Warrior | 3 | 0 | 0 |
| `0x140ACE1B0` | King_Scarlet | FIRE | Fiend | 1 | 0 | 0 |
| `0x140ACE1BC` | Krystal_Avatar | LIGHT | Warrior | 4 | -1 | 0 |
| `0x140ACE1C8` | Dimension_Reflector | DARK | Spellcaster | 4 | -1 | -1 |
| `0x140ACE1D4` | Metamorphortress | EARTH | Rock | 4 | 1000 | 1000 |
| `0x140ACE1E0` | Metalhold_the_Moving_Blockade | EARTH | Machine | 4 | 0 | 0 |
| `0x140ACE1EC` | Qlifes_End | EARTH | Machine | 4 | 1800 | 1000 |
| `0x140ACE1F8` | Space_Dragster | FIRE | Machine | 1 | 0 | 1800 |
| `0x140ACE204` | The_Phantom_Knights_of_Mist_Claws | DARK | Warrior | 0 | 0 | 0 |
| `0x140ACE210` | The_Phantom_Knights_of_Lost_Vambrace | DARK | Warrior | 2 | 600 | 0 |
| `0x140ACE21C` | The_Phantom_Knights_of_Wrong_Magnetring | DARK | Warrior | 2 | 0 | 0 |
| `0x140ACE228` | Diamond_Duston | DARK | Fiend | 1 | 0 | 1000 |
| `0x140ACE234` | Altergeist_Emulatelf | LIGHT | Spellcaster | 4 | 1400 | 1800 |
| `0x140ACE240` | Crusadia_Krawler | EARTH | Insect | 2 | 300 | 2100 |
| `0x140ACE24C` | Dwimmered_Glimmer | LIGHT | Spellcaster | 0 | 0 | 0 |
| `0x140ACE258` | NOT_IN_GAME_Powerhold_the_Moving_Battery | EARTH | Machine | 4 | 0 | 2000 |
| `0x140ACE264` | NOT_IN_GAME_Guardian_of_the_Golden_Land | LIGHT | Zombie | 8 | 800 | 2500 |
| `0x140ACE270` | NOT_IN_GAME_Huaquero_of_the_Golden_Land | LIGHT | Zombie | 5 | 1800 | 1500 |
| `0x140ACE27C` | NOT_IN_GAME_Conquistador_of_the_Golden_Land | LIGHT | Zombie | 5 | 500 | 1800 |