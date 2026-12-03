Maelle Sync is a DSi app that syncs DS game saves between a real DSi and Maelle over your home network, so you can carry on a
game on either one.

1. Put `maelle-sync.nds`, from the [releases](https://github.com/michyprima/Maelle/releases), on the DSi's SD card. Start it
   from [TWiLight Menu++](https://github.com/DS-Homebrew/TWiLightMenu) in DSi mode. It connects with the Wi-Fi settings saved
   in the DSi's System Settings, including WPA2 networks.
2. In Maelle, open Settings > Maelle > Sync Saves with DSi. Any open game is closed first, so save in it before.
3. The DSi finds Maelle by itself on the same network. If it doesn't, type the address shown on Maelle's screen. The DSi
   remembers it.
4. Check the list of games both sides have, and which way each save will go. Any of them can be changed. Then sync.

## Which way a save goes

- A save changed on only one side since the last sync goes to the other.
- If both changed, you choose.
- A blank save never replaces one with data.

A replaced save is kept as `.sav.bak`.

## What's synced

DS cartridge games are. DSiWare and GBA saves aren't yet. A game has to be on both sides, and is matched by its game code and
ROM header.

| Side | Where saves are |
|---|---|
| DSi | Where nds-bootstrap keeps them: a `saves` folder next to the ROM, or beside it |
| Maelle | Wherever [Save Location](Saves-and-Save-States#save-location) says |
