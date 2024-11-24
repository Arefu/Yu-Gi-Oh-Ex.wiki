The ZIB files are a sub-archive located inside the game's [DAT](https://github.com/Arefu/Yu-Gi-Oh-Ex/wiki/DAT---TOC-Documentation#dat-file-information) file. They are again a seemingly Other Ocean made creation as I am yet to find evidence they are used in other Yu-Gi-Oh Games, they aren't limited to storing one file type, as they store Card Images, Battle Packs and Decks. Like the DAT this file structure doesn't compress the data it flattens the data into one linear file that is able to be traversed using the "Table of Contents" at the start of the ZIB File being read.

***

The data from a ZIB File should be read in 40 Byte chunks. The first 4 Bytes are the offset which points to the **start** of the File being referenced in this chunk, the second 4 Bytes are the **size** of the File being referenced, then typically I include the remaining bytes as the **File Name** of the file being referenced. Do The ZIB files are a sub-archive located inside the game's [DAT](https://github.com/Arefu/Yu-Gi-Oh-Ex/wiki/DAT---TOC-Documentation#dat-file-information) file. They are again a seemingly Other Ocean made creation as I am yet to find evidence they are used in other Yu-Gi-Oh Games, they aren't limited to storing one file type, as they store Card Images, Battle Packs and Decks. Like the DAT this file structure doesn't compress the data it flattens the data into one linear file that is able to be traversed using the "Table of Contents" at the start of the ZIB File being read.

***

The data from a ZIB File should be read in 40 Byte chunks. The first 4 Bytes are the offset which points to the **start** of the File being referenced in this chunk, the second 4 Bytes are the **size** of the File being referenced, then typically I include the remaining bytes as the **File Name** of the file being referenced. Do not make chunks bigger then 40 bytes, names should be trimmed accordingly
```
00 00 09 11 00 00 04 18 62 70 61 63 6B 5F 42 61 74 74 6C 65 50 61 63 6B 31 2E 62 69 6E 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
```

This is broken down like this
```
File Start - 0x911 
File Size - 0x418
File Name - bpack_BattlePack1.bin
```

We've converted ``62 70 61 63 6B 5F 42 61 74 74 6C 65 50 61 63 6B 31 2E 62 69 6E`` to ASCII, like I said, I include the remaining bytes, but I am unsure if the game reserves these for anything else, so be warned for possible undefined behavior.

There is a 10 byte gap of `0x00` between the Contents and where the File Data starts in the 'archive', when extracting files their size is already been padded to 4 bytes so you do not need to calculate this yourself, when packing however you should pack the file to four bytes, do not alter the original file's size, instead pad it with `0x00` until the size is dividable by 4 with no remainder (mod/%).not make chunks bigger then 40 bytes, names should be trimmed accordingly
```
00 00 09 11 00 00 04 18 62 70 61 63 6B 5F 42 61 74 74 6C 65 50 61 63 6B 31 2E 62 69 6E 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
```

This is broken down like this
```
File Start - 0x911 
File Size - 0x418
File Name - bpack_BattlePack1.bin
```

We've converted ``62 70 61 63 6B 5F 42 61 74 74 6C 65 50 61 63 6B 31 2E 62 69 6E`` to ASCII, like I said, I include the remaining bytes, but I am unsure if the game reserves these for anything else, so be warned for possible undefined behavior.

There is a 10 byte gap of `0x00` between the Contents and where the File Data starts in the 'archive', when extracting files their size is already been padded to 4 bytes so you do not need to calculate this yourself, when packing however you should pack the file to four bytes, do not alter the original file's size, instead pad it with `0x00` until the size is dividable by 4 with no remainder (mod/%).