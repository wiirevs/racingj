# ROMs for Racing Jam for Wii

You need these 9 files from MAME's `racingj` set (Racing Jam (GQ676UAC)), as listed by MAME 0.289. Copy the files themselves into `sd:/wiirevs/racingj/` (or `usb1:/wiirevs/racingj/`): unzip them first, because the game doesn't read zip files. Other files from the set can stay there; they're ignored.

WiiRevs doesn't include or link to any ROMs. The checksums are here so you can check the files you dumped from your own board.

| File | Size | CRC32 | SHA-1 |
|---|---|---|---|
| `676gnc01.27p` | 2 MB | `690346b5` | `157ab6788382ef4f5a8772f08819f54d0856fcc8` |
| `676a04.16t` | 2 MB | `d7808cb6` | `0668fae5bb94cc120fe196d4b18200f7b512317f` |
| `676a05.14t` | 2 MB | `fb4de1ad` | `f6aa4eb1b5d22901a2aaf899ed3237a9dfdc55b5` |
| `676a13.8x` | 4 MB | `29077763` | `ee087ca0d41966ca0fd10727055bb1dcd05a0873` |
| `676a14.16x` | 4 MB | `50a7e3c0` | `7468a66111a3ddf7c043cd400fa175cae5f65632` |
| `676gna08.7s` | 512 KB | `8973f6f2` | `f5648a7e0205f7e979ccacbb52936809ce14a184` |
| `676a09.16p` | 4 MB | `f85c8dc6` | `8b302c80be309b5cc68b75945fcd7b87a56a4c9b` |
| `676a10.14p` | 4 MB | `7b5b7828` | `aec224d62e4b1e8fdb929d7947ce70d84ba676cf` |
| `gq676ua_m48t58y.35d` | 8 KB | `cd182438` | `101a4c4b7a9b4a4bb79ec793275c90b050780f6c` |

## Notes

- It has to be the main `racingj` set (GQ676UAC). The other versions (`racingja`, `racingje`, `racingjj` and the rest) have different files and won't work.
- `gq676ua_m48t58y.35d` is the board's settings chip. The game keeps your settings and course records in `m48t58.nv` beside it.
