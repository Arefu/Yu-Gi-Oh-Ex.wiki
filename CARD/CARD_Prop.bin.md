# CARD_Prop.bin

This file is probably the one everyone wants to know what it does, and how to edit it, and all that fun stuff without actually knowing what it is. It is the most complicated file out of all CARD information files purely based on the fact it uses [Bit shifting](https://en.wikipedia.org/wiki/Bitwise_operation#Bit_shifts) as a way to pack the data to keep the file small. This of course, makes it almost impossible to read as a human, and about as impossible to edit as a human, as changing one byte will have effects you might not expect, or worse.

The structure of the file is each card gets 8 bytes to define its properties.

```
YGO::CARDS::KONAMI_ID_CARD_PROPS[v23].CardID = v22;
YGO::CARDS::KONAMI_ID_CARD_PROPS[v23].ATK = (*(v18 - 1) >> 9) & 511;
YGO::CARDS::KONAMI_ID_CARD_PROPS[v23].DEF = *(v18 - 1) & 511;
YGO::CARDS::KONAMI_ID_CARD_PROPS[v23].Kind = (*v18 >> 25) & 63;
YGO::CARDS::KONAMI_ID_CARD_PROPS[v23].Attribute = (*v18 >> 21) & 15;
YGO::CARDS::KONAMI_ID_CARD_PROPS[v23].Level = (*v18 >> 17) & 15;
YGO::CARDS::KONAMI_ID_CARD_PROPS[v23].Icon = (*v18 >> 14) & 7;
YGO::CARDS::KONAMI_ID_CARD_PROPS[v23].Type = (*v18 >> 9) & 31;
YGO::CARDS::KONAMI_ID_CARD_PROPS[v23].Field_12 = (*v18 >> 5) & 15;
YGO::CARDS::KONAMI_ID_CARD_PROPS[v23].LimitedStatus = (*v18 >> 3) & 3;
```

This is taken from my IDA Database, you can can also look at the [CARD_Props](https://github.com/Arefu/Yu-Gi-Oh-Ex/blob/main/File%20Type%20Libraries/CARD_Props/CARD_Props.cs#L236) implementation, this might still be hard to read, that is the nature of bit shifting. You're not dumb.

You should consider it like this, we'll use the Insect Monster Token as an example to decode it. Given the way the game works this is done in two sections from the 8 bytes, so the following is broken into those two sections.

`3C 8F 02 05 95 0A 28 08`

Is the raw bytes but we will use the first 4 bytes of `3C 8F 02 05`, since this file is little endian we also need to flip the order of the bytes `05 02 8F 3C`, after which we will convert it into binary you end up with the following:

`00000101000000101000111100111100`

So we first start by taking a section for the Card ID, that has a max value of `16383`, which needs 14 bits to represent, to get this value, you "turn on" the binary inputs for each value, if you don't know what that means you will need to look into [binary arithmatic](https://en.wikipedia.org/wiki/Binary_number) it is similar to sub-netting if you have experience with any form of networking with how you turn on the bits to create the subnet mask.

So once we have our 14 bits, we're left with;

`00111100111100`

That can be translated back into decimal by calculating all the bits that are on and their position, when read from left to right the bits are assigned from highest to lowest like so:

`0`: Position 8192 = Off
`0`: Position 4096 = Off
`1`: Position 2048 = On
`1`: Position 1024 = On
`1`: Position 512 = On
`1`: Position 256 = On
`0`: Position 128 = Off
`0`: Position 64 = Off
`1`: Position 32 = On
`1`: Position 16 = On
`1`: Position 8 = On
`1`: Position 4 = On
`0`: Position 2 = Off
`0`: Position 1 = Off

When we sum all the `On` values, 4, 8, 16, 32, 256, 512, 1024, 2048 we get `3900` the Konami Id for [Insect Monster Token](https://yugipedia.com/wiki/3900) as we expected.

Now those bytes have been "used", we discard them from the original binary, so we have the following remaining

`000001010000001010`

Then Attack and Defense each have a max value of `511`, this needs 9 bits to represent their values, though the max value can only be 511 due to their resultant attack being times by 10, E.G, [Blue-Eyes White Dragon](https://yugipedia.com/wiki/Blue-Eyes_White_Dragon) has 3000 ATK, this would be 300 when read from these values, then times by 10 during usage in game.

So, we will use the same example for both ATK/DEF here because their values are the same so the logic doesn't differ, cards that have different ATK/DEF would of course have to have their calculated separately

The first 9 bits are

`000001010`

`0`: Position 256 = Off
`0`: Position 128 = Off
`0`: Position 64 = Off
`0`: Position 32 = Off
`0`: Position 16 = Off
`1`: Position 8 = On
`0`: Position 4 = Off
`1`: Position 2 = On
`0`: Position 1 = Off

The result value is 10, and since Insect Monster Token has 100 attack/defense, we know this when times it by 10 is `100`.

We have now decoded the first four bytes of the card props, the rest is the information about the card such as level, type, and so on. The bytes used are the second 4, in our case it is `95 0A 28 08`, and again reverse the endian we get `08 28 0A 95`, again, converted to binary we get

`00001000001010000000101010010101`

These bytes are a bit confusing, they discard 1 bit at the start of each card, I am not sure what the significance of it is, so we get the following binary back.

`0000100000101000000010101001010`

From here we take from the right, the first value is the [Type of Card](https://yugipedia.com/wiki/Card_Type) of card it is, with a max value of 63 which needs 6 bits to represent, so we have `001010`, which when we calculate the logic on

`0`: Position 32 = Off
`0`: Position 16 = Off
`1`: Position 8 = On
`0`: Position 4 = Off
`1`: Position 2 = On
`0`: Position 1 = Off

It comes out to 10, which internally the game treats as a [Token](https://yugipedia.com/wiki/Monster_Token) Card. We now have the following bits left over

`0000100000101000000010101`

The next value is the Card's [Attribute](https://yugipedia.com/wiki/Attribute), it has a max value of 15, which needs 4 bits to represent, so we take `0101` which can be translated back into decimal again using our table

`0`: Position 8 = Off
`1`: Position 4 = On
`0`: Position 2 = Off
`1`: Position 1 = On

The final sum is 5, which the game treats internally as an [Earth](https://yugipedia.com/wiki/EARTH) Card, again the next value from the game has a max value of 15, so we are again only taking 4 bits, which is `0001`, if you need a table for it

`0`: Position 8 = Off
`0`: Position 4 = Off
`0`: Position 2 = Off
`1`: Position 1 = On

When translated back you get 1, this is the Monster's [Level](https://yugipedia.com/wiki/Level).

You would now have `00001000001010000` Left over as your bytes. The next value is the Card's [Property](https://yugipedia.com/wiki/Property) It is only used for Spell and Trap cards. The max value is 7, which needs 3 bytes to represent, `000`. Since they are all zero, there is nothing to sum, the resultant value is therefor 0. Moving onto the next value, its max value is 31 which needs 5 bits to represent, `01010`, this value is the Cards' [Type](https://yugipedia.com/wiki/Type), the table is

`0`: Position 8 = Off
`1`: Position 4 = On
`0`: Position 2 = Off
`1`: Position 1 = On

With a result value of 10, which translates back to [Insect](https://yugipedia.com/wiki/Insect) in the game. The last bits are now `000010000`, with these two having a max value of 15, which needs 4 bits to represent, the first of which would be `0000`, resulting in 0, and the next would be `0001` which would result in 1.

My disassembly has this showing differently however, I believe this is altered later in the game's loading, I'll update this once I find out where, and how.

You can see, here though that we have got all the properties you expect to find on cards, you will need to read in 8 byte chunks to progress through the file, the first 8 empty bytes are the "empty" card found at index zero most times, and it is not considered a valid card. You can use the Konami ID of the card to know which one you are one for any properties.
