When you start a Duel with AI (Yet to document verify for MP), the address starting from `0x143497C40` will contain all information pertaining to the current duel, such as Monsters currently in play, Spells set, Cards in Hand, Etc. I'm currently unsure of the size of it in total, but I am aware that P2 (and potentially P3/P4) are sequentially after this block of data in memory.

Tthe previous duel's information will stay in memory until you go to start a new duel, that's when the game will memset the area, and start setting up the new information. If you are yet to enter a duel, or have just launched the game, this area of memory should be assumed to be `NULL`.



This information here has been implemented and tested using [Yu-Gi-Oh-Ex](https://github.com/Arefu/Yu-Gi-Oh-Ex/tree/main/Dependencies/Yu-Gi-Oh-Ex).

***

*The Addresses are Documented using the current Player's Address As The Base Offset.*.\
E.G. If you are adapting this to Player 2, do not change the +HEX offset, change the base 0x143497C40 to Player 2's base.

| Address | Size| Name | *Notes* | 
|---	|---	|---	|---	|
|`0x143497C40 + 0xC` | 4 Bytes | Number of Cards in Hand | The game does not process values above 24. |
|`0x143497C40 + 0x10` | 4 Bytes | Number of Cards in Deck | |
|`0x143497C40 + 0x14` | 4 Bytes | Number of Cards in Graveyard | |
|`0x143497C40 + 0x18` | 4 Bytes | Number of Cards in Extra Pile | |
|`0x143497C40 + 0x1C` | 4 Bytes | Number of Cards in Discard Pile | |
 