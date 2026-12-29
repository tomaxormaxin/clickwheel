# Clickwheel

A modern look for the iPod Classic, based on [Rockbox](https://www.rockbox.org).

![Clickwheel on the iPod Classic](pictures/overview.png)

**Test version.** It has been used on one iPod so far. Please back up your music and tell us what breaks.

## What it does

- Now Playing with the full cover, in the colours of the album
- Albums and artists with covers, and a letter wheel to jump through long lists
- Lyrics that follow the song, from `.lrc` files
- Favourites, ready-made mixes and "More like this"
- Up Next, and quick controls that open over the song
- White and black looks
- Reads the songs, names and covers that iTunes put on the iPod
- Shows whether a song is lossless or lossy

## Which iPods

iPod Classic, 6th and 7th generation (80, 120 and 160 GB). No other iPod works.

## Install

1. Get `Clickwheel-ipod6g.zip` from [Releases](../../releases).
2. Follow [INSTALL.md](INSTALL.md). You need Rockbox with its bootloader first.

## Lyrics

Put a file called `Artist - Title.lrc` in a folder called `Lyrics` on the iPod, or put a `.lrc` file with the song's file name next to the song.

## Reporting a problem

Open an issue on this page. Please include the version (Settings > This iPod), your iPod's size and whether its disk was replaced, what you did, what you saw, and a photo of the screen if you can.

## Building it yourself

The complete source code is `clickwheel-beta1-source.tar.xz` in [Releases](../../releases). See `clickwheel/BUILDING.md` in it.

## Licence

Clickwheel is a changed version of Rockbox 4.0. It is free software under the GNU General Public License, version 2 or later. The text is in [LICENSE](LICENSE). The complete source code comes with every download. There is no warranty.

The font is [Inter](https://github.com/rsms/inter), under the SIL Open Font License (`clickwheel/OFL.txt`).

Clickwheel isn't made, checked or supported by the Rockbox project or by Apple. iPod and iTunes are trademarks of Apple Inc.
