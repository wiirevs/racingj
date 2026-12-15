# Racing Jam for Wii

Racing Jam (Konami, 1998, Arcade), ported to the Nintendo Wii by [WiiRevs](https://wiirevs.com).

This is a native port, not an emulator: the game's own program runs as native Wii code.

## Download

Get `racingj.zip` from [Releases](../../releases/latest).

## Bring your own ROMs

WiiRevs doesn't include or link to any game ROMs. You need the game's ROM files, as MAME's `racingj` set (9 files), dumped from a board you own. [ROMS.md](ROMS.md) lists them with their checksums.

## Install

1. You need a Wii with the [Homebrew Channel](https://wiibrew.org/wiki/Homebrew_Channel) and a FAT32 SD card. [Wii Hacks Guide](https://wii.hacks.guide) explains how.
2. Unzip `racingj.zip` to the root of the SD card. That gives you `apps/racingj/`, with the game's starting settings.
3. Copy your ROM files into `sd:/wiirevs/racingj/`.
4. Start Racing Jam from the Homebrew Channel.

No room on the card? The game's folder can go on a USB drive instead, as `usb1:/wiirevs/racingj/` (the app stays on the SD card). When both have it, the SD card's is used.

The game checks its files when it starts and lists any that are missing or wrong.

On a PAL Wii set to 50 Hz, the game asks at each launch whether to switch to 60 Hz, which is recommended because the game runs at 60. To stop the question, set the Wii to 60 Hz (EuRGB60) in its settings.

## Controls

Hold the Wii Remote sideways and tilt it to steer (or use the D-pad's up and down): 1 accelerates, 2 or B brakes, A is the handbrake, the D-pad's right and left shift up and down, and + or - starts (in a race, changes the view). A GameCube controller steers with the stick: R or A accelerates, L or B brakes, X is the handbrake, Y or the D-pad's up shifts up, Z or the D-pad's down shifts down, and Start starts. A Classic Controller steers with the stick (or the D-pad's left and right): R or A accelerates, L or B brakes, Y is the handbrake, X, ZR or the D-pad's up shifts up, ZL or the D-pad's down shifts down, and + or - starts. Only the controller you last used plays and rumbles. HOME (Z+Start on the GameCube controller) opens the menu: controls and buttons, rumble, picture and widescreen, sound, and the race settings.

## Don't redistribute or repackage

Only download WiiRevs releases from this repo's [Releases](../../releases/latest) page or via the [WiiRevs Pit Lane](https://github.com/wiirevs/pitlane) app. The files can't be redistributed or repackaged, so don't share copies, put them in other packs, collections or channel/forwarder injects, or modify the release. We can only help with official releases installed as described above, and a copy from elsewhere may be an old release whose bugs are fixed in the latest release.

## Feedback

Found a problem or have a question? Use [Issues](../../issues) or [Discussions](../../discussions).

## More

All the games: [wiirevs.com](https://wiirevs.com)

Racing Jam is a trademark of Konami. Nintendo and Wii are trademarks of Nintendo. WiiRevs isn't affiliated with or endorsed by either.
