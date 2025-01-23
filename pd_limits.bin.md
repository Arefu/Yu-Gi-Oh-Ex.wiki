Ah, `pd_limits.bin`, the file that most people don't know is the one they want to remove to get rid of ban lists until they learn it's the one they need to get rid of to remove ban lists.  Well Billy, you know that you don't need to install anything to get rid of it, nor alter the way you play your vanilla game, [see here for more info.](https://github.com/Arefu/Yu-Gi-Oh-Ex/wiki/Tools-Documentation). Enough shameless advertising let's get into how pd_limts works.

***

This card has a very rough structure of;
```cpp
short NumberOfForbidden
short Forbidden[NumberOfForbidden]
short NumberOfLimited
short Limited[NumberOfLimited]
short NumberOfSemiLimited
short SemiLimited[NumberOfSemiLimited]
```
All entries in `Forbidden`/`Limited`/`Semi-Limited` are two bytes long, and are the card ID once converted from Little Endian [Hex to Dec](https://www.save-editor.com/tools/wse_hex.html)

***

The file seemingly has no fixed size so you can make it as large as you'd like, E.G. You may want to play with cards from the first season of Yu-Gi-Oh with friends, or make your own complex ban list.

There are three categories in the file.
1. [Forbidden](https://yugipedia.com/wiki/Forbidden)
2. [Limited](https://yugipedia.com/wiki/Limited)
3. [Semi-Limited](https://yugipedia.com/wiki/Semi-Limited)

Each start with the number of cards in that category, so when you're parsing the file, you should only read the amount that is returned by this read to not include over top of other ban lists.


The file is encoded using Big Endian, and should be converted to Little when parsing data, and all Card IDs are Yu-Gi-Oh's, Not the game's [INTL](https://github.com/Arefu/Yu-Gi-Oh-Ex/wiki/Yu%E2%80%90Gi%E2%80%90Oh-Card-IDs-to-Internal-IDs) one.