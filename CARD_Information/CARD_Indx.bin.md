# CARD_Indx.bin

`CARD_Indx` acts as the **glue** between card name/description data and the card files, there is one for each language, and they contain a sort of kvp system to link a Card's Name and Description to the relevant CARD_Name and CARD_Desc files.

Each entry in `CARD_Indx` is a pair of offsets:

- One offset points to the **start of the card’s name** in `CARD_Name`
- One offset points to the **start of the card’s description** in `CARD_Desc`

These offsets are `ushort` values (2 bytes each), so each `CARD_Indx` entry is 4 bytes total. The values read are in little endian, you will need to convert them to big in order to read correct offsets. When you're reading strings from the other files, you would start at this offset and read a null terminated string. 

For example;

If the first entry in CARD_Indx is:
`04 00 00 00 04 00 00 00`

Convert each to big endian: `04 00 00 00` -> `00 00 00 04`

Then:
- The name starts at byte 4 of CARD_Name_{Language}.bin
- The description starts at byte 4 of CARD_Desc_{Language}.bin

Read each as a null-terminated string in each file starting at the offset you read from CARD_Indx, repeat until end of file.