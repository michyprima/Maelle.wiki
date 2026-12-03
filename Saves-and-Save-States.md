## Saves

A game's own saves are written to a `.sav` file with the ROM's name, a few seconds after the game saves. Wait a moment
before switching the console off.

DSiWare uses `.pub`, `.prv` and `.bnr` files instead.

Games that save on the cartridge's ROM chip, such as WarioWare: D.I.Y. and Jam with the Band, are supported too.

### Save Location

Settings > Maelle > Save Location chooses between next to the ROM, which is the default, and
`sd:/wiiu/apps/maelle/saves/`.

Changing it **doesn't move** existing saves, and ones in the other place aren't loaded. Move the files yourself to keep your
progress. In the saves folder, ROMs with the same file name share a save.

### Save types

The save type is detected automatically. If a game can't save, select it in the file browser, press − and choose Run with
Save Type. The choice resizes the save file for good, so **back up the `.sav` file first**.

### Game Boy saves

Game Boy saves are in Goomba's packed format, so other emulators can't read them as they are. MiGoomba's
`tools/goombasave.py` converts them.

## Save states

A state keeps the exact moment you're at. **Don't rely on states alone:** saving and loading them can lose data, and a newer
Maelle may not load old ones. Save in the game too, and back up its `.sav` file.

- **Quick Save and Quick Load** keep one state for each game. From the pause menu they ask first. Their
  [hotkeys](Controls#changing-buttons-and-hotkeys) don't.
- **Save States** lists any number of others, newest first, with a picture of each.

| Button in the list | What it does |
|---|---|
| A | Load |
| + | Save a new state |
| Y | Overwrite the selected state |
| X | Delete the selected state |

A state saved in DS mode may not work properly in DSi mode, or the other way around. The list warns before loading one.

States are in `sd:/wiiu/apps/maelle/states/`: the quick one as `<ROM name>.noo`, and the others in a folder for each game.
