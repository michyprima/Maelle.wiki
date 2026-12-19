Everything Maelle adds to or changes in [NooDS](https://github.com/Hydr8gon/NooDS), the emulator it's a fork of.

> [!NOTE]
> This list covers the latest development version of Maelle. Some of it may not be in the latest release yet.

## Speed
- JIT for both the ARM9 and ARM7, generating native PowerPC code, in DS and DSi mode
- GPU 3D renderer that draws with the Wii U's GPU instead of the CPU
- The emulator gets its own CPU core, with each 2D engine and 3D geometry on separate threads
- Fast CPU Timing and Fast 2D Threads options, on by default, which trade a little accuracy for speed
- Sync to Display, which runs one emulated frame per display refresh for smoother motion
- Smoother audio while games load, with smaller output buffers
- Faster memory access, 2D drawing, display capture, audio mixing, geometry processing and VRAM switching
- Screen scaling and ghosting done on the GPU
- Controller input is read just before each frame, so games see a press up to a frame sooner
- Games that keep changing 3D textures no longer slow down

## GPU 3D renderer features
- High-resolution 3D at 2, 3 or 4 times the DS's size, also in games that show 3D on both screens
- DS-style anti-aliasing, with an optional multisampling mode
- Edge marking, fog, shadows, toon and highlight shading, and wireframe

## DSi
- The DSi menu starts, and launches DS cartridges and DSi titles
- DSiWare `.nds` files boot directly, including ones with a `banner.sav` like Brain Age Express
- DSi-only titles start in DSi mode, whatever the settings
- DSP, with Nintendo's sound programs reimplemented in C++ after melonDS (and Teakra for any others), so DSi Sound
  plays and records, AAC files included
- SD card from an `sd.img` image, over 2 GB too, written back without freezing, so Flipnote Studio can back up to it
- NDMA and the main memory display FIFO behave as they do on a real DSi, checked with test ROMs run on one
- DSi software goes back to the DSi menu the way a real DSi does
- The ARM9 switches between 67 and 133 MHz when DSi software asks
- The DSi's volume level is applied to the sound

## Accuracy
- GBA slot accessories: Rumble Pak, Memory Expansion Pak, Guitar Grip, Easy Piano, paddle and solar sensor, with a
  Sunlight setting and hotkeys
- NAND saves for cartridges that keep them on the ROM chip, such as WarioWare: D.I.Y. and Jam with the Band
- The RTC's remaining registers, its interrupts and day of the week, and the keypad interrupt (KEYCNT)
- 3D far-plane clipping, single-dot polygon hiding, and polygon and vertex RAM overflow flags
- CPU timing like a real DS or DSi: the ARM9's code cache, and the ARM7 at full speed outside main RAM (Tokyo Beat
  Down's cutscenes, Fossil Fighters Champions)
- CPU instructions that behave as on a real DS, checked with test ROMs: STM, STRD, LDM^, MSR, LDRT/STRT, MRC and
  early-finishing multiplies
- Save chips: status register, write enable and protection, FLASH erase commands, blank chips reading 0xFF, better
  EEPROM 0.5KB detection, and FLASH saves that grow when a game writes past the end
- Translucent polygons sorted like the DS's (Pokémon Black 2's street lamps)
- The 3D layer scrolls with BG0HOFS (Mario Kart DS's character select)
- The display swap applies to each line (Phantom Hourglass's map)
- Running timers read like the hardware's (Phantom Hourglass's dungeon echo)
- Clipped polygons and shading between vertices as a DSi draws them, checked with a test ROM, and depth worked out
  like melonDS's
- ARM9 Speed setting, to count the ARM9 at full speed in every DS game. Games known to need it get it by themselves
- DLDI patched only in homebrew, as melonDS does (Final Fantasy Crystal Chronicles: Ring of Fates' main menu)
- The power management chip, so the DS menu can turn the system off after its settings change, going back to the file
  browser

## Game Boy and GBA
- Game Boy and Game Boy Color games run in GBA mode through MiGoomba, built into the app, with battery saves
- GBA cartridge clock, also for Pokémon Ruby, Sapphire and Emerald hacks that add one and for Goomba Color's MBC3 clocks
- Rumble in GBA and Game Boy carts that have it, and GBA solar sensor carts, also with the DSi setting on
- Motion controls with the GamePad, for GBA carts with a gyro or tilt sensor (WarioWare: Twisted!, Yoshi Topsy-Turvy)
- GBA memory wait states and DMA timing, which weren't counted before
- Every GBA BIOS function works without a BIOS file, with close to the real one's timing
- The GBA's noise channel at the right pitch, and sounds that stop when they should
- The GBA's serial port, with nothing plugged in

## ROM loading
- "Keep ROM in RAM" can load the whole ROM first, with progress and cancel, or stream it in the background
- Loading a whole ROM is over twice as fast (a 256 MB ROM went from 28 to 13 seconds)
- Restarting reuses the ROM already in memory, so there's no second load
- Reads from the SD card are cached for ROMs that aren't kept in RAM
- A message when a ROM can't be kept in RAM and is read from the SD card instead

## Wii U support
- TV + GamePad screen arrangements, with the top screen on the TV and the bottom one on the GamePad
- The GamePad can be turned on and off during a game
- Pro Controller and Classic Controller support
- A 640x480 layout for TVs set to 4:3 in the Wii U's settings
- HOME menu support; in a game, HOME opens the pause menu, and holding it closes or opens the DS's lid, with sleep mode
- GamePad microphone input in DS and DSi mode, at the gain DSi software sets, with a Blow into Mic hotkey for games
  that check for blowing
- GamePad camera as the DSi's cameras, so DSi Camera can take and save photos
- Headphones plugged into the GamePad are seen by DSi titles
- Right stick pointer for the touch screen, with a rebindable touch hotkey
- Game Language setting, which defaults to the Wii U's system language; directly booted DSi titles also get the
  console region from their game code, so X-Scape starts in English
- Nickname setting, which defaults to the Wii U user's Mii name and is typed with the system keyboard

## Wi-Fi
- Online play in DS and DSi mode through the Wii U's internet connection, with an emulated access point
- Nintendo WFC games connect to replacement services such as Wiimmfi, through an editable DNS Server setting

## Saves, states and cheats
- Save Location setting, to keep saves next to the ROMs or in one folder, DSiWare's included
- Any number of save states for each game, listed newest first with a picture, besides Quick Save and Quick Load,
  which keep a single one, with optional hotkeys
- Cheats screen in the pause menu for DS games, to turn Action Replay codes on and off while playing and add them from a
  `usrcheat.dat` database
- Save sync with a real DSi over the home network, through the Maelle Sync app for the DSi (see [Syncing saves with a DSi](Syncing-Saves-with-a-DSi))

## Interface
- Settings split into tabs switched with L and R, settings for a single game with a dot on the ones it changes, and a
  list of choices when tapping a setting with more than two values
- L and R are the DS's L and R, and ZL and ZR are free for hotkeys; a hotkey can also take a combo of two buttons, set by
  pressing both together when remapping it
- File browser: games shown by their titles and icons, with tags for publisher, region, DSi, revision, game code and
  size; the current folder shows at the top, where Y makes it the default, and the last ROM played is already selected
  (can be turned off)
- Launch options (−) in the file browser: run a ROM with a chosen save type, boot the DS or DSi menu without a
  cartridge, or create a forwarder, which starts the game from the Wii U menu with its own icon (see [Forwarders](Forwarders))
- Menus page with left and right, and wrap around from either end
- Menu text in the Wii U's system font
- Pause menu rearranged, and Restart asks for confirmation
- Sharp screen filter, the new default, and an LCD Grid filter
- Lean Top and Lean Bottom screen sizing, with the smaller screen 3/4 the size of the larger one
- Rotate Clockwise and Rotate Counter-Clockwise hotkeys, to turn the screens while playing
- Rotate On setting, to turn the screens on both displays, only the TV or only the GamePad
- Rotate Camera setting, which turns DSi camera pictures with the screens
- Splash screen on the TV and GamePad while Maelle loads
- Optional Screen Frame setting: the space around the screens looks like a DSi, in any of its eight colours, with
  working lights: wireless for Wi-Fi, and charge and power for the GamePad's battery
- Version shown in the menus, and an About screen with the build date and a Memory Use screen
- This manual built in, under Settings > Maelle > Manual
- A new icon

## Fixes
- 3D alpha test and rear-plane bitmaps, which weren't emulated before, in both 3D renderers
- Fixed rare freezes and GPU hangs, including freezes after loading a state and a stall caused by Aroma's file
  redirection
- Bitmap mode homebrew no longer shows a single stretched pixel
- A stale object window on the first frame after the display turns back on

## Fixes for specific games
- Mario Kart DS: kart shadows, name tags over the sky, Rainbow Road, Waluigi Pinball tunnel sounds
- Phantom Hourglass: streamed music clicks
- Phantom Hourglass and Spirit Tracks: invisible Force Gems with the GPU renderer
- Bowser's Inside Story: black lines, top screen glitches, and in Giant Battles the grey sky, slow motion, the fire
  breath not charging from the blow hotkey, black screens with Skip Frames, and touches in states from other systems
- Dementium II: save that couldn't be accessed on the next boot
- Plants vs. Zombies: missing 3D menu text
- Metal Slug 7: slow motion and 1-2 fps stutters
- Hero of Sparta: slow motion in the minotaur fight
- Castlevania: Dawn of Sorrow: touch in DSi mode
- Korg DS-10+: touch. KORG M01: blinking sprites
- Portrait of Ruin: box around the Invisible Man with the GPU renderer
- Games that read the SDK's V-blank count no longer skip frames with Fast CPU Timing

## For developers
- Debug build variants for profiling, frame timing and diagnosing freezes (`build-wiiu-debug.sh`)
- Hang reports written to `hang.txt`
- Test ROMs that save how a real DS or DSi behaves, and a Mac harness that runs the core and the JIT's code headless
  (`tests/`)
- Automatic GitHub releases from version tags, and a preview pre-release of every master build
