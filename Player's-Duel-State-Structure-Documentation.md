When you start a Duel with AI (Yet to document verify for MP), the address starting from `0x143497C40` will contain all information pertaining to the current duel, such as Monsters currently in play, Spells set, Cards in Hand, Etc. I'm currently unsure of the size of it in total, but I am aware that P2 (and potentially P3/P4) are sequentially after this block of data in memory.

The previous duel's information will stay in memory until you go to start a new duel. Before the Rock Paper Scissors (Janken) mini-game, the game will `memset` the area of memory of anything previously in it. Once the screen fades to white  it will start setting up the new information. If you are yet to enter a duel, or have just launched the game, this area of memory should be assumed to be `NULL`.

* I've not had a chance to try out MP to find out where the Side Deck is located, one should logically presume it resides somewhere in this data.*

This information here has been implemented and tested using [Yu-Gi-Oh-Ex](https://github.com/Arefu/Yu-Gi-Oh-Ex/tree/main/Dependencies/Yu-Gi-Oh-Ex).

***

*The Addresses are Documented using the g_Player1's Address as the Base Offset.*.\
E.G. If you are adapting this to Player 2, do not change the +HEX offset, change the base PLAYER to Player 2's base.

* g_Player1 = 0x143497C40


### Number of Cards in different areas of play.
| Address | Size| Name | *Notes* | 
|---	|---	|---	|---	|
|`PLAYER + 0xC` | 4 Bytes | Number of Cards in Hand | The game does not process values above 24. |
|`PLAYER + 0x10` | 4 Bytes | Number of Cards in Deck | This value should not go above 120. |
|`PLAYER + 0x14` | 4 Bytes | Number of Cards in Graveyard | This value should not go above 150. |
|`PLAYER + 0x18` | 4 Bytes | Number of Cards in Extra Pile | |
|`PLAYER + 0x1C` | 4 Bytes | Number of Cards in Discard Pile | |

***

## Player's Monster Zone Cards
This does not include Extra Monster Zone Cards.

| Address | Size| Name | *Notes* | 
|---	|---	|---	|---	|
|`PLAYER + 0x4C` | 2 Bytes | Card ID of the Monster in *Player*'s Slot 1 | Assumed to be `0x00` if Card does not exist in slot |
|`PLAYER + 0x4E` | 2 Bytes | Card PIC_Unknown Slot 1 | Unique value per card, unsure of whole purpose, controls what picture/frame loads. |
|`PLAYER + 0x50` | 2 Bytes | Unknown | Unknown |
|`PLAYER + 0x52` | 2 Bytes | Slot 1 Position | Position on Field - Face Down/Def/Atk/Etc |
|`PLAYER + 0x64` | 2 Bytes | Card ID of the Monster in *Player*'s Slot 2 | Assumed to be `0x00` if Card does not exist in slot |
|`PLAYER + 0x66` | 2 Bytes | Card PIC_Unknown Slot 2 | Unique value per card, unsure of whole purpose, controls what picture/frame loads. |
|`PLAYER + 0x68` | 2 Bytes | Unknown | Unknown |
|`PLAYER + 0x6A` | 2 Bytes | Slot 2 Position | Position on Field - Face Down/Def/Atk/Etc |
|`PLAYER + 0x7C` | 2 Bytes | Card ID of the Monster in *Player*'s Slot 3 | Assumed to be `0x00` if Card does not exist in slot |
|`PLAYER + 0x7E` | 2 Bytes | Card PIC_Unknown Slot 3 | Unique value per card, unsure of whole purpose, controls what picture/frame loads. |
|`PLAYER + 0x80` | 2 Bytes | Unknown | Unknown |
|`PLAYER + 0x82` | 2 Bytes | Slot 3 Position | Position on Field - Face Down/Def/Atk/Etc |
|`PLAYER + 0x94` | 2 Bytes | Card ID of the Monster in *Player*'s Slot 4 | Assumed to be `0x00` if Card does not exist in slot |
|`PLAYER + 0x96` | 2 Bytes | Card PIC_Unknown Slot 4 | Unique value per card, unsure of whole purpose, controls what picture/frame loads. |
|`PLAYER + 0x98` | 2 Bytes | Unknown | Unknown |
|`PLAYER + 0x9A` | 2 Bytes | Slot 4 Position | Position on Field - Face Down/Def/Atk/Etc |
|`PLAYER + 0xAC` | 2 Bytes | Card ID of the Monster in *Player*'s Slot 5 | Assumed to be `0x00` if Card does not exist in slot |
|`PLAYER + 0xAE` | 2 Bytes | Card PIC_Unknown Slot 4 | Unique value per card, unsure of whole purpose, controls what picture/frame loads. |
|`PLAYER + 0xB0` | 2 Bytes | Unknown | Unknown |
|`PLAYER + 0xB2` | 2 Bytes | Slot 4 Position | Position on Field - Face Down/Def/Atk/Etc |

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