# CARD_PackID

This file is another simple one containing each [Card's Number](https://yugipedia.com/wiki/Card_Number).
They are each `16` bytes long, this file however does not allocate 2 bytes per char, so it is is a bit of a strange choice, so JP localization seemingly doesn't apply.

When reading it, you can just parse it directly as the string can trail with the `00`s, when parsing, you should strip them out.

You can see some examples;

`53 45 43 45 2D 4A 50 30 35 39 00 00 00 00 00 00` -> `SECE-JP059` [Nephe Shaddoll Fusion](https://yugipedia.com/wiki/Nephe_Shaddoll_Fusion)

`45 45 31 2D 4A 50 32 34 33 00 00 00 00 00 00 00` -> `EE1-JP243` [Legendary Flame Lord](https://yugipedia.com/wiki/Legendary_Flame_Lord)

`53 50 54 52 2D 4A 50 30 30 33 00 00 00 00 00 00` -> `SPTR-JP003` [Yosenju Kama 1](https://yugipedia.com/wiki/Yosenju_Kama_1)


There are also, some other variants that are not directly their Card Number, for example

`28 42 37 29 2D 30 38 00 00 00 00 00 00 00 00 00` -> `(B7)-08` [Mushroom Man](https://yugipedia.com/wiki/Mushroom_Man)
These mean they are from a specific [Booster Pack](https://yugipedia.com/wiki/Booster_pack), in this case it is [Booster 7](https://yugipedia.com/wiki/Booster_7).

`28 56 32 29 2D 30 32 00 00 00 00 00 00 00 00 00` -> `(V2)-02` [Zombie Warrior](https://yugipedia.com/wiki/Zombie_Warrior)
These are from a [Core Booster](https://yugipedia.com/wiki/Core_Booster). Specifically [Vol. 2](https://yugipedia.com/wiki/Vol.2).