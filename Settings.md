Press X in the file browser or the pause menu. L and R switch tabs, A changes a setting, and B saves and goes back.

## Settings for a single game

While a game is open, + switches between **All Games** and **This Game**. A setting changed under This Game applies only to
it, and gets a dot. Y goes back to the value for all games.

The Maelle tab, Nickname and DNS Server are always for all games.

These wait for the game to start again: DSi Mode, Direct Boot, JIT, Keep ROM in RAM, Game Language, Accessory, Wi-Fi and
Save Location.

## Emulation

| Setting | Default | What it does |
|---|---|---|
| Skip Frames | None | Doesn't draw some frames, to save time |
| JIT | On | Turns the game's code into native code. Much faster |
| Fast CPU Timing | On | Keeps the DS's two CPUs less tightly in step. Faster, slightly less accurate |
| DSi Mode | Off | Runs games as on a DSi, which is slower. See [DSi mode](DSi-Mode-and-System-Files) |
| Direct Boot | On | Starts games straight away. Off goes through the system menu, and needs [system files](DSi-Mode-and-System-Files) |
| FPS Limiter | On | Keeps games at their normal speed |
| Sync to Display | On | Runs one frame for each display refresh, for smoother motion |
| Keep ROM in RAM | On | **On** loads the whole game first. **Streaming** starts at once and loads it in the background. **Off** reads from the SD card, which can stutter. B cancels loading, and Restart reuses a ROM that's already in memory |
| ARM9 Speed | Auto | How fast the DS's main CPU is counted. Auto runs it at full speed only in the few games known to need that. **Full (Slower)** does it in every DS game, and is worth trying when one freezes. It applies as soon as the game resumes |

## Graphics

| Setting | Default | What it does |
|---|---|---|
| GPU 3D Renderer | On | Draws 3D with the Wii U's GPU instead of the CPU |
| Threaded 2D, Threaded 3D | On, 2 Threads | Spread drawing over more CPU cores. Only shown with GPU 3D Renderer off |
| Fast 2D Threads | On | Draws 2D a little behind the game. Faster, slightly less accurate |
| High-Resolution 3D | Off | Draws 3D at 2, 3 or 4 times the width and height. Higher is slower. It can be changed while a game runs |
| GPU 3D Anti-Aliasing | DS-Style | Smooths 3D edges, in games that ask for it: as the DS does, with multisampling, or not at all |
| Simulate Ghosting | Off | Blends each frame with the last one. See [Screens](Screens#screen-filter) |

## Screen

[Screens](Screens) explains these.

| Setting | Default |
|---|---|
| Screen Position | Center |
| Screen Rotation | None |
| Rotate On | Both |
| Rotate Camera | Off |
| Screen Arrangement | TV + GamePad (Horizontal) |
| Screen Sizing | Even |
| Screen Gap | None |
| Screen Filter | Sharp |
| Aspect Ratio | Default |
| Integer Scale | Off |
| GBA Crop | On |
| Screen Frame | Black |

## Console

| Setting | Default | What it does |
|---|---|---|
| Game Language | System Language | The language games see. The system's is the Wii U's, or English if the DS doesn't have it |
| Nickname | Mii Name | The name games see, up to 10 characters, typed with the system keyboard. Empty it to go back to the Mii's |
| Microphone | GamePad | Whether games hear the GamePad's microphone |
| Right Stick Pointer | Off | [Touches with the right stick](Controls#touch-without-the-gamepad) |
| Accessory | None | [What's in the GBA slot](Controls#gba-slot-accessories) |
| Sunlight | 5 | The light a solar sensor sees, from 0 to 10 |
| Wi-Fi | Off | [Online play](Online-Play) |
| DNS Server | 167.235.229.36 | Only shown with Wi-Fi on. Empty it to go back to the default |

## Controls

See [Controls](Controls#changing-buttons-and-hotkeys).

## Maelle

| Setting | Default | What it does |
|---|---|---|
| Menu Theme | Dark | Dark or light menus |
| Show FPS Counter | Off | Shows the speed, and how much of a streamed ROM is loaded |
| Select Last ROM | Only on First Start | When the file browser selects the last game played |
| Save Location | Next to ROM | [Where saves are kept](Saves-and-Save-States#save-location) |
| Sync Saves with DSi | | Opens the [sync screen](Syncing-Saves-with-a-DSi) |
| Manual | | Opens this manual |
| About Maelle | | Version, build date, the manual's wiki version and credits. Its Memory Use screen shows where Maelle's memory goes, and how big a ROM still fits |
