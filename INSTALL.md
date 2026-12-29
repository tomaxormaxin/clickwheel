# Installing Clickwheel

**This is a test version.** Back up your music first. You install it at your own risk.

## Will it work on my iPod?

Only on the **iPod Classic (6th and 7th generation)**: 80, 120 and 160 GB. These have a metal front and "Classic" in the menu under Settings > About.

It does **not** work on the iPod Video (5th generation), Nano, Mini, Touch or any other iPod. Don't copy it onto one of those.

The iPod must be formatted for Windows (FAT32). If yours was set up on a Mac, Rockbox can't use it until you restore it on a Windows PC, which erases it.

## 1. Install Rockbox

Skip this if your iPod already starts Rockbox.

1. Get Rockbox Utility from [rockbox.org](https://www.rockbox.org/download/).
2. Follow its steps for the iPod Classic, **including the bootloader**.
3. Restart the iPod and check that Rockbox starts.

Clickwheel replaces Rockbox's files, not its bootloader. Without the bootloader, the iPod keeps starting Apple's software.

## 2. Put Clickwheel on the iPod

1. Connect the iPod to your computer. It shows up as a disk.
2. Show hidden files. On a Mac, press **Cmd + Shift + .** in Finder. On Windows, open File Explorer and choose **View > Show > Hidden items**.
3. Rename the folder `.rockbox` on the iPod to `.rockbox-old`. This is your way back, so don't delete it.
4. Unzip `Clickwheel-ipod6g.zip`. Copy the `.rockbox` folder inside it to the top level of the iPod, next to `iPod_Control`.
5. Eject the iPod and unplug it.
6. Hold **Menu and the centre button** for about 8 seconds until it restarts.

On a Mac, some unzip programs hide the `.rockbox` folder. If the folder looks empty, press **Cmd + Shift + .** again.

## 3. The first start

Open **Music**. Clickwheel then looks through your songs, which can take several minutes with a big library. Covers appear bit by bit after that. Leave the iPod on a wall charger for a while to speed this up.

Songs that iTunes, Finder or Apple Music put on the iPod work, and so do songs you copy into your own folders. After copying songs yourself, choose Settings > Library > Update. Songs with copy protection don't play.

## Going back

1. Connect the iPod and show hidden files.
2. Delete `.rockbox`, then rename `.rockbox-old` to `.rockbox`.
3. Eject and restart.

Your music isn't touched by either step.

## Updating

Copy the `.rockbox` folder from the new zip over the old one, and choose **Merge** (Mac) or **Replace** (Windows). On a Mac, "Replace" deletes your settings, favourites and play counts, so don't use it there.

Don't use Rockbox Utility to update afterwards, because it puts normal Rockbox back.

## If something goes wrong

- **The screen stays black or frozen:** hold Menu and the centre button for about 8 seconds.
- **It starts Apple's software:** the Rockbox bootloader is missing. Do step 1 again.
- **It still looks like normal Rockbox:** `.rockbox` was copied to the wrong place, or it's inside another folder.
- **It looks plain or broken:** old settings are still there. Make sure you renamed the old `.rockbox` folder and didn't merge into it.
- **Songs are missing:** choose Settings > Library > Update.
- **Nothing helps:** go back as described above, and report what you saw.
