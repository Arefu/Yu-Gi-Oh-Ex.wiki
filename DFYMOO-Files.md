These files are similar in nature to the [Animslist](https://github.com/Arefu/Yu-Gi-Oh-Ex/wiki/Animslist-Files) files. They allow you to have one large image act as a sprite sheet for multiple smaller images, sort-of reminiscent of GBA days where animation frames used to be part of one big image. \
[Dfymoo](https://github.com/Arefu/Yu-Gi-Oh-Ex/tree/main/File%20Type%20Libraries/Dfymoo) is my current implementation of Loading/Saving the file format. Since there is not a great deal happening in this format this document will cover what I know and limitations of what the game is able to handle.

The file is split into sections denoted by a `~`, there are a few different 'keys' I will denote below as I work out what their meaning is.

***
## Header
The header section of a valid `*.dfymoo` file is `i tk2d 1`\
I believe this is just telling the game to prepare for some valid `tk2d` image, the `i` is *essential* and `1` can seemingly be any integer.\
Then in this section it will list the `w` and `h` of the image, these are the **width** and **height** of the associated image. It is important to note that the game does expect associated images to be PNG files with the same filename (_minus extension_).

***

## DFYMOO Item
There is seemingly no information in the header about the number of 'items' in the current dfymoo, however the game will simply not know about any additional ones unless the user has made a mod/plugin that will add extensive UI overhaul capabilities.\
This section is also simple to understand, there is just one thing that I am not entirely sure on.

```
~
n BlueMaiden_neutral
s 1 265 128 128
~
n Bohman_neutral
s 133 133 128 128
~
n Chojiro_neutral
s 1134 1711 104 127
o 12 1 128 128
```

There is ``n Chojiro_neutral`` which is the exposed `name` given back to the game for this current sprite.
`s` appears to be the dimensions and location. It goes like so; Left, Top, Width, Height
`o` is seemingly optional, I am not sure of the reason for the omission, the value doesn't appear to represent anything on the spritesheet.