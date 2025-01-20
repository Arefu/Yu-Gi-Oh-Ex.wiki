Ah, `pd_limits.bin`, the file that most people don't know is the one they want to remove to get rid of ban lists until they learn it's the one they need to get rid of to remove ban lists.  Well Billy, you know that you don't need to install anything to get rid of it, nor alter the way you play your vanilla game, [see here for more info.](https://github.com/Arefu/Yu-Gi-Oh-Ex/wiki/Tools-Documentation). Enough shameless advertising let's get into how pd_limts works.

***

This card has a very rough structure of;
```cpp
short NumberOfForbidden
short Forbidden[NumberOfForbidden]
short NumberOfLimited
short Limited[NumberOfLimited]
```
All entries in `Forbidden` and `Limited` are two bytes long, and are the card ID once converted from Little Endian [Hex to Dec](https://www.save-editor.com/tools/wse_hex.html)

***

The file has no fixed size, it starts with a 2-Byte number of cards that are in that category, using [Yugipedia](https://yugipedia.com/wiki/Cannon_Soldier) and `A6 11` (Little Endian DEC: `4518`), you can assume the first category is [Forbidden](https://yugipedia.com/wiki/Forbidden). As  mentioned before, there is no fixed size on how big or small this file can be, you should *always* read in 2 Byte increments until you reach the value returned on the first read. I.E (Thanks [PDLimits!](https://github.com/Arefu/Yu-Gi-Oh-Ex/tree/main/File%20Type%20Libraries/PDLimits)):
```csharp
_ForbiddenCount = _Reader.ReadUInt16();

_Forbidden = new List<int>();
for (int i = 0; i < _ForbiddenCount; i++)
{
    _Forbidden.Add(_Reader.ReadUInt16());
}
```

There is no delimiter between lists, it just continues on to then read the Limited list.
