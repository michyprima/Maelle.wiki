A forwarder is an app on the Wii U menu that starts Maelle with a game.

1. Select the game in the file browser and press −.
2. Choose Create Forwarder.
3. Close Maelle. The game is on the Wii U menu.

DS games keep their own name and icon. GBA and Game Boy games get their file's name and Maelle's icon.

- **To remove one,** delete its file, which ends in ` - Maelle.wuhb`, from `sd:/wiiu/apps/`.
- **If the ROM or Maelle is moved or renamed,** the forwarder stops working. Delete it and make it again.

## Starting Maelle from another app

1. Call `RPXLoader_PrepareLaunchFromSD("wiiu/apps/maelle.wuhb")` from Aroma's `librpxloader`.
2. Call `Mocha_LaunchHomebrewWrapperEx()` from `libmocha`. Its `SYSStandardArgsIn` argument string is the app's path, a zero
   byte and the ROM's path, and the size is the length of it all. RetroArch's Wii U port uses the same format:

```
fs:/vol/external01/wiiu/apps/maelle.wuhb\0fs:/vol/external01/roms/game.nds
```
