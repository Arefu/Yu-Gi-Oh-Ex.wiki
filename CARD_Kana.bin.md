# CARD_Kana.bin

This file actually is a combination of three, it is `CARD_Kana1_#.bin`, `CARD_Kana2_#.bin`, and `CARD_Kana3_#.bin`. Where # is, is the language letter you wish to load, `E = English`, `F = French`, `G = German`, `I = Italian`, `J = Japanese`, and `R = Russian`. The file format is a bit quirky since Japanese requires two bytes per character, and `00` is usually considered a [null-terminator](https://en.wikipedia.org/wiki/Null-terminated_string).  So be mindful of what language you are reading in to know if you need to trim it or not.

Basically if you read each file in a HEX Editor, you'll see, `I` `n` `s` in the first real card offset. This file has a reserved empty 2 byte string, reserved for what I think is the [Backing](https://yugipedia.com/wiki/Card_backing). Though, as you read through in 2 byte chunks you get a 3-letter representation of the card at that offset.

I am not entirely sure why it's used, but since it shortens strings and keeps the letters in order (from what I've read, please correct me if this is wrong!), it might aid in helping the Trunk sort by name. I am not sure, so take this file with a grain of salt.

I have not researched limitations, I have chosen to enforce the restriction of ensuring the `Kana` is exactly three letters, however this may not be necessary.