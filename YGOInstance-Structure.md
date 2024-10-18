Inside WinMain there is a a byte array that's about 3000 odd bytes long and passed between quite a few different functions.

I've assumed this is actually a struct, since it's that long, I can't really hope to index every property with a proper name, but I am still going to take a rough stab at it.


`0x1408CA6A0` Sets up most of the internal structure of it, it mostly just seems to be a Struct that holds all the information relating to the current window, various callbacks for Steam related functions, VFTables for different parts of the game.

The rough C style structure of it should be like this

