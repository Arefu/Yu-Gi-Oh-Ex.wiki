The `*.BND` files contain the UI strings for the game in various languages. The files use [UTF-16](https://en.wikipedia.org/wiki/UTF-16) encoding and thus support Japanese Character Rendering. 

I have not done much testing with this file format with regards to adding additional items. It appears the game uses an internal offset counter to determine what string is drawn in what area of the UI and not stored in this file.


***

The first 4 Bytes of the file are what I call the "header" which I use loosely because it is more just the number of strings in the file.
```00 00 04 BD``` In DEC it is 1213 it is the number of strings in the relevant file, all default game strings have 1213 items. The rest is not a new format, it is a vague cousin to a ZIB file, it is laid out in a flat structure where there is a preceding series of offsets, followed by the content of each string. There is no noticeable terminating character at the end of each string, you will need to calculate this and populate the offsets accordingly.