# Games that depend on hardware details

Retail games that break, sometimes in subtle ways, when one specific hardware detail is off. These make good test
cases for emulators. Details of each behavior are on the [DS](DS-Hardware), [DSi](DSi-Hardware) and
[CPU](ARM-CPUs-on-the-DS-and-DSi) pages.

## Timing races between the CPUs

| Game | What goes wrong | What it depends on |
|---|---|---|
| Tokyo Beat Down | Cutscene backgrounds flash black now and then | The ARM9's code cache cost, in DS mode ([`fa8b161`](https://github.com/michyprima/Maelle/commit/fa8b161)) |
| KORG M01 | Song screen's step numbers, cursor and LOOP light blink every other frame | ITCM code at full speed ([`9faa6d2`](https://github.com/michyprima/Maelle/commit/9faa6d2)) |
| DSi Sound | White screen at startup | ARM9 code cache cost and ARM7 at full speed outside main RAM ([`b063825`](https://github.com/michyprima/Maelle/commit/b063825)) |
| Flipnote Studio | White screen when exiting | ARM7 BIOS at full speed ([`4dabf21`](https://github.com/michyprima/Maelle/commit/4dabf21)) |
| Fossil Fighters Champions | Freezes on its microphone screens (Options, fossil cleaning) in DS mode | ARM7 WRAM code at full speed ([`88ae7d5`](https://github.com/michyprima/Maelle/commit/88ae7d5)) |
| Phantom Hourglass | Skips about 15% of its updates on Mercay Island | The ARM7's V-blank handler running before the ARM9 reads its count ([`5cb5182`](https://github.com/michyprima/Maelle/commit/5cb5182)) |
| Phantom Hourglass | Clicks in streamed music | The ARM9 refilling the stream in step with the ARM7's IPC FIFO interrupts ([`c92463a`](https://github.com/michyprima/Maelle/commit/c92463a)) |
| Phantom Hourglass | Dungeon echo turns into a loud buzz | Timer counter just before an overflow ([`c99c9fc`](https://github.com/michyprima/Maelle/commit/c99c9fc)), and captured sound made on time ([`5f90345`](https://github.com/michyprima/Maelle/commit/5f90345)) |
| Spirit Tracks | Title shows 40 frames late | Geometry commands starting as soon as they're complete ([`3700ca5`](https://github.com/michyprima/Maelle/commit/3700ca5)) |

**Tokyo Beat Down** draws each 30 fps 3D frame in two halves: the backdrop, then the rest with `SWAP_BUFFERS` (from
0x02070A80). Code at 0x02036950 switches halves only when the SDK's V-blank count at 0x027FFC3C, modulo 12, has changed.
The ARM7 bumps that count in its V-blank IRQ (0x037FB768). When the ARM7's Timer 1 alarm IRQ runs over V-blank (about
3,000 cycles), the bump comes late. An ARM9 that fetches code for free reads the count about 1,580 cycles after V-blank,
sees the old value, skips the backdrop and swaps a frame early. With the code cache cost, that path takes about 6,500
cycles and the race goes away. A real DSi showed no flashing.

**Fossil Fighters Champions** runs two periodic ARM7 alarms 74 timer ticks apart on those screens. At half speed the
SDK's alarm handler takes about 4,200 cycles instead of 2,100, so the second alarm is already due when the first one's
done. The SDK then sets Timer 1 to overflow every 64 cycles, while each nested interrupt takes about 218. The ARM7 never
gets out of its interrupts, and the ARM9 waits forever for the sound thread.

**KORG M01** hides all of OAM and then refills it every frame. Its synth thread runs from ITCM and preempts the refill.
If ITCM code is counted at half speed, as the rest of the ARM9 is in an emulator that doesn't charge load waits, the
refill doesn't finish before the bottom screen's first line is drawn.

## Waiting on hardware state

| Game | What goes wrong | What it depends on |
|---|---|---|
| Dragon Ball Kai Ultimate Butouden, Dragon Ball Origins 2 | Bands at the top of both screens | GXSTAT bit 27 busy until the swap ([`8b7f79d`](https://github.com/michyprima/Maelle/commit/8b7f79d)) |
| Mario Kart DS | Freezes at its first 3D screen, polling 0x02173208 | GXFIFO IRQ as a level ([`adc8678`](https://github.com/michyprima/Maelle/commit/adc8678)) |
| Dragon Ball Origins 2 | Title screen reads GXSTAT about 40,000 times a frame | Not a bug, but a cost: an emulator that reads I/O slowly loses frames here ([`0b4d2e7`](https://github.com/michyprima/Maelle/commit/0b4d2e7)) |

For split-screen and flicker bugs like the Dragon Ball ones, it helps to log display register writes with VCOUNT. Buffer
swaps should land at line 192. Then look at what the game polls just before. Our first guess, ARM9 speed, was wrong:
it was a wait that ended too early.

## 3D

| Game | What goes wrong | What it depends on |
|---|---|---|
| Plants vs. Zombies | Tombstone text, "Tap here to change save block" and "Achievements" missing | `CLEAR_DEPTH` starting at 0x7FFF ([`882a49e`](https://github.com/michyprima/Maelle/commit/882a49e)) |
| Mario Kart DS, Rainbow Road | Road disappears into the fog | Translucent polygons that write depth set the fog depth ([`c06853e`](https://github.com/michyprima/Maelle/commit/c06853e)) |
| Mario Kart DS | Name tags fogged over the sky | Fog flag ANDed for translucent pixels ([`5889e00`](https://github.com/michyprima/Maelle/commit/5889e00)) |
| Mario Kart DS | Darker rectangle inside kart shadows | Each shadow pixel drawn once per ID ([`d60e811`](https://github.com/michyprima/Maelle/commit/d60e811)) |
| Phantom Hourglass | Link's shadow cut and blinking | Equal depth test margin ([`a4ed320`](https://github.com/michyprima/Maelle/commit/a4ed320)) |
| Portrait of Ruin | Box around the Invisible Man | Both ends of the equal depth test's margin ([`2671588`](https://github.com/michyprima/Maelle/commit/2671588)) |
| Phantom Hourglass | Force Gems invisible | Translucent texels on toon polygons ([`9af5e8e`](https://github.com/michyprima/Maelle/commit/9af5e8e)) |
| Spirit Tracks, first tunnel | Headlight glow and wheel sparkles incomplete | The same ([`9af5e8e`](https://github.com/michyprima/Maelle/commit/9af5e8e)) |
| Pokémon Black 2 | Street lamps flicker dark while talking | Polygon Y-sorting ([`cd102a7`](https://github.com/michyprima/Maelle/commit/cd102a7)) |
| Mario Kart DS, character select | Kart too far left, and vanishes instead of sliding away | BG0HOFS scrolling the 3D layer ([`2767984`](https://github.com/michyprima/Maelle/commit/2767984)) |
| Bowser's Inside Story | Black lines, black boxes on the map, missing file screen graphics | Texture remaps during and right after the visible lines ([`4ec58c0`](https://github.com/michyprima/Maelle/commit/4ec58c0), [`5a70104`](https://github.com/michyprima/Maelle/commit/5a70104), [`616bbcb`](https://github.com/michyprima/Maelle/commit/616bbcb)) |
| Phantom Hourglass, boat intro | Water blinks on a TV | Real: captured frames are one 6-bit step darker than live 3D |
| Spirit Tracks, first tunnel | Line along the ground | Real, but dim: the T-junction slit with anti-aliasing ([`7fbda5b`](https://github.com/michyprima/Maelle/commit/7fbda5b)) |
| Pokémon Pearl | Dotted stripes on the ground | Edge pixels drawn fully with AA or edge marking on ([`cba0f94`](https://github.com/michyprima/Maelle/commit/cba0f94)) |
| Pokémon Black 2, intro | Black slits in Professor Juniper's coat | Whole-pixel span ends ([`eeb7a93`](https://github.com/michyprima/Maelle/commit/eeb7a93)) |
| Bowser's Inside Story, before a Giant Battle | Grey sky, grey ring around the lens flare | Translucent pixels over clear pixels with alpha 0 not blended ([`932c7a7`](https://github.com/michyprima/Maelle/commit/932c7a7)) |
| Ultimate Mortal Kombat, at high res | Lines in fight backgrounds | Native pixel-corner sampling against texture atlases ([`a480645`](https://github.com/michyprima/Maelle/commit/a480645)) |

Some games also have patterns that are hard on an emulator's texture cache:

- **Castlevania: Dawn of Sorrow's forest** maps texture palette bank G to LCDC and back every V-blank (VRAMCNT_G 83 -> 80
  -> 83, lines 192-198), and really changes palettes at 0x2000, 0x2020, 0x2040 and 0x2240 each time.
- **Ultimate Mortal Kombat's character select** swaps banks A and B every frame. Its grid is 60 quads from one
  512x512 8-bit texture with about 25 palettes, whose texels never change.
- **Order of Ecclesia** re-maps about 20 textures a frame.
- **Mario Kart DS** changes texture mappings in only 12 of 3,000 race frames.

## Saves and cartridges

| Game | What goes wrong | What it depends on |
|---|---|---|
| Spirit Tracks | "Could not be written" error | 1 MB FLASH, marker at 0xF4E00 ([`93cf79a`](https://github.com/michyprima/Maelle/commit/93cf79a)) |
| The Simpsons Game | Can't access its save | EEPROM 0.5 KB detected from a 1-byte-address read ([`e784480`](https://github.com/michyprima/Maelle/commit/e784480)) |
| WarioWare: D.I.Y., Jam with the Band | No saves | NAND saves on the ROM chip ([`73ce9c1`](https://github.com/michyprima/Maelle/commit/73ce9c1)) |
| Daigassou! Band-Brothers DX | Save error | FLASH erase and page program ([`a18fcd7`](https://github.com/michyprima/Maelle/commit/a18fcd7)) |
| X-Scape (USA, DSiWare) | Starts in Japanese | Console region at 0x2FFFD70 ([`873946b`](https://github.com/michyprima/Maelle/commit/873946b)) |
| Brain Age Express: Sudoku (DSiWare) | "Download failed" | Boot indicator 3 and `banner.sav` on the NAND ([`8d7c4d6`](https://github.com/michyprima/Maelle/commit/8d7c4d6)) |
| Dementium II | "The save data could not be accessed" on the second boot | Leaving SPI mode in AUXSPICNT ends a command, and unknown EEPROM commands read 0xFF ([`b7ff43d`](https://github.com/michyprima/Maelle/commit/b7ff43d)) |
| Pokémon Black, Black 2 | Not shown in the DSi menu | Chip ID matching the ROM size ([`a4b47f3`](https://github.com/michyprima/Maelle/commit/a4b47f3)) |
| Mario Kart DS, Phantom Hourglass, Chinatown Wars | Blank screens in DSi mode | 4 MB main RAM for DS titles ([`e16659e`](https://github.com/michyprima/Maelle/commit/e16659e)) |

## Other

- **Final Fantasy Crystal Chronicles: Ring of Fates** carries a DLDI header at ROM offset 0xFB1B0 and checks it when it
  sets up its main menu. The 16-bit ones'-complement sum of the header's 16 bytes, inverted and XORed with 0x1234, must
  be 0x752E. Patching a DLDI driver in changes it, and then every menu option only plays the error sound. Only patch
  homebrew: melonDS's rule is an ARM9 binary that starts before ROM offset 0x4000, or the game code `####`
  ([`2baa2a1`](https://github.com/michyprima/Maelle/commit/2baa2a1)). Checked on a Mac, not on a Wii U.
- **Phantom Hourglass's map** slides between the screens with the display swap changed mid-frame
  ([`9e43a8f`](https://github.com/michyprima/Maelle/commit/9e43a8f)). With one swap value a frame the slide never shows,
  and some frames come out with the screens swapped.
- **Hero of Sparta** (DSiWare) runs about 50 box tests a frame and waits for each result, which is slow if the geometry
  engine is on another thread ([`7ec9ca8`](https://github.com/michyprima/Maelle/commit/7ec9ca8)).
- **Metal Slug 7** runs its game logic at 30 updates a second. With the ARM9's instructions counted as NooDS does, its
  busy scenes fall to 12-18 updates a second while the frame rate stays at 60. Counted as for DSi software, they hold
  26-30 ([`d094c6b`](https://github.com/michyprima/Maelle/commit/d094c6b)). We first thought a DS slows down like that
  too. How a DS really does in those scenes hasn't been measured.
- **Bowser's Inside Story's Giant Battles** fell to 30 updates a second while Bowser breathes fire, with the ARM9
  counted as NooDS does. Counted at full speed, the ARM9 still has over 40% to spare there ([`bfdf4c2`](https://github.com/michyprima/Maelle/commit/bfdf4c2)). At that
  speed the battle intro hung until the card's command and gap clocks were counted ([`feaed39`](https://github.com/michyprima/Maelle/commit/feaed39)).
- **Bowser's Inside Story's fire breath** listens for blowing: it filters out higher pitches and then checks the
  level, so white noise does nothing. A sine below 1 kHz at half the full range or more, held for about 2 seconds,
  charges it ([`612ebbf`](https://github.com/michyprima/Maelle/commit/612ebbf)).
- **Bowser's Inside Story's Giant Battles** show 3D on both screens by drawing it on one each frame and capturing it
  for the other. An emulator that skips drawing frames still has to draw the ones a capture reads
  ([`4905dfd`](https://github.com/michyprima/Maelle/commit/4905dfd)).
- **Touch calibration comes with a save state.** Games convert touches with the calibration copied to RAM at boot, so
  a state made with other firmware brings its own. Converting with this firmware's put Bowser's Inside Story's touches
  25-30 pixels low ([`8568c3e`](https://github.com/michyprima/Maelle/commit/8568c3e)).
- **Pokémon Black 2 in DSi mode** spends a large share of its Press Start screen in BIOS HMAC-SHA1. Its town flyby
  wakes the idle thread about 3 times as often at 133 MHz as at 67 MHz.
- **New Super Mario Bros.' intro** draws BG2 and BG3 as extended affine backgrounds with the identity matrix on engine A
  the whole time, and Mario, Peach and the rest as 3D models of mostly compressed textures, 700-1,900 polygons a frame.
