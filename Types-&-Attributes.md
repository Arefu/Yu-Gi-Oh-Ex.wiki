## Types
This by no means is the extensive list of them, I will update it as I discover more. 
```cpp
enum Type : __int16
{
  Zombie = 0x2,
  Fiend = 0x3,
  Rock = 0x6,
  Machine = 0x7,
  Insect = 0xA,
  Aqua = 0xE,
  Warrior = 0xF,
  Fairy = 0x11,
  Spellcaster = 0x12,
  Thunder = 0x13,
  Reptile = 0x14,
};
```
## Attributes
SPECIAL isn't something TCG/OCG uses, instead it appears to be that the game's code will determine what it is, E.G. [Swamp Mirrorer](https://yugipedia.com/wiki/Swamp_Mirrorer)'s effect means it will act like a chosen type.
```cpp
enum Attribute : __int16
{
  SPECIAL = 0x0,
  LIGHT = 0x1,
  DARK = 0x2,
  WATER = 0x3,
  FIRE = 0x4,
  EARTH = 0x5,
  WIND = 0x6,
  DIVINE = 0x7,
};
```