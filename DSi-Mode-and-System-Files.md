Most DS and GBA games need none of these files. Maelle doesn't come with them, so dump them from your own consoles and put
them in `sd:/wiiu/apps/maelle/bios/`. Their paths can be changed in `maelle.ini`.

| Files | Needed for | Where they come from |
|---|---|---|
| `bios9.bin`, `bios7.bin`, `firmware.bin` | The DS menu, and Direct Boot off | An original DS or DS Lite, with [DSBF Dumper](https://archive.org/details/dsbf-dumper). DSi and 3DS firmware has no boot code |
| `bios9i.bin`, `bios7i.bin`, `firmwarei.bin`, `nand.bin` | DSi mode | A DSi |
| `gba_bios.bin` | Nothing, it's optional | Many consoles, with [this dumper](https://github.com/mgba-emu/bios-dump) |

## DSi mode

Settings > Emulation > DSi Mode runs DS games as on a DSi. It's slower, newer and less tested than DS mode, so leave it off
unless a game gains something from it. Games that only run on a DSi start in DSi mode whatever the setting.

The DSi menu and other DSi software save to `nand.bin`, so keep a copy of it.

The DS menu starts the same way with DSi Mode off. Changing its settings works until the system turns off: when you quit
Settings after a change, the DS shuts down, and Maelle goes back to the file browser. The changes aren't written to
`firmware.bin`, so they're gone the next time. Games get their language and nickname from Maelle's
[Game Language and Nickname settings](Settings) anyway.

The DSi menu starts from the file browser: with DSi Mode on, press − and choose Boot System Firmware.

The DSi menu can't start GBA and Game Boy games. With DSi Mode on and Direct Boot off, they go through the DS menu instead,
so they need the DS files in the first row of the table.

DSi Sound plays and records, AAC files included. DSi Camera takes and saves photos with the GamePad's camera.

## DSiWare

DSiWare `.nds` files start directly from the file browser. They need all the DSi files above.

They're installed on the NAND only in memory while they run, so `nand.bin` never gets them. A clean NAND dump is best, and it
needs enough free space for the title. Saves are kept like other games' saves, as `.pub`, `.prv` and `.bnr` files.

## SD card image

`sd:/wiiu/apps/maelle/sd.img` is the SD card that DSi software sees, for example to back up Flipnote Studio. DS homebrew
that uses an SD card through DLDI gets it too. It's an image of a whole FAT-formatted card, and Maelle doesn't make one. It's
written to, so keep a copy.
