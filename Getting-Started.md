## Install

1. Download `maelle.wuhb` from the [releases](https://github.com/michyprima/Maelle/releases).
2. Put it in `sd:/wiiu/apps/` on the Wii U's SD card. The Wii U needs [Aroma](https://aroma.foryour.cafe) to run it.
3. Put your games anywhere on the SD card. A folder such as `sd:/roms/` keeps them easy to find.
4. Start Maelle from the Wii U menu, and choose a game.

Most DS and GBA games need no setup or system files. DSi games do: see
[DSi mode and system files](DSi-Mode-and-System-Files).

## Games it opens

| File | System |
|---|---|
| `.nds` | DS, DSi and DSiWare |
| `.gba` | Game Boy Advance |
| `.gb`, `.gbc` | Game Boy and Game Boy Color |

Zipped games aren't listed, so extract them first. `.nds` and `.gba` have to be in lowercase.

## Where files are kept

Maelle makes its folder, `sd:/wiiu/apps/maelle/`, the first time it starts.

| Path | What it is |
|---|---|
| `maelle.ini` | Settings |
| `configs/` | Settings for single games |
| `bios/` | [System files](DSi-Mode-and-System-Files) |
| `states/` | [Save states](Saves-and-Save-States#save-states) |
| `saves/` | Saves, if Save Location is set to Saves Folder. They're next to the ROMs otherwise |
| `cheats/` | [Cheats](Cheats), and the cheat database |
| `sd.img` | The emulated [SD card](DSi-Mode-and-System-Files#sd-card-image), if you make one |

## Coming from NooDS U

Maelle used to be called NooDS U. If `sd:/wiiu/apps/noodsu/` is there, the first start moves it to
`sd:/wiiu/apps/maelle/` with everything in it. `noodsu.wuhb` can then be deleted.
