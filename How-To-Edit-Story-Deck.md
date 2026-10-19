> **There's an easier way now!** The [Decks](WolfX-‐-Decks) page edits any deck straight from the game data, no extracting `decks.zib` needed. This page is kept for the old workflow.

You may wish to change a Deck used in the Story, you can view [Decks in Stories](Decks-Used-In‐Game) to see where each is used, and by who. This guide assumes that you want to **change** a default story deck.

You can do so within WolfX, you will need an extracted copy of `decks.zib`, you can follow [Changing a Card's Art](Changing-A-Card's-Art#step-1-locate-the-card-art) for extracting ZIB files.

You use `YDC Manager` to view the content of the Deck. I recommend, when you've selected the `YDC Manager` tab, that you click `File -> Load Game`, and select your extracted `YGO_2020` folder. This isn't strictly needed, but you will get a lot more Open File Dialogs then you do otherwise. 

![WolfX -> YDC Manager -> Load Game](.RES/WolfX_YDCManager_LoadGame.png)

When you have done that, I again, suggest turning off `Use Card IDs`, and if you've changed a lot of images, or forget which monster is by name alone, you can turn on `Load Pictures` by toggling their respect checkboxes.

![WolfX -> YDC Manager -> Toggle Bnoxes](.RES/WolfX_YDCManager_ToggleBoxes.png)

# Adding / Removing Cards From A Deck

For this section of the guide, I will be using Yugi's default Deck from `The Duelist Kingdom`. You can see under `Deck Editing Tools`, that you are able to `Add`, `Remove`, and `Replace`.  Currently only Simple Add box is supported, which uses Konami ID's to view.

![WolfX -> YDC Manager -> Deck View](.RES/WolfX_YDCManager_DeckView.png) 

You can add Cards to the [Extra Deck](https://yugipedia.com/wiki/Extra_Deck), and [Side Deck](https://yugipedia.com/wiki/Side_Deck) by selecting their respective tabs.

### Adding Cards

To add a card, select Add and fill in the ID(s) you wish to add to the deck.

![WolfX -> YDC Manager -> Add Cards](.RES/WolfX_YDCManager_AddCards.png)

### Removing Cards

Since we want to keep our deck as close to 40 so we can draw out best monsters, to remove cards highlight the ones you want, by either click and dragging, or holding shift/ctrl shortcuts

![WolfX -> YDC Manager -> Remove Cards](.RES/WolfX_YDCManager_RemoveCards.png)

## Saving Deck

When you are done, you can use "Save", this will write out a `YDC` file with your new cards, replace it in your extracted `!decks.zib` folder you loaded it from.*

You can then, again follow [Changing a Card's Art](Changing-A-Card's-Art#step-2-replace-the-card-art) for packing ZIB files. Then you can load up and view your master deck.

![YuGiOh -> YuGi has Pot of Greed](.RES/YuGiOh_YugiHasPoG.png)  
 
\* *You should back up extracted copies of assets to save the need to re-download them if you wish to try extensively mod the game.*