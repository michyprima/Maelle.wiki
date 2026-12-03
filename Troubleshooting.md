Maelle is beta software. Most games run well, but some may hang, crash or misbehave.

## A game hangs, crashes or looks wrong

Change one setting at a time, in this order, and restart the game after each:

1. JIT off
2. Fast CPU Timing off
3. Sync to Display off
4. GPU 3D Renderer off

Change them under [This Game](Settings#settings-for-a-single-game), so other games stay fast. If the game runs in DSi mode,
also try it with DSi Mode off.

## Other problems

| Problem | What to try |
|---|---|
| The game is slow | Check that JIT, Fast CPU Timing, GPU 3D Renderer and Fast 2D Threads are on, and that DSi Mode and High-Resolution 3D are off |
| The game stutters as it loads things | Set Keep ROM in RAM to On |
| "There isn't a free block of memory big enough" | Restart Maelle, then load the game first |
| The game doesn't save | Try another [save type](Saves-and-Save-States#save-types), with the save backed up |
| Progress is gone | Check [Save Location](Saves-and-Save-States#save-location), and that the save still has the ROM's name |
| A flickering character or shadow | Turn on Simulate Ghosting |
| Error loading BIOS, firmware or NAND | Check the [system files](DSi-Mode-and-System-Files), or turn DSi Mode off and Direct Boot on |
| A cheat broke the game | Turn it off and restart the game, since some stay in effect until then |
| A forwarder stopped working | [Make it again](Forwarders), if the ROM or Maelle was moved or renamed |
| HOME doesn't open the Wii U's HOME Menu | In a game it opens the pause menu. Press it again there |

## What isn't supported

- Local wireless: multiplayer between consoles and Download Play
- Infrared, including the Pokéwalker
- GBA and Game Boy cheats

## Reporting a bug

Open an [issue](https://github.com/michyprima/Maelle/issues) with:

- the game's name, and the ROM's hash (SHA-1 or MD5)
- Maelle's version, from Settings > Maelle > About Maelle
- which settings you tried
