These files show the game how to draw static "objects" to a scene, mainly a Duel, and the Title Screen. When you launch the game you are presented with a variety of different monsters stylized before entering the game will be your first exposure to files that use this format. All measurements taken are in Pixels. It does not appear that you are able to scroll vertically in a scene.

## AnimList Cropped

For this example, I am going to use Thunder Giant's opening screen as an example of how to read the format.

```
side, 1
Thunder_Giant0_BG, 0, 0, 0
```

Luckily this opening AnimList only has one element, however the same logic applies to other cards with more elements, such as Red Eyes Black Dragon.\
It can be read like so;

``side, 1`` This will determine which side of the screen the Game's Title Screen is to be drawn on, 0 is the Left side, 1 is the Right side.
``Thunder_Giant0_BG, 0, 0, 0`` The first part is the asset image to be loaded, followed by XY position on screen (LEFT, TOP), finally the amount the image should 'slide' for. 

Red Eye's for example looks like this;
```
side, 1
RedEyesBlackDragon_BG, 0, 0, 0
RedEyesBlackDragon_Character.cropped, 0, -30, 30
RedEyesBlackDragon_Red Eye.cropped, 0, 105, 30
```

The Dragon, and its Eyes will follow the same side motion of 30 up and 30 down, whereas the BG will stay stationary.

*Negative Values are tolerated, as they will just be drawn off frame, like when you are editing pictures and extend past the layers borders.*

 ## AnimList 
These files exist for some arenas, they add dynamic objects to the field. Their files are laid out the same way as Cropped AnimLists, however the Game's title is not drawn, so the side direct is not needed.

An example from the `blimp` arena is as follows;
```ground, 0, 0, 0
cloud, 85, 47, 50
cloud, 1398, 159, 10
cloud, -50, 725, 30
cloud, 1492, 642, 20
platform, 0, 0, 0
```

Inside the directory with this animlist file are the files this references. You are able to redraw an object again by specifying its filename without the extension if you wish for multiple to be drawn.
`ground` being the filename, then the numbers `0, 0, 0` the first two are assumed to be TOP and LEFT respectively, and then the third is the amount the "object" will move along the vertical axis.

