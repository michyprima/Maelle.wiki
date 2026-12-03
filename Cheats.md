Cheats work in DS games, with Action Replay codes. GBA and Game Boy cheats aren't supported.

**Back up the `.sav` file first.** Cheats can crash a game or damage its save. Some codes also change the game until it's
restarted, even once they're off.

## From a database

1. Put a cheat database named `usrcheat.dat` in `sd:/wiiu/apps/maelle/cheats/`. Maelle doesn't come with one. The best known
   is [DeadSkullzJr's NDS(i) Cheat Database](https://gbatemp.net/threads/deadskullzjrs-nds-i-cheat-databases.488711/).
2. Open the pause menu and choose Cheats.
3. Choose the cheats to add. A cheat is turned on as it's added. If the game already has some, press + to add more.

If the database only has another version of the game, Maelle warns you, since the cheats may not work.

| Button in the Cheats list | What it does |
|---|---|
| A | Turn on or off |
| + | Add from the database |
| Y | Show the whole name and notes |
| X | Delete |

In some categories only one cheat can be on, so turning one on turns the others off.

## By hand

Each game's cheats are in `sd:/wiiu/apps/maelle/cheats/`, in a `.cht` file with the ROM's name. Leave an empty line between
cheats:

```
[Infinite health]+
# Lines like this one are notes
02000000 0000270F

[Max money]-
12001234 0000FFFF
```

`+` is on and `-` is off. These codes are only examples.
