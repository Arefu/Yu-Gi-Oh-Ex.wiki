# CARD_Same.bin

This file's format is easy to understand, it groups all Cards by Konami's ID number, if you're not I mean, it has the following data structure:
```3F 0F 3E 0F 00 00```
It is broken down to two chunks, the primary card, and all that are similar to it, in this case, the `00 00` denotes that the grouped cards always act of the target card, regardless of effect, like so:

`3F 0F`
`3E 0F`

If we convert these to Int16 Little Endian we get:

`3903`
`3902`

There is a value of `00 01` or `256` that appears to say the primary cards acts as the secondary card due to its effect or condition. E,G:

`A6 19` -> [Elemental HERO Neo Bubbleman](https://yugipedia.com/wiki/Elemental_HERO_Neo_Bubbleman)

`F9 18` -> [Elemental HERO Bubbleman](https://yugipedia.com/wiki/Elemental_HERO_Bubbleman)

Neo Bubbleman is treated as a Bubbleman due to its effect, or:

`E2 36` -> [Avendread Savior](https://yugipedia.com/wiki/Avendread_Savior)

`98 33` -> [Revendread Slayer](https://yugipedia.com/wiki/Revendread_Slayer)

Both `00 00` and `00 01` are required after each collection of cards. 