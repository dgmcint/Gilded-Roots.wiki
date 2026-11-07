# Troubleshooting

## Opening the program
**Windows says "Windows protected your PC".**
Click **More info**, then **Run anyway**. This appears because the installer isn't signed.

**macOS says it can't check the developer.**
Click **Done**, then open **System Settings › Privacy & Security**, scroll down and click **Open Anyway** next to Gilded Roots. See [[Installing]].

**On a Mac, the portable version says it's running from a hidden temporary folder.**
macOS does this to downloaded apps that aren't signed by Apple, and it stops the portable version finding its FamilyTreeData folder. Run this once in Terminal, dragging the app onto the window to fill in its location:
```
xattr -dr com.apple.quarantine "/path/to/Gilded Roots.app"
```
**Help › About** shows the exact command for your copy.

## Keys
**F1 and the other F keys don't work on my Mac.**
On a Mac the top-row keys control brightness and volume. Hold **fn** to use them as F keys, or use **Cmd+?** for help and **Ctrl+Cmd+F** for full screen.

## Importing
**Some things didn't come across.**
Read the **Import report**: it lists anything that couldn't be carried over. From a .paf file, christenings, burials, ordinances, notes, sources and photos need the GEDCOM route: see [[Moving from PAF]].

**My Ancestry or MyHeritage photos aren't in the media folder.**
Those sites put links to their photos in the GEDCOM file, not the pictures themselves. Gilded Roots keeps the links with an **Open online** button. Download the pictures you want to keep and add them in Gilded Roots.

**Photos from another program didn't come across.**
Keep the program's photo folder next to the .ged file when you import, so Gilded Roots can find and copy them.

## Your data
**I changed something by mistake.**
Press **Ctrl+Z** (Cmd+Z on a Mac), or open **Tools › History of changes** (**F12**) and click the line before the mistake. Nothing is lost: undone steps can be redone.

**I need yesterday's version of someone.**
**Tools › Saved versions** keeps a copy for each of the last 14 days you used the program. Pick a day and bring back one person, or the whole tree. See [[Backups and your data]].

**It warns me that my data folder is in iCloud, OneDrive or Dropbox.**
Live syncing can clash with saving. Move the folder somewhere that isn't synced with **Tools › Move my data folder**, and use **Backup settings** to keep a second copy on a USB stick or external drive instead.

## Still stuck?
Ask on the **[Issues page](https://github.com/dgmcint/Gilded-Roots/issues)**. Include your computer and the version from **Help › About**, and a screenshot if you can. Please don't attach your real tree.
