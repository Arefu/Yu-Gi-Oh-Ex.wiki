# CARD_Indx.bin

`CARD_Indx` acts as the **glue** between card name/description data and the card files, there is one for each language, and they contain a sort of kvp system to link a Card's Name and Description to the relevant CARD_Name and CARD_Desc files.

Each entry in `CARD_Indx` is a pair of offsets:

- One offset points to the **start of the card’s name** in `CARD_Name`
- One offset points to the **start of the card’s description** in `CARD_Desc`

These offsets are `ushort` values (2 bytes each), so each `CARD_Indx` entry is 4 bytes total. The values read are in little endian, you will need to convert them to big in order to read correct offsets. When you're reading strings from the other files, you would start at this offset and read a null terminated string. 