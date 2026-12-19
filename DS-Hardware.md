# DS hardware

Things about the DS's video, 3D, memory and slot hardware found while making games run in Maelle. Everything here is
also true of a DSi running DS software, unless noted. See [Hardware notes](Hardware-Notes) for what **Measured**,
**Software** and **Unverified** mean.

## 3D engine

### Rasterization

- **The DS samples at pixel corners, not centers.** A renderer drawing with a GPU has to move vertices by just under
  half a pixel to pick the same pixels on edges. Moving them by exactly 1/64 of a pixel took in pixels outside long,
  shallow edges. 1/256 is safe up to edges 256 pixels longer one way than the other. On edges at exactly 45 degrees, see
  [the Wii U's vertex grid](Wii-U-Homebrew-Notes#formats-and-buffers)
  ([`872014f`](https://github.com/michyprima/Maelle/commit/872014f), [`8c773c7`](https://github.com/michyprima/Maelle/commit/8c773c7)).
- **Texture coordinates are rounded down to a texel,** not to the nearest one. A GPU sampling with ordinary rounding
  picks the next texel near texel edges, which shows up as an extra row of outline above sprites
  ([`872014f`](https://github.com/michyprima/Maelle/commit/872014f)).
- **Spans start and end on whole pixels.** The DS works out each row's span ends (x1 to x4) from its edge rules, then
  interpolates texture coordinates across the row between those whole-pixel ends. A GPU uses the exact edge positions.
  On flat, textured, rotated quads at about one texel per pixel, the GPU's edge pixels then read the next texel. Pokémon
  Black 2's intro showed black slits in Professor Juniper's coat
  ([`eeb7a93`](https://github.com/michyprima/Maelle/commit/eeb7a93)).
- **A quad isn't two triangles.** The DS fills a polygon a row at a time between its left and right edges, whatever its
  texture coordinates are. Mario Kart DS's Sky Garden floor has quads whose 4th corner is 23-46 texels from where the other
  3 put it. Split in two triangles, they crease along the diagonal, and the stones wobble while driving. Maelle cuts such
  polygons into bands at the rows of their vertices (**Software**, [`36ebefd`](https://github.com/michyprima/Maelle/commit/36ebefd)). Vertex colors
  crease the same way: Phantom Hourglass's dungeon paths have quads with one dark corner
  ([`7a88504`](https://github.com/michyprima/Maelle/commit/7a88504)).
- **Clipped vertices are rounded to the nearest unit,** not cut off. Cutting off the fraction can leave a texture coordinate a unit short.
  Text scrolling in at the screen's edge, as in Bowser's Inside Story's credits, then moves unevenly. **Measured** on a DSi
  with `tests/hardware/cliprows9.c`: both texture sweeps match on all 257 steps
  ([`a085099`](https://github.com/michyprima/Maelle/commit/a085099)).
- **6-bit vertex colors are widened to 9 bits as 8c + 7** between vertices, with 0 staying 0, as melonDS does. A clipped
  vertex's color is worked out at 5 bits, with red rounded differently from green and blue. **Measured** with the same ROM.
  The clipped colors' rule is a fit to its results: 1,525 of 1,542 steps match, and we don't know why the hardware does it
  ([`a085099`](https://github.com/michyprima/Maelle/commit/a085099)).
- **Z is interpolated coarsely.** Across a row it steps from the nearer end in whole 0x200 steps of the difference. Along an
  edge it goes by line, with a 22-bit reciprocal. The rules are melonDS's. In Pokémon Black 2 a ground shadow lies within
  about 0x30 of a Pokémon Center's door frame, so this rounding decides which one shows. A replay of one frame on a real DSi
  drew the shadow where these rules put it ([`4ec4467`](https://github.com/michyprima/Maelle/commit/4ec4467)).
- **Vertices on the near plane can come out with a depth below 0.** Bowser's Inside Story has some at -512. Interpolated as
  unsigned numbers they wrap to very far, which left black blocks in a transition. Maelle keeps depths within 0 to 0xFFFFFF,
  as melonDS does. What a DS does is **unverified** ([`cf39307`](https://github.com/michyprima/Maelle/commit/cf39307)).
- **Edge marking only marks a polygon's outline.** Inside a polygon whose texture mixes opaque and translucent texels, the
  polygon ID behind shows through. A renderer that just compares neighbouring IDs outlines the texels too, which put grey
  lines on Solatorobo's clouds (**Software**, [`129c4ab`](https://github.com/michyprima/Maelle/commit/129c4ab)).
- **Decal textures come out a level darker.** The blend is (texel × alpha + vertex × (63 - alpha)) / 64 in 6-bit levels,
  rounded down (GBATEK), so an opaque texel ends up one level below its own color
  ([`b16de4e`](https://github.com/michyprima/Maelle/commit/b16de4e)).
- **T-junctions leave real gaps, and the DS draws them.** **Measured** with `tests/gpu3d`, which replays one frame of
  The Legend of Zelda: Spirit Tracks' first tunnel with its exact clip coordinates. Where one polygon's vertex sits on
  another's edge, rounding vertices to whole pixels opens a slit up to about 0.6 px wide. With anti-aliasing on, the
  DS gives the edge pixel to the polygon and blends in only a little of what's behind. The real DS draws a dim line
  there (about 60-110 of 255 on one row), on the same rows and nearly the same X ranges as NooDS's software renderer.
  With anti-aliasing off it draws none. A GPU sampling pixel centers sees through the slit at full brightness
  ([`7fbda5b`](https://github.com/michyprima/Maelle/commit/7fbda5b), [`60ee9a7`](https://github.com/michyprima/Maelle/commit/60ee9a7)).
- **Full spans with anti-aliasing or edge marking hide cracks.** Pokémon Pearl's ground has one-pixel gaps between
  polygons, from vertices rounded to pixels. The DS only covers them because it draws edge pixels fully when
  anti-aliasing or edge marking is on. Pearl uses DISP3DCNT 0x39. Edge marking would otherwise outline each gap in black
  ([`cba0f94`](https://github.com/michyprima/Maelle/commit/cba0f94)).
- **The equal depth test has a margin, with two ends.** It's ±0x200 in Z and ±0xFF in W. Decals drawn with it, like
  Link's shadow in Phantom Hourglass, are cut and blink if depths are compared exactly
  ([`a4ed320`](https://github.com/michyprima/Maelle/commit/a4ed320)). A GPU renderer that only tests the near end, with
  "nearer or equal", draws over everything farther too. Portrait of Ruin's Invisible Man then gets a box around him
  ([`2671588`](https://github.com/michyprima/Maelle/commit/2671588)).
- **Toon and highlight polygons multiply the texture's alpha by the polygon's,** like modulated ones. With A3I5 or A5I3
  textures they can have both opaque and translucent pixels at full polygon alpha. A renderer that draws those in two
  passes needs both for these modes too. Phantom Hourglass's Force Gems are all translucent texels and vanish without
  the second one ([`9af5e8e`](https://github.com/michyprima/Maelle/commit/9af5e8e)).
- **High-res rendering and texture atlases don't mix.** The DS samples native pixel corners, so the last row or column of
  a flat polygon stops short of the neighbouring image in an atlas. Rendering at 2x samples halfway into that last
  pixel and reaches the neighbour's first texel. Ultimate Mortal Kombat's fight backgrounds then showed long
  wrong-coloured lines. A high-res renderer has to clamp texels on flat (equal-W) polygons to the range the DS would read
  ([`a480645`](https://github.com/michyprima/Maelle/commit/a480645)).

### Registers and state

- **`CLEAR_DEPTH` must start at the farthest depth (0x7FFF).** Plants vs. Zombies never writes it, or anything else in
  0x4000330-0x40003FF, and its 3D menu text only shows if the reset value is the far plane
  ([`882a49e`](https://github.com/michyprima/Maelle/commit/882a49e)). melonDS also starts the clear polygon ID at 63.
  Maelle keeps 0 there, which is **unverified** either way.
- **Polygons are sorted before drawing.** Solid ones come first, then translucent ones, each by bottom Y and then top Y,
  otherwise in the order they were sent. `SWAP_BUFFERS` bit 0 leaves the translucent ones in sent order (GBATEK; the
  order within each group is melonDS's). Pokémon Black 2 sends its street lamps' polygons first instead of last on a few
  frames, and without sorting their light flickers dark
  ([`cd102a7`](https://github.com/michyprima/Maelle/commit/cd102a7)).
- **Texture mappings can change once the frame is drawn.** The DS has finished its 3D lines by V-count 144 and starts
  the next frame at 215, and games remap texture VRAM in between. Mario & Luigi: Bowser's Inside Story maps its texture
  banks away at lines 168-170. A renderer on another thread has to finish reading textures before a remap takes effect
  ([`5a70104`](https://github.com/michyprima/Maelle/commit/5a70104),
  [`616bbcb`](https://github.com/michyprima/Maelle/commit/616bbcb)). Remapping also mustn't leave other banks unmapped
  for a moment while another thread reads them ([`4ec58c0`](https://github.com/michyprima/Maelle/commit/4ec58c0)).
- **GXSTAT bit 27 (busy) stays set from `SWAP_BUFFERS` until the swap at V-blank,** even once the FIFO is empty, because
  the engine is halted until then. Dragon Ball Kai Ultimate Butouden and Dragon Ball Origins 2 poll that bit to wait for
  the swap. If it clears early, they switch POWCNT1, VRAMCNT and DISPCAPCNT mid-frame and show bands at the top of
  both screens ([`8b7f79d`](https://github.com/michyprima/Maelle/commit/8b7f79d)).
- **The GXFIFO interrupt is a level, not an event.** Writing GXSTAT or IF has to re-check it. Mario Kart DS waits
  forever on its first 3D screen if the interrupt is only sent when a batch of commands drains the FIFO
  ([`adc8678`](https://github.com/michyprima/Maelle/commit/adc8678)).
- **Geometry commands start as soon as a word completes one.** Spirit Tracks paces itself on the geometry engine's
  latency. Starting commands 64 cycles later shows its title 40 frames late
  ([`3700ca5`](https://github.com/michyprima/Maelle/commit/3700ca5)).
- **Translucent polygons that write depth also set the depth fog uses.** In Mario Kart's Rainbow Road, the road is
  translucent (alpha 55-59) with "translucent new depth". If it doesn't update the fog depth, fog uses the sky behind it
  and the road vanishes into the fog colour ([`c06853e`](https://github.com/michyprima/Maelle/commit/c06853e)).
- **Fog is ANDed for every translucent pixel.** A translucent polygon with fog off turns fog off where it draws, even over
  a fogged solid pixel. Mario Kart DS's 3D name tags rely on this to show over the sky
  ([`5889e00`](https://github.com/michyprima/Maelle/commit/5889e00)).
- **Shadow polygons draw once per pixel and ID.** The marks shadow masks leave stay until the next group of masks. A
  shadow removes them as it draws, so overlapping faces of one shadow volume (Mario Kart DS's karts, several ID 3 faces in
  one model) don't darken twice ([`d60e811`](https://github.com/michyprima/Maelle/commit/d60e811)).
- **A translucent pixel over a clear pixel with alpha 0 isn't blended.** Its color is written as it is. Bowser's
  Inside Story's sky before a Giant Battle turns grey if it's blended with the clear color (**Software**,
  [`932c7a7`](https://github.com/michyprima/Maelle/commit/932c7a7)).
- **Compressed textures can point past the 6 palette slots.** A block's palette offset adds up to 0xFFFC to the texture's
  palette base. WarioWare: Touched!'s map has blocks like that, used or not. Maelle wraps addresses at 128 KB and reads slots
  6 and 7 as unmapped, as melonDS does. GBATEK doesn't say what's there, so it's **unverified**
  ([`06e32ab`](https://github.com/michyprima/Maelle/commit/06e32ab)).
- **Display capture keeps 5 bits per channel.** The 3D engine outputs 6-bit colours. A game that alternates showing live
  3D with a capture of it shows the captured frames exactly one 6-bit step darker on every channel. Phantom
  Hourglass's boat intro does this at 30 Hz on each screen, and on a TV over smooth water it reads as a blink. The real
  DS does it too. That follows from capture storing 15-bit colour, and Maelle's GPU and software renderers agree on
  every pixel (13,425 water pixels drop one step between two frames), but nobody filmed it on a DS.

### Render timing: RDLINES_COUNT and DISP3DCNT bit 12

**Measured** on a DS, a DSi in DS mode and a DSi in DSi mode with `maelle-rdlines.nds`, which gave identical results
on all three ([`24d3432`](https://github.com/michyprima/Maelle/commit/24d3432)). Results are in
`tests/hardware/rdlines-realds.bin`. melonDS's unmerged render timing model (PR #1911) was refitted to it and then
matched all 56 scenes ([`019422e`](https://github.com/michyprima/Maelle/commit/019422e), since reverted in
[`d72a2c0`](https://github.com/michyprima/Maelle/commit/d72a2c0) because no tested game reads it):

- The line buffer stalls at 49 lines. RDLINES_COUNT is the fewest lines waiting during the frame, minus 2.
- Bit 12 (underflow) is set 2 lines before the pair of lines that overruns, at H-blank.
- RDLINES_COUNT reads 63 until two swaps after POWCNT1 bit 2 turns the 3D engine on.
- Once behind, each line pair draws only what fits, with a partial pair at the transition. The captures in the results
  file show the real cut-off.
- The fitted costs are in the model's commit. Only axis-aligned quads were measured. How sloped edges cost is still open.

None of 18 games tested read RDLINES_COUNT, but nearly every game reads DISP3DCNT.

## Display FIFO and capture

**Measured** on a DSi in DSi mode with `maelle-fifo.nds`. A DSi in DS mode matched too
([`846ae58`](https://github.com/michyprima/Maelle/commit/846ae58), [`ca5c7dd`](https://github.com/michyprima/Maelle/commit/ca5c7dd)).
The full write-up is in `tests/hardware/README.md`. In short:

- DMA timing 4 (main memory display) is requested every 8 pixels, 32 times a line, and only while the FIFO is shown or
  captured. Only channels that were already running when the frame started answer, and V-blank stops them. NDMA mode 9
  is the same, except that V-blank doesn't stop it.
- A repeating DMA sends at most 16 bytes per request, then carries on with the rest of its count at the next request.
- Each halfword written by DMA is a pixel. Halfword writes from the CPU only move the FIFO on with the top half.
- Writes land between the display reading pixels 8n + 2 and 8n + 3.
- A DMA without repeat sends its whole count at the first request, as fast as the bus allows.
- **Capture blending rounds to the nearest** ((x + 8) / 16), and **a source B pixel with bit 15 clear blends as black.**
  This is true for every capture, not only the FIFO.

Still open: source A's alpha in blends, NDMA mode 9 started mid-frame, and whether an original DS or DS Lite does the same.

## 2D engine

- **BG0HOFS scrolls the 3D layer too,** when BG0 shows it. What comes in from outside the 256-pixel 3D image is
  transparent (GBATEK, and melonDS does the same). Mario Kart DS holds its character select kart at a scroll of -46 and
  slides it in and out this way ([`2767984`](https://github.com/michyprima/Maelle/commit/2767984)).
- **POWCNT1's display swap (bit 15) applies line by line.** Phantom Hourglass slides its map between the screens by
  setting it at line 191 and clearing it at a line that moves each frame
  ([`9e43a8f`](https://github.com/michyprima/Maelle/commit/9e43a8f)).
- **BG2 and BG3 rotation and scaling parameters start as the identity matrix.** Bitmap-mode homebrew relies on that and
  never writes them ([`d5deba9`](https://github.com/michyprima/Maelle/commit/d5deba9)).
- **Games change OAM, palettes and VRAM in the middle of a frame.** Contra 4 rewrites OAM at lines 30, 62, 94, 126 and 158
  to show more sprites than it holds ([`7ca0315`](https://github.com/michyprima/Maelle/commit/7ca0315)). Golden Sun: Dark Dawn's
  title shows the same row of VRAM on every line, and an H-blank DMA refills it each time
  ([`4f1e9c5`](https://github.com/michyprima/Maelle/commit/4f1e9c5)). A renderer that runs behind the CPU has to keep up with both.
- On the GBA, transparent sprite pixels can still lower the priority under them, so rows with nothing opaque can't
  be skipped as they can on the DS ([`ffe09f8`](https://github.com/michyprima/Maelle/commit/ffe09f8)).

## Timers

- **A running timer reads FFFF until it overflows.** If the counter is worked out from the cycles left and rounds the
  wrong way, it reads 0000 for up to a prescaler tick before the overflow sets its IRQ flag. The SDK's tick count takes
  0000 with no flag as "no overflow yet" and comes out 65,536 ticks low, so the next alarm fires late. In Phantom
  Hourglass each late alarm leaves the dungeon echo 80 samples further behind the capture, until after 10-15 minutes it
  turns into a loud buzz ([`c99c9fc`](https://github.com/michyprima/Maelle/commit/c99c9fc)).

## Math registers

- **The `DIVCNT` division-by-zero bit belongs to the current operation.** Code that sets up a division and checks the
  bit before reading the result has to see this division's bit, not the last one's
  ([`e87d862`](https://github.com/michyprima/Maelle/commit/e87d862)).
- **The square root has to be exact for 64-bit inputs.** Floating point isn't exact for them (and on the Wii U it's done in
  software anyway). Use an integer square root ([`b1db67c`](https://github.com/michyprima/Maelle/commit/b1db67c)).

## Slot-2 (GBA slot)

From GBATEK, melonDS and DeSmuME where noted, with no game or real hardware check yet
([`656ed6a`](https://github.com/michyprima/Maelle/commit/656ed6a)):

- **An empty slot reads open bus,** the halfword of the address, with ROM access timing.
- **`EXMEMCNT` bit 7 gives the slot to one CPU.** The other CPU reads 0 from it. Its slot bits also show in the ARM7's
  `EXMEMSTAT`. The DSi's ARM7 card driver refuses to read the header if `EXMEMSTAT` reads a fixed 0x6000
  (**Software**, [`fdb4691`](https://github.com/michyprima/Maelle/commit/fdb4691)).
- **8-bit SRAM reads are repeated** across the bus width.
- **Rumble Pak:** reads `(addr / 2) & 0xFFFD`. Bit 1 flips the motor.
- **Memory Expansion Pak:** 8 MB at 0x9000000, with a lock register at 0x8240000.
- **GBA carts with GPIO:** rumble is on pin 3 (WarioWare: Twisted, Drill Dozer). The Boktai solar sensor is a counter
  read through the pins. Both work with the cart in the slot in DS mode and in GBA mode.
- **WarioWare: Twisted's gyro** is on the same pins. A pulse on pin 0 takes a sample and puts its first bit on pin 2, and each
  falling edge of pin 1 brings the next. At rest it reads 0x6C0, and higher when turned clockwise (GBATEK). mGBA puts the
  first bit out only at the first edge, which gives the game half the value. The game's own routine reads each bit before
  taking the clock low (**Software**, [`0dca80b`](https://github.com/michyprima/Maelle/commit/0dca80b)).
- **The tilt sensor** (Yoshi Topsy-Turvy, Koro Koro Puzzle) takes a sample when 0x55 is written to 0xE008000 and then 0xAA to
  0xE008100. It's read back at 0xE008200-0xE008500. At rest it reads 0x392 and 0x3A0, and changes by 79 per g, as in mGBA.
  Yoshi Topsy-Turvy plays right with these values (**Software**, [`0dca80b`](https://github.com/michyprima/Maelle/commit/0dca80b)).
- **WarioWare: Twisted pulses its motor about 30 times a frame,** so checking the pin once a frame can miss a buzz.
- **The DS menu passes the slot between the CPUs many times a frame** through `EXMEMCNT`, and so does Arkanoid DS with its
  paddle. An emulator that remaps the whole slot each time loses a lot of speed
  ([`dfcdb5d`](https://github.com/michyprima/Maelle/commit/dfcdb5d), [`ec13206`](https://github.com/michyprima/Maelle/commit/ec13206)).

## Cartridges

- **FLASH size can't be told from commands.** Spirit Tracks has a 1 MB chip and keeps a marker at 0xF4E00. Assuming 512 KB
  drops that write, and the game refuses to continue with a "could not be written" error. Reads past a chip's end read
  0xFF, like erased FLASH ([`93cf79a`](https://github.com/michyprima/Maelle/commit/93cf79a)).
- **Save chips ignore writes that aren't enabled.** From GBATEK and ST's M95040 datasheet, with no test on real cards
  ([`a18fcd7`](https://github.com/michyprima/Maelle/commit/a18fcd7),
  [`d80c74b`](https://github.com/michyprima/Maelle/commit/d80c74b)):
  - Every write, program and erase needs command 06 first, and the latch clears afterwards. In traces of 30 games, every
    write follows a 06.
  - 05 reads the write enable latch and the EEPROM/FRAM protection bits. Bits 4-7 read as set on 0.5 KB EEPROM. 01 sets
    the protection.
  - 0.5 KB EEPROM reads wrap at the chip's end, and writes wrap within their 16-byte page. Other EEPROM and FRAM
    addresses mirror past the chip's size.
  - On FLASH, 02 (page program) only clears bits, DB erases a 256-byte page, D8 erases a 64 KB sector, and 0B reads
    after a dummy byte. Daigassou! Band-Brothers DX saves with erase and page program.
    Its 8 MB chip comes with `BBDX1234` at 0x14 bytes into each of the last two 64 KB sectors, and the game shows a card
    error on a blank one ([`023746f`](https://github.com/michyprima/Maelle/commit/023746f)).
- **A blank save chip reads 0xFF.** Final Fantasy Crystal Chronicles: Ring of Fates only reads its EEPROM until it first
  saves, so an emulator that waits for a write to detect the chip still has to answer 0xFF
  ([`67ac705`](https://github.com/michyprima/Maelle/commit/67ac705)).
- **A read with a 1-byte address and 1 data byte suggests EEPROM 0.5 KB, but doesn't prove it.** The Simpsons Game starts that
  way, then writes with command 0x02, which otherwise looks like 64 KB EEPROM
  ([`e784480`](https://github.com/michyprima/Maelle/commit/e784480)). We first thought nothing else did, but Bejeweled 3 and
  Bejeweled Twist probe their 64 KB EEPROM the same way. A blank chip answers every probe with 0xFF, so only the first write
  tells them apart: over 18 bytes (command, address and a 16-byte page) can't be 0.5 KB. Bejeweled's is 31
  (**Software**, [`e4df72b`](https://github.com/michyprima/Maelle/commit/e4df72b)).
- **Leaving SPI mode ends a save chip command.** Dementium II ends each command of its save type probe by setting
  AUXSPICNT back to ROM mode, not by sending a last byte without hold, as melonDS handles. Commands an EEPROM doesn't
  have, like the 9F chip ID, read 0xFF. Without both, the game says its save can't be accessed (**Software**,
  [`b7ff43d`](https://github.com/michyprima/Maelle/commit/b7ff43d)).
- **A card transfer's first word waits for the command and gaps.** The 8 command bytes and the leading gaps set in
  ROMCTRL come before the first word, unless ROMCTRL bit 30 skips them (GBATEK; melonDS counts them the same way).
  Bowser's Inside Story reads 0x200 bytes after a 1,623-clock gap, and with its ARM9 at full speed it hung when the
  data came a quarter of the real time early (**Software**, [`feaed39`](https://github.com/michyprima/Maelle/commit/feaed39)).
- **Some cards keep their save on the ROM chip (NAND)**, like WarioWare: D.I.Y. and Jam with the Band. Jam with the Band
  only finishes a profile after the whole first song, so a name prompt after an earlier reboot is normal
  ([`73ce9c1`](https://github.com/michyprima/Maelle/commit/73ce9c1)).
- **The chip ID has to fit the ROM size.** NooDS answered `00001FC2` (32 MB) for every card. The DSi menu treats a card
  whose ID doesn't fit it as no card at all, so Pokémon Black (256 MB) and Black 2 (512 MB) didn't show. Bit 30 marks a DSi
  title ([`a4b47f3`](https://github.com/michyprima/Maelle/commit/a4b47f3)).

## Lid and sleep mode

From GBATEK and melonDS where noted, checked on a Wii U with New Super Mario Bros.
([`98c3f63`](https://github.com/michyprima/Maelle/commit/98c3f63)):

- **`EXTKEYIN` bit 7 is set while the lid is closed,** and opening it sends the ARM7 interrupt 22 (GBATEK).
- **Sleep mode (`HALTCNT`) stops the whole system** until an enabled interrupt from the lid, the keys or the clock
  (after melonDS).
- **Games clear the lid's interrupt right before sleeping,** up to 100 frames after the lid closes (Dementium II about
  100, Portrait of Ruin about 65). If the lid opens again before that, nothing is left to wake them. Maelle wakes the
  ARM7 if only the lid or the card could and the lid is already open. What a real DS does there is **Unverified**.

## Power management

The registers follow GBATEK, with its mirrors: 0-3 on a DS, 0-4 on a DS Lite (5-7 mirror 4, the rest mirror 0-7), and
0-4 on a DSi, which reads 0 elsewhere ([`b2806b8`](https://github.com/michyprima/Maelle/commit/b2806b8)).

- **Bit 6 of register 0 turns the system off.** **Software**: the DS menu sets it after "The system will now shut down."
  when Settings is quit after a change. Without it, the screens stay black. Maelle closes the game and goes back to the
  file browser.
- Not emulated: the DSi's register 10h (its reset bit, which DS Download Play uses to go back to the DSi menu), and
  registers 2-3 reading FFh and register 0 bit 0 reading 1 in DSi mode (GBATEK).

## RTC

- **Games read the day of the week.** Mario Kart DS, Spirit Tracks and Resident Evil run differently once the RTC
  reports it (Mario Kart from frame 30), so an emulator test that hashes frames shouldn't compare runs across that change
  ([`14cb4a3`](https://github.com/michyprima/Maelle/commit/14cb4a3)).
- **The GBA cart RTC's AM/PM flag is hour bit 7.** On the DS's RTC it's bit 6. It's set for 12-23 h in 24-hour mode too.
  In GBA mode the date and time can't be written ([`cde2f26`](https://github.com/michyprima/Maelle/commit/cde2f26)).
- **A GBA cart RTC that a game has set stays in 24-hour mode,** since its battery keeps it. Goomba Color reads the hours
  as 24-hour without setting the mode. Pokémon Emerald finds a clock in 12-hour mode wrong and resets it at boot.
- **Gen 3 Pokémon ROM hacks often add a cart RTC** without the plain `SIIRTC_V` string. Goomba Color (game code `GMBC`)
  uses the cart RTC for MBC3 clocks, and detects it by writing 1 to 0x080000C8 and reading it back
  ([`0931bd6`](https://github.com/michyprima/Maelle/commit/0931bd6)).

## Sound

- **A test ROM that sets the sound registers itself may be silent on hardware.** Without libnds's sound driver, nothing
  turns the speaker amplifier on beyond its starting state. Maelle keeps the power management chip's registers
  (SPI device 0) but doesn't use the amplifier bits for sound.
- **Games process captured sound just behind the capture.** Phantom Hourglass captures the mixer into two 1 KB buffers
  that channels 1 and 3 play back into it. Volume 127 and full pan count as 128 (GBATEK), so the loop has
  a gain of exactly 1. Its ARM9 scales each sample in place, 3 to 19 samples after the capture wrote it. An emulator that makes sound late
  in batches overwrites some processed samples with raw ones, and the echo never dies away
  ([`5f90345`](https://github.com/michyprima/Maelle/commit/5f90345)).

## GBA mode

- **Wait states matter to games.** Mario & Luigi: Superstar Saga grows the star that starts a battle by the V-blanks since its
  last game frame. On a GBA those frames run past a V-blank. Without wait states they never do, so the star stays at size 0 and
  the game waits forever (**Software**, [`aa214b6`](https://github.com/michyprima/Maelle/commit/aa214b6)). Counting them only for
  code wasn't enough. Data accesses and DMA have to pay too, or the star still sticks on some frames
  ([`14f194e`](https://github.com/michyprima/Maelle/commit/14f194e)).
- **What we count,** from GBATEK and mGBA: code fetches and data accesses pay their region's wait states, from `WAITCNT` for the
  cartridge and SRAM. A jump pays for refilling the pipeline. The prefetch buffer shortens data accesses outside the
  cartridge. DMA stops the CPU for 2 cycles a unit plus its wait states. Along one route in Superstar Saga, the star's size
  and the V-blank count match mGBA on all 9,800 frames. mGBA's own timing tests still go better in mGBA, with 1,768 of
  2,020 passing against our 1,202.
- **A BIOS replacement needs the BIOS's timing.** Superstar Saga's copies go through `CpuSet`, so one that takes no time sticks
  the star again. Maelle's functions cost what the real BIOS's take when Maelle runs it, within 2% on 110 timed calls
  ([`cf48083`](https://github.com/michyprima/Maelle/commit/cf48083)).
- **Reading the BIOS from outside it gives the last opcode the BIOS fetched.** Byte and halfword reads get the bytes their
  address picks, not always the low ones (GBATEK, and mGBA does the same). Superstar Saga reads through a null pointer
  this way every frame of its battle transition ([`db841df`](https://github.com/michyprima/Maelle/commit/db841df)).
- **The serial port with nothing plugged in,** **Measured** on a GBA SP with `tests/hlebios`: inputs read high once settled,
  and `RCNT` reads 0x800F in General Purpose mode. Normal transfers on the internal clock finish, with ones shifted in.
  Multi-Player transfers and ones on an external clock never end ([`b17dcaa`](https://github.com/michyprima/Maelle/commit/b17dcaa)).
- **The noise channel is clocked at 524,288 Hz / r / 2^(s+1),** and sound lengths count up to 64, or 256 for the wave channel,
  so a higher value plays for less time (GBATEK, [`6203046`](https://github.com/michyprima/Maelle/commit/6203046)).
- **Pokémon Emerald runs its main loop from the ROM's first page,** which also holds the cart RTC's registers at
  0x80000C4-0x80000C9. An emulator that takes that whole page out of its fast path to catch them slows every opcode fetch
  ([`79de90e`](https://github.com/michyprima/Maelle/commit/79de90e)).
