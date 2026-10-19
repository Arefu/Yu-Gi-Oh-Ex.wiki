> **There's an easier way now!** WolfX can change a card's art straight from the [Card Manager's Art tab](WolfX-‐-Card-Manager#art), no extracting or repacking needed. This page is kept for the old workflow.

Now that you’ve extracted the game files, let’s walk through changing card artwork.

This covers the **PC version (Steam)** only — it's not tested, but it *should work for dumped Switch files* if you know where to look. This guide assumes you’re using the **WolfX** tool. If you haven't already, get the latest [Release](https://github.com/Arefu/Yu-Gi-Oh-Ex/releases), be sure to run from the **Release** folder! 

---

You’ll Need

- **WolfX**
- An image editing program (e.g., Photoshop, GIMP, Paint.NET)

The technical specification of the images are *recommended\** to be;
* 304 Pixels High
* 304 Pixels Wide
* 24 Bit Depth  
* Encoded as a JPG

There is no transparency, so ensure your card has an appropriate background, it will be filled with white by default.

\**Though the game does not seem to care if the images are smaller or larger, or even PNG, it is recommended to keep within what the game expects to avoid any issues that may come up from their use.*

---

## Step 1: Locate the Card Art

Once you’ve [extracted the game](Packing-and-Extracting-The-Game#step-2-extracting-the-game), you will now need to extract the card illustration ZIB. Depending on if you wish to change a censored art or not is which one you will open.  
`2020.full.illust_j.jpg.zib` is the original artwork for cards.  
`2020.full.illust_a.jpg.zib` contains cards that have censored art.

You do this within WolfX's Archive Manager Tab. You can optionally Show Pictures, although Helpful, keep in mind that the game expects them to be named for their Konami ID. 

*Showing pictures likely will slow the program down*
![WolfX -> Archive Manager -> Open](.RES/WolfX_ArchiveManager_OpenArchive.png)


Once you have an Archive opened, click `Extract Content`, you will notice a folder called the name of the archive you just extracted prefixed with a `!`. E.G. `!busts.zib`. 

*You are also able to extract Busts, Decks and Packs in this same way, and modify them using their respective editors*

## Step 2: Replace The Card Art

Once you've extracted the ZIB, you can open up the extracted folder and find the Konami ID of the card that you wish to replace, you can use `Card Manager` for this, if you're unsure, or if you use [Yugipedia](https://yugipedia.com/), you see it at the bottom of any Card. 

![YugiPedi Konami ID](.RES/YuGiPedia_CardID.png)

For example, I am replacing Pot of Greed, I have made my sample image adhere to the specifications above using [Gimp](http://gimp.org/), and named it `4844.jpg` ([4844](https://yugipedia.com/wiki/4844)).

![Pog Of Greed](.RES/PogOfGreed.png)

When you've changed the Art of the Card(s) you wish to modify, you can then Pack them back into a ZIB preparation for the game to load them. You do this by selecting `Pack Content`.  
*You can always pack an archive without loading one.*

![WolfX -> Archive Manager -> Pack](.RES/WolfX_ArchiveManager_PackContent.png)

Navigate to your previously extracted ZIB, and select "Select Folder", let it repack, then copy the newly created archive back into `YGO_2020`, from the Extracted Game's files, then [Pack the Game](Packing-and-Extracting-The-Game#step-2-packing-the-game), and try out seeing your new card.

![YuGiOh Card Preview](.RES/YuGiOh_PogOfGreed_Preview.png)