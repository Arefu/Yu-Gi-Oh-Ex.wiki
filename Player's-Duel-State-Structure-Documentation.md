When you start a Duel with AI (Yet to document verify for MP), the address starting from `0x143497C40` will contain all information pertaining to the current duel, such as Monsters currently in play, Spells set, Cards in Hand, Etc. I'm currently unsure of the size of it in total, but I am aware that P2 (and potentially P3/P4) are sequentially after this block of data in memory.

The previous duel's information will stay in memory until you go to start a new duel. Before the Rock Paper Scissors (Janken) mini-game, the game will `memset` the area of memory of anything previously in it. Once the screen fades to white  it will start setting up the new information. If you are yet to enter a duel, or have just launched the game, this area of memory should be assumed to be `NULL`. I've not had a chance to try out MP to find out where the Side Deck is located, one should logically presume it resides somewhere in this data.

This information here has been implemented and tested using [Yu-Gi-Oh-Ex](https://github.com/Arefu/Yu-Gi-Oh-Ex/tree/main/Dependencies/Yu-Gi-Oh-Ex).

***

*The Addresses are Documented using the g_Player1's Address as the Base Offset.*.\
E.G. If you are adapting this to Player 2, do not change the +HEX offset, change the base PLAYER to Player 2's base.

* g_Player1 = 0x143497C40

Position of Card has the following valid values;
```
0 = Face Down Attack
1 = Face Down Defense
256 = Attack
257 = Defense
```

### Number of Cards in different areas of play.
| Address | Size| Name | *Notes* | 
|---	|---	|---	|---	|
|`PLAYER + 0xC` | 4 Bytes | Number of Cards in Hand | The game does not process values above 24. |
|`PLAYER + 0x10` | 4 Bytes | Number of Cards in Deck | This value should not go above 120. |
|`PLAYER + 0x14` | 4 Bytes | Number of Cards in Graveyard | This value should not go above 150. |
|`PLAYER + 0x18` | 4 Bytes | Number of Cards in Extra Pile | This value should not go above 145. |
|`PLAYER + 0x1C` | 4 Bytes | Number of Cards in Discard Pile | |

***

## Player's Monster Zone Cards
This does not include Extra Monster Zone Cards.

| Address | Size| Name | *Notes* | 
|---	|---	|---	|---	|
|`PLAYER + 0x4C` | 2 Bytes | Card ID of the Monster in *Player*'s Slot 1 | Card ID (Yugioh-Card Database ID) |
|`PLAYER + 0x4E` | 2 Bytes | Card PIC_Unknown Slot 1 | Unique value per card, unsure of whole purpose, controls what picture/frame loads. |
|`PLAYER + 0x50` | 2 Bytes | Unknown | Unknown |
|`PLAYER + 0x52` | 2 Bytes | Slot 1 Position | *Position of Card* |
|`PLAYER + 0x64` | 2 Bytes | Card ID of the Monster in *Player*'s Slot 2 | Card ID (Yugioh-Card Database ID) |
|`PLAYER + 0x66` | 2 Bytes | Card PIC_Unknown Slot 2 | Unique value per card, unsure of whole purpose, controls what picture/frame loads. |
|`PLAYER + 0x68` | 2 Bytes | Unknown | Unknown |
|`PLAYER + 0x6A` | 2 Bytes | Slot 2 Position | *Position of Card* |
|`PLAYER + 0x7C` | 2 Bytes | Card ID of the Monster in *Player*'s Slot 3 | Card ID (Yugioh-Card Database ID) |
|`PLAYER + 0x7E` | 2 Bytes | Card PIC_Unknown Slot 3 | Unique value per card, unsure of whole purpose, controls what picture/frame loads. |
|`PLAYER + 0x80` | 2 Bytes | Unknown | Unknown |
|`PLAYER + 0x82` | 2 Bytes | Slot 3 Position | *Position of Card* |
|`PLAYER + 0x94` | 2 Bytes | Card ID of the Monster in *Player*'s Slot 4 | Card ID (Yugioh-Card Database ID) |
|`PLAYER + 0x96` | 2 Bytes | Card PIC_Unknown Slot 4 | Unique value per card, unsure of whole purpose, controls what picture/frame loads. |
|`PLAYER + 0x98` | 2 Bytes | Unknown | Unknown |
|`PLAYER + 0x9A` | 2 Bytes | Slot 4 Position | *Position of Card* |
|`PLAYER + 0xAC` | 2 Bytes | Card ID of the Monster in *Player*'s Slot 5 | Card ID (Yugioh-Card Database ID) |
|`PLAYER + 0xAE` | 2 Bytes | Card PIC_Unknown Slot 4 | Unique value per card, unsure of whole purpose, controls what picture/frame loads. |
|`PLAYER + 0xB0` | 2 Bytes | Unknown | Unknown |
|`PLAYER + 0xB2` | 2 Bytes | Slot 4 Position | *Position of Card* |

***

## Player's Spell/Trap Zone Cards
This includes Pendulum monsters that can be summoned on the 'left' and 'right' of the board.

| Address | Size| Name | *Notes* | 
|---	|---	|---	|---	|
|`PLAYER + 0xF4` | 2 Bytes | Card ID of the Card in *Player*'s Slot 1 | Card ID (Yugioh-Card Database ID), can also be Pendulum Monster. |
|`PLAYER + 0xF6` | 2 Bytes | Card PIC_Unknown Slot 1 | Unique value per card, unsure of whole purpose, controls what picture/frame loads. |
|`PLAYER + 0xF8` | 2 Bytes | Unknown | Unknown |
|`PLAYER + 0xFA` | 2 Bytes | Slot 1 Position | *Position of Card* |
|`PLAYER + 0x10C` | 2 Bytes | Card ID of the Monster in *Player*'s Slot 2 | Card ID (Yugioh-Card Database ID) |
|`PLAYER + 0x10E` | 2 Bytes | Card PIC_Unknown Slot 2 | Unique value per card, unsure of whole purpose, controls what picture/frame loads. |
|`PLAYER + 0x110` | 2 Bytes | Unknown | Unknown |
|`PLAYER + 0x112` | 2 Bytes | Slot 2 Position | *Position of Card* |
|`PLAYER + 0x124` | 2 Bytes | Card ID of the Monster in *Player*'s Slot 3 | Card ID (Yugioh-Card Database ID) |
|`PLAYER + 0x126` | 2 Bytes | Card PIC_Unknown Slot 3 | Unique value per card, unsure of whole purpose, controls what picture/frame loads. |
|`PLAYER + 0x128` | 2 Bytes | Unknown | Unknown |
|`PLAYER + 0x12A` | 2 Bytes | Slot 3 Position | *Position of Card* |
|`PLAYER + 0x13C` | 2 Bytes | Card ID of the Monster in *Player*'s Slot 4 | Card ID (Yugioh-Card Database ID) |
|`PLAYER + 0x13E` | 2 Bytes | Card PIC_Unknown Slot 4 | Unique value per card, unsure of whole purpose, controls what picture/frame loads. |
|`PLAYER + 0x140` | 2 Bytes | Unknown | Unknown |
|`PLAYER + 0x142` | 2 Bytes | Slot 4 Position | *Position of Card* |
|`PLAYER + 0x154` | 2 Bytes | Card ID of the Monster in *Player*'s Slot 5 | Card ID (Yugioh-Card Database ID) |
|`PLAYER + 0x156` | 2 Bytes | Card PIC_Unknown Slot 4 | Unique value per card, unsure of whole purpose, controls what picture/frame loads. |
|`PLAYER + 0x158` | 2 Bytes | Unknown | Unknown |
|`PLAYER + 0x15A` | 2 Bytes | Slot 4 Position | *Position of Card* |

***

### Player Field Spell Card
Since both players can have a spell active at the same time this card isn't unique to both players.

| Address | Size| Name | *Notes* | 
|---	|---	|---	|---	|
|`PLAYER + 0x16C` | 2 Bytes | Card ID of the Field Spell in *Player*'s Slot | Card ID (Yugioh-Card Database ID) |
|`PLAYER + 0x16E` | 2 Bytes | Card PIC_Unknown Slot 1 | Unique value per card, unsure of whole purpose, controls what picture/frame loads. |
|`PLAYER + 0x170` | 2 Bytes | Unknown | Unknown |
|`PLAYER + 0x172` | 2 Bytes | Slot 1 Position | *Position of Card* |

***

## Player Hand Cards
The game doesn't process above 24 it seems, so you should remember that when implementing it yourself. Here is an example of the First, Fifth, and Tenth.
| Address | Size| Name | *Notes* | 
|---	|---	|---	|---	|
| `PLAYER + 0x19C` | 2 Bytes | CardID | The Card ID for the Card |
| `PLAYER + 0x19E` | 2 Bytes UNK | Something to do with Card properties |
| `PLAYER + 0x1AC` | 2 Bytes | CardID | The Card ID for the Card |
| `PLAYER + 0x1AE` | 2 Bytes UNK | Something to do with Card properties |
| `PLAYER + 0x1C0` | 2 Bytes | CardID | The Card ID for the Card |
| `PLAYER + 0x1C2` | 2 Bytes UNK | Something to do with Card properties |

***

### Player's Deck Cards
Given the nature of this being dynamically sized based on Player's Deck size, this series of data should be parsed in accordance with how many cards is in `PLAYER + 0x10`, to a max of 120 cards. The first starts at + `0x37C`, I have demonstrated the 1st, 40th and 60th card accordingly.

| Address | Size| Name | *Notes* | 
|---	|---	|---	|---	|
|`PLAYER + 0x37C` | 2 Bytes | Player's First Card | Card ID |
|`PLAYER + 0x37E` | 2 Bytes | Player's First Card PIC_Unknown | Unique value per card, unsure of whole purpose, controls what picture/frame loads. |
|`PLAYER + 0x418` | 2 Bytes | Player's Fortieth Card | Card ID |
|`PLAYER + 0x41A` | 2 Bytes | Player's Fortieth Card PIC_Unknown | Unique value per card, unsure of whole purpose, controls what picture/frame loads. |
|`PLAYER + 0x468` | 2 Bytes | Player's Sixtieth Card | Card ID |
|`PLAYER + 0x46A` | 2 Bytes | Player's Sixtieth Card PIC_Unknown | Unique value per card, unsure of whole purpose, controls what picture/frame loads. |


***

### Player's Extra Cards
Given the nature of this being dynamically sized based on the Player's Extra Deck size, this series of data should be parsed in accordance with how many cards is in `PLAYER + 0x18`, to a max of 150 cards. The first starts at + `0x55C`, I have demonstrated the 1st, 5th and 10th card accordingly.

| Address | Size| Name | *Notes* | 
|---	|---	|---	|---	|
|`PLAYER + 0x55C` | 2 Bytes | First Extra Deck Card | Card ID |
|`PLAYER + 0x55E` | 2 Bytes | First Extra Deck Card PIC_Unknown | Unique value per card, unsure of whole purpose, controls what picture/frame loads. |
|`PLAYER + 0x56C` | 2 Bytes | Fifth Card in Extra Deck | Card ID |
|`PLAYER + 0x56E` | 2 Bytes | Fifth Card in Extra Deck PIC_Unknown | Unique value per card, unsure of whole purpose, controls what picture/frame loads. |
|`PLAYER + 0x580` | 2 Bytes | Extra Deck's Tenth Card | Card ID |
|`PLAYER + 0x582` | 2 Bytes | Extra Deck 's Tenth Card PIC_Unknown | Unique value per card, unsure of whole purpose, controls what picture/frame loads. |

***

### Player's Graveyard Cards
Given the nature of this being dynamically sized based on Player's Graveyard size, this series of data should be parsed in accordance with how many cards is in `PLAYER + 0x14`, to a max of 150 cards. The first starts at + `0x7B4`, I have demonstrated the 1st, 40th and 60th card accordingly.

| Address | Size| Name | *Notes* | 
|---	|---	|---	|---	|
|`PLAYER + 0x7B4` | 2 Bytes | First Graveyard Card | Card ID |
|`PLAYER + 0x7B6` | 2 Bytes | First Graveyard Card PIC_Unknown | Unique value per card, unsure of whole purpose, controls what picture/frame loads. |
|`PLAYER + 0x850` | 2 Bytes | Fortieth Card in Graveyard| Card ID |
|`PLAYER + 0x852` | 2 Bytes | Fortieth Card in Graveyard PIC_Unknown | Unique value per card, unsure of whole purpose, controls what picture/frame loads. |
|`PLAYER + 0x8A0` | 2 Bytes | Graveyard's Sixtieth Card | Card ID |
|`PLAYER + 0x8A2` | 2 Bytes | Graveyard's Sixtieth Card PIC_Unknown | Unique value per card, unsure of whole purpose, controls what picture/frame loads. |