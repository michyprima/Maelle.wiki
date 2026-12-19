## File browser

Games are listed by their titles, with tags for things like publisher, region and size.

| Button | What it does |
|---|---|
| A | Open the folder or start the game |
| B | Go to the folder above, with the one you left selected |
| X | [Settings](Settings) |
| Y | Start in this folder from now on |
| − | [Launch options](#launch-options) |
| + | Exit Maelle |

The folder you're in shows at the top right. It's blue when it's the folder the browser starts in, and otherwise
shows Y Set Default next to it.

Menus also work by touch. Left and right move a page at a time, and lists wrap around from either end.

The first time the browser opens, the last game played is already selected if it's in that folder. The Select Last ROM
setting changes this.

### Launch options

Select a game in the file browser and press −. Boot System Firmware is also there on a folder, or in an empty one.

| Option | What it does |
|---|---|
| Run with Save Type... | Starts a `.nds` or `.gba` game with a [save type](Saves-and-Save-States#save-types) you choose |
| Boot System Firmware | Starts the DS menu, or the DSi menu with DSi Mode on. Needs [system files](DSi-Mode-and-System-Files) |
| Create Forwarder | Puts the game on the Wii U menu. See [Forwarders](Forwarders) |

## Pause menu

Press HOME in a game to open it. B goes back to the game, X opens the settings and + exits Maelle.

| Item | What it does |
|---|---|
| Resume | Goes back to the game |
| Restart | Starts the game again, after asking. Unsaved progress is lost |
| File Browser | Chooses another game. B from the top folder comes back |
| Quick Save, Quick Load | Saves or loads the game's quick state |
| Save States | Lists the game's other [save states](Saves-and-Save-States#save-states) |
| Cheats | Turns [cheats](Cheats) on and off, for DS games |

With the system firmware running and no game, Quick Save, Quick Load, Save States and Cheats aren't there.

In games, HOME belongs to Maelle. To reach the Wii U's HOME Menu, open the pause menu and press HOME again.

## GBA and Game Boy games

GBA games run without any system files. A GBA BIOS is optional.

Game Boy and Game Boy Color games run in GBA mode in [MiGoomba](https://github.com/michyprima/migoomba), which is built
in. Press L and R together in a game to open MiGoomba's own menu.

GBA cartridges with a clock, rumble, a solar sensor or [motion controls](Controls#motion-controls-in-gba-games) are
supported, and so are Game Boy games with rumble. They work with DSi Mode on too. The clock also works in Pokémon Ruby, Sapphire and Emerald hacks that add one, and for Goomba Color's MBC3
clocks.

### A GBA game in the DS's GBA slot

Some DS games read a GBA cartridge, as Pokémon Diamond and Pearl do. To use one:

1. Start one of the two games.
2. Open the pause menu, choose File Browser, and start the other one.
3. Answer Yes when asked to load the previous game alongside it.

This needs DSi Mode off, since a DSi has no GBA slot.
