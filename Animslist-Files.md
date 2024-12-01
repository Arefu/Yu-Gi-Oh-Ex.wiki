These files show the game how to draw static "objects" to a scene, a good example would be the Title Screen. When you launch the game you are presented with a variety of different monsters stylized before entering the game will be your first exposure to files that use this format.

There's not much to these files, however it is important to note, that you seemingly can't add new elements to existing UI, or any new Cards.\
If I see a way to do so, I'll update this documentation, but for now it's safe to assume you're stuck on the 23 the game gives you.


## AnimsList Cropped

For this example, I am going to use Thunder Giant's opening screen as an example of how to read the format.

```
side, 1
Thunder_Giant0_BG, 0, 0, 0
```

Luckily this opening AnimsList only has one element, however the same logic applies to other cards with more elements, such as Red Eyes Black Dragon.\
It can be read like so;
``slide, 1`` Tells the game to slide the selected object vertically, the amount is determined by the third column in the numbers.
``Thunder_Giant0_BG, 0, 0, 0`` The first part is the asset image to be loaded, followed by XY position on screen (LEFT, TOP), finally the amount the image should 'slide' for.

Red Eye's for example looks like this;
```
side, 1
RedEyesBlackDragon_BG, 0, 0, 0
RedEyesBlackDragon_Character.cropped, 0, -30, 30
RedEyesBlackDragon_Red Eye.cropped, 0, 105, 30
```

The Dragon, and its Eyes will follow the same slide motion of 30 up and 30 down, whereas the BG will stay stationary.

 