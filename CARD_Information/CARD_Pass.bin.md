# CARD_Pass.bin

This file is probably the easiest "prop" file to understand. It is a 4-byte collection of every [Card's Password.](https://yugipedia.com/wiki/Password). There is no header to determine how many cards are in this file. You just read it until the end. 

There doesn't appear to be any use for this file inside the game, however disassembly shows it is loaded, as a result you should ensure it is 4-byte long integers.

The first 404 Bytes in the file are the Game's Token Card passwords, according to the [Wiki](https://yugipedia.com/wiki/Password#Cards_printed_without_a_password) Tokens do not have passwords. (404 Bytes / 4 = 101, 101 Tokens are in the game.)