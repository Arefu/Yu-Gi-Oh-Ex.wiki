These files serve as the "Data File", and "Table of Contents" respectively.\
There's not so much going with these files, it's the content we're after. The game does expect this file in a certain format so look out for the caveats

## TOC File Information

The TOC file is relatively simple that can be read by most people and have a pretty good understanding of what it is trying to store.

```
UT
      2228ce 29 GeneratedSoundBanks\Windows\106579929.wem
      212687 29 GeneratedSoundBanks\Windows\189058116.wem
      27d1d4 28 GeneratedSoundBanks\Windows\23736159.wem
      17b466 29 GeneratedSoundBanks\Windows\264482328.wem
```
_These are the first five lines of the stock file._


The `UT` (0x55 0x54) at the top of the file is *REQUIRED* for the game to parse this correctly, it doesn't appear to be a commonly used storage format, it is likely a creation of [Other Ocean](https://otherocean.com/). The rest of the file is pretty easy to understand, there are slight changes from the previous game, however this iteration allows spaces in the filename, so when parsing the file spit to a max of three columns.

You can break it down like so;

`0x2228CE` - The first column is the Size of the File. (HEX)\
`0x29` - The second column is the Length of the File Name. (Hex)\
`GeneratedSoundBanks\Windows\106579929.wem` - The third column is the File Name. (STRING)


The File Size is not inclusive of the 4Byte padding *required*, e.g. when you read this size account for the file to be padded to the nearest even 4 byte mark. So if the file is `0xBE7EE` Bytes, which in DEC is `780270` it should be incremented until dividable by 4 with no remainder (mod/%) (`780272`). Do not put the padded size back inside the TOC, use the actual size of the file you've packed.

***

## DAT File Information

The DAT file is a proprietary storage format, it is pretty unique in being what I like to think of as a 'flat pack' collection of files, the best way to think of it is like a custom take on a traditional ZIP file but isn't compatible.

There is not much to really expect about this file, but when you repack the files, they need to be padded to the 4 byte marker regardless of File Size. If the File Size of the file you are wanting to pack does not divide by 4 with no remainder (mod/%) then the game will not be able to read this.