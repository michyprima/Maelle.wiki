# Wii U homebrew notes

Things about the Wii U's hardware, Cafe OS, wut and Aroma that Maelle ran into, most of them found the hard way.
They're written for anyone making Wii U homebrew, emulators especially. Tested on a retail console under Aroma, with
wut 1.9.x and devkitPPC.

## Runtime code generation (JIT)

Tested with a small test app before any JIT work:

- **`OSGetCodegenVirtAddrRange` gives 32 MB at 0x01800000.** `OSGetCodegenCore()` is 1, and `OSGetCodegenMode()` is
  0x80000000.
- **`OSCodegenCopy` fails in this mode.** Don't use it.
- **What works:** `OSSwitchSecCodeGenMode(CODEGEN_RW_)`, write the instructions directly, `DCFlushRange`,
  `OSSwitchSecCodeGenMode(CODEGEN_R_X)`, `ICInvalidateRange`, then call. Rewriting the same address and calling it again
  works too.
- **Each mode switch costs about 1 µs,** so batch compiles. The switch returns nonzero garbage rather than 1, so treat
  any nonzero value as success.
- **Only core 1 can run code from that area.** Threads can't change cores once they're running, so the JIT's thread has to
  be created on core 1 ([`7d503bb`](https://github.com/michyprima/Maelle/commit/7d503bb)).
- **32 MB is close enough for relative branches to reach** anywhere in the area, so generated code can call shared
  routines with `b`/`bl`.

## Espresso (the CPU)

- **`lwarx`/`stwcx.` need a cache workaround** that Cafe OS's own atomics have and `std::atomic`'s read-modify-write
  operations don't (described by fail0verflow in 2013). Values shared between cores with exchange or compare-and-swap need
  an atomic built on Cafe OS's ([`0d12a01`](https://github.com/michyprima/Maelle/commit/0d12a01)).
- **Build with `-fno-allow-store-data-races`.** `-Ofast` turns on `-fallow-store-data-races`, which lets GCC add stores
  the source doesn't make. On a multi-core console these lose other threads' updates and caused rare permanent freezes.
  Every build variant needs the flag, and `make` doesn't notice when only flags change, so clean after changing them.
- **There's no `fsqrt`** (Espresso is a Broadway descendant), and **64-bit multiplies take several instructions.** The
  FPU is fine, but a `double` square root is a software routine.
- **GCC doesn't merge byte loads into one big-endian load** the way it does on little-endian hosts. Emulators reading
  little-endian guest memory should use `lwbrx`/`lhbrx`/`stwbrx`/`sthbrx` explicitly
  ([`8f32105`](https://github.com/michyprima/Maelle/commit/8f32105)).
- **`size_t` is 32 bits, so offset checks can wrap.** `offset + sizeof(T) <= count` passes when a 32-bit offset has
  wrapped to 0xFFFFFFFF. A 64-bit host promotes it and hides the bug. Write
  `offset < count && count - offset >= sizeof(T)`. This broke looping sounds in Mario Kart DS on the Wii U only
  ([`967004f`](https://github.com/michyprima/Maelle/commit/967004f)).
- **`long` is 32 bits.** Files past 2 GB need `fseeko`/`ftello` with 64-bit offsets
  ([`9b6c90a`](https://github.com/michyprima/Maelle/commit/9b6c90a)).
- **Memory latency dominates.** Copying a 1 KB line took about 7 µs from write-allocate misses, and copying a 786 KB frame
  took 1.7 ms. Claiming cache blocks with `dcbz` before overwriting them helps a lot: writing GPU vertices went from 3.3
  to 1.3 ms a frame ([`4e1d73b`](https://github.com/michyprima/Maelle/commit/4e1d73b)).
- **Tables a multiple of 4 MB apart share cache sets.** Writing the same entries of all six of Maelle's memory maps in one loop
  was slower than one or two maps at a time ([`dfcdb5d`](https://github.com/michyprima/Maelle/commit/dfcdb5d)).
- **`dcbt` prefetching made things slower** in every place tried.
- **Code size costs more than calls.** The L1 instruction cache is 32 KB. Inlining memory accesses into generated code
  cut calls but grew the code and lost speed. Shrinking generated code was the strongest speedup found.
- **`divwu` is cheap compared to the alternatives.** A multiply-and-correct replacement for a division was slower.
- **Instruction counts don't predict time for code that moves data.** A sound mixer rework running 29% fewer instructions
  saved about nothing on its own. Measure on the console.
- **Reading memory the GPU wrote is slow.** It has to be dropped from the CPU's cache first, and every read then
  misses. Reading a 512x384 frame back took about 8 ms ([`0a4dbc9`](https://github.com/michyprima/Maelle/commit/0a4dbc9)).
- **Work on one core can slow the others** through shared memory traffic. Moving a frame conversion off core 2 made the 2D
  threads on cores 0 and 2 finish sooner.

## Memory

- **wut gives all of MEM2 to newlib's `malloc` at startup** (about 911 MB here), and the MEM2 heap then reports nothing
  free. `malloc` grows up from the bottom, so one huge block freed in the middle can leave no room for another
  ([`9f82c31`](https://github.com/michyprima/Maelle/commit/9f82c31)).
- **You can replace wut's heap** by defining `__init_wut_sbrk_heap`, `__fini_wut_sbrk_heap` and `__wut_sbrk_r`. Maelle
  keeps ROMs at the top of the same memory, so a 512 MB one still fits after a 256 MB one was freed.
- **`MEMAllocFromDefaultHeapEx` returns null for negative alignments,** so it can't allocate from the top down (tested
  under Aroma).
- **Reading past a block at the very top of memory crashes** with a DSI exception, where elsewhere it just reads
  whatever comes next. If you map guest memory in pages, allocate whole pages
  ([`7bf44da`](https://github.com/michyprima/Maelle/commit/7bf44da)).

## Cafe OS threads

- **Threads can't change cores while running.** Create them with their affinity set.
- **Don't free a thread's stack right after joining it.** The thread can still be exiting on its stack. Allocate the stack
  and the `OSThread` together, and free them from a deallocator (`OSSetThreadDeallocator`) once the thread has fully
  exited ([`97dedf5`](https://github.com/michyprima/Maelle/commit/97dedf5)).
- **`OSYieldThread` only gives way to threads of equal or higher priority.** A spinning thread starves anything lower on
  its core. A worker below priority 16 on core 2 never ran while other threads spun there. Lowering a worker's priority
  below a spinning thread hung the app.
- **`std::mutex` is recursive in wut,** since it's built on `OSMutex`.
- **`OSThread::coreTimeConsumedNs` gives meaningless values** (for example 159% of one core).
- **wut 1.9.2 changed thread entry points** to take a `void*` instead of a `const char**`. Cast your entry function for
  `OSCreateThread` to build with both ([`a5e03c0`](https://github.com/michyprima/Maelle/commit/a5e03c0)).
- **A thread exiting can hang behind a spinning thread on its core,** and freeing memory from an alarm callback isn't safe
  with the heap's lock. A profiler that samples another core should keep one thread there for good
  ([`a6df9d0`](https://github.com/michyprima/Maelle/commit/a6df9d0)).
- **`abort()` freezes the console** with a striped screen and no message. Route failed assertions to `OSFatal` instead.
- **Apps load at the link address + 0x0A000000.** An ELF linked at 0x02000000 runs at 0x0C000000, so subtract
  0x0A000000 from a crash or hang address before `addr2line`. Addresses at 0x0103xxxx are system libraries.

## Aroma and the file system

- **Never do file I/O from core 0.** When a thread on core 0 makes a file call (through `__wut_fsa_*`), Aroma's
  ContentRedirection plugin's "IO Thread 0" can spin at top priority while the call waits, starving everything else on
  core 0 for good. The FTP plugin makes it worse by also spinning on core 2. Run file-using threads on core 2 and keep file
  calls from overlapping ([`66f7f3b`](https://github.com/michyprima/Maelle/commit/66f7f3b)).
- **Every SD card read costs about 4-5 ms of fixed latency,** even for 16 KB. Unbuffered stdio only cut it from 5.5 to
  4.3 ms, so the cost is in the file system, not newlib. Read big chunks (1 MB reads loaded a 256 MB ROM in 13 s where
  small ones took 28 s), cache, and write back in chunks
  ([`cf42a2d`](https://github.com/michyprima/Maelle/commit/cf42a2d), [`58179a0`](https://github.com/michyprima/Maelle/commit/58179a0)).
- **Writes cost milliseconds each too.** 900 sector writes in one frame stopped the app for many seconds.
- **The Wii U's file system stops at 4 GB** per file.
- **A mutex isn't fair.** A loader that takes the lock back right after each block starves everything else waiting for it,
  so count waiters and step aside ([`9340bfb`](https://github.com/michyprima/Maelle/commit/9340bfb)).

## Exiting cleanly

- **Handle system messages while the app runs,** not only at exit, or the HOME button does nothing
  ([`ca9be97`](https://github.com/michyprima/Maelle/commit/ca9be97)).
- **Stop writing files once the system asks for the foreground.** A logger that kept writing to the SD card while the
  system took the foreground away hung the exit ([`d1920ba`](https://github.com/michyprima/Maelle/commit/d1920ba)).
- **Closing from the HOME menu suspends threads on cores 0 and 1,** so anything that waits on them can't be torn down
  then.
- **Shut down what you started when exiting from your own menu:** close sockets, end your threads, close audio, shut
  down the controllers, and then graphics and the SD mount on the UI's core after the system has taken the
  foreground. Otherwise the Wii U Menu can stop loading, or powering off can hang later
  ([`926a657`](https://github.com/michyprima/Maelle/commit/926a657), [`d373cf2`](https://github.com/michyprima/Maelle/commit/d373cf2)).

## GX2 and the GPU

### Hangs

- **Never draw 0 vertices.** `GX2DrawEx` with a count of 0 (including a zero-count indexed line draw) hangs the GPU until
  the system resets it about 1.16 s later. After that reset, exiting to the Wii U Menu hangs. If you see a fixed 1.1-1.2 s
  stall with ordinary content, it's a GPU hang and reset, not slow work
  ([`c3a3800`](https://github.com/michyprima/Maelle/commit/c3a3800)).
- **`GX2DrawDone` never returns after a GPU hang.** To find the draw that hangs, poll timestamps instead
  ([`3e68792`](https://github.com/michyprima/Maelle/commit/3e68792)).
- **Copying or resolving surfaces changes GPU state your context keeps.** After a surface copy, set your state again, as
  you would after resolving a multisampled buffer. Leaving it caused random GPU hangs within minutes
  ([`1ad38a9`](https://github.com/michyprima/Maelle/commit/1ad38a9)).
- **`GX2Invalidate` with GPU modes writes GPU commands.** If two threads use GX2, it must happen under the same lock as
  everything else, or the GPU hangs after a while.
- **Don't wait for the GPU while holding a lock the other GX2 user needs.** Flush, release the lock, then wait for your
  timestamp ([`71eec22`](https://github.com/michyprima/Maelle/commit/71eec22)).

### Formats and buffers

- **`FLOAT_D24_S8` can't resolve tiny depths** like 1/W ≈ 1e-5, which gave straight bands of polygons drawn behind
  others. `FLOAT_X8_X24` (32-bit float depth) fixed precision, but its stencil misbehaved. A 24-bit fixed-point depth
  buffer (`UNORM_R24_X8`) with values scaled to the frame's range worked ([`2a16dea`](https://github.com/michyprima/Maelle/commit/2a16dea)).
- **The GPU writes `FLOAT_R32` render targets little-endian.** The CPU has to byte-swap them. RGBA8 reads fine as
  0xRRGGBBAA.
- **`GX2SetDepthStencilControl`'s stencil operations are ordered (pass, depth-fail, fail).** It's easy to copy a call
  and mark on depth fail by mistake.
- **Locking and unlocking a GX2R buffer invalidates the whole buffer.** With three vertex buffers, each textured quad
  flushed about 160 KB. Flush only the range you wrote ([`568cdcf`](https://github.com/michyprima/Maelle/commit/568cdcf)).
- **Creating textures is slow: 0.14-0.36 ms each** in Metal Slug 7, up to 160 ms in one 3D frame. In a later run,
  allocating the memory took about 131 µs of it and GX2's setup 7 µs. Keep unused textures in a pool by size
  ([`254390d`](https://github.com/michyprima/Maelle/commit/254390d)). `mallinfo` walks the free blocks, so don't call it
  every frame to size the pool.
- **Flushing many vertices costs time on the CPU.** About 800 KB a frame was most of the cost of sending draws.
- **Tiled render targets draw faster than linear ones,** about 0.9 ms a frame in a heavy scene. Keep linear only what the
  CPU reads ([`922c4a8`](https://github.com/michyprima/Maelle/commit/922c4a8)).
- **Put the render targets the GPU uses most in MEM1.** With 4x 3D in Pokémon Black 2, moving color, attributes and depth there
  from MEM2 took the GPU from 12.9 to 9.2 ms a frame in one place and from 13.3 to 10.1 ms in another. WHB takes all of MEM1
  for itself, but its `GfxHeapAllocMEM1` gives some back. It's in libwut, though not in its headers. With a 1080p TV, 13.4 MB
  were left ([`92e24cc`](https://github.com/michyprima/Maelle/commit/92e24cc)).
- **Vertices land on a grid of 1/256 of a pixel, probably by rounding down.** Two polygons sharing an edge at exactly 45 degrees
  showed a crack between them, until positions were moved 1/512 of a pixel further. That fits the crack, but wasn't
  measured on its own ([`21abd03`](https://github.com/michyprima/Maelle/commit/21abd03)).
- **`GX2_PRIMITIVE_MODE_QUADS` exists** and takes 4 vertices a quad instead of 6
  ([`d603504`](https://github.com/michyprima/Maelle/commit/d603504)).
- **The TV's and GamePad's scan buffers keep their pixels between frames.** Only redraw what changed
  ([`ed047eb`](https://github.com/michyprima/Maelle/commit/ed047eb)).
- **The UI loop is held at the display's rate by GX2's swap,** so time saved shows up as waiting inside the swap, not
  as a faster loop.

### Latte shaders and latte-assembler

- **A group can't read the same channel of different GPRs in one cycle** (bank conflicts). latte-assembler doesn't check
  this, and the bad code stalled the GPU about 0.7 s every frame ([`f9bb07a`](https://github.com/michyprima/Maelle/commit/f9bb07a)).
  The packing rules are in [`src/ui/console/shaders/README.md`](https://github.com/michyprima/Maelle/blob/master/src/ui/console/shaders/README.md),
  after Mesa's `r600_asm.c`: vector slot = destination channel, one GPR per channel per read cycle, at most 2 constant-file
  reservations, transcendental-slot ops and `KILL` alone.
- **Pack ALU instructions into VLIW groups.** One instruction per group runs up to 5 times slower. Packed, full-screen
  passes became texture-fetch bound ([`3c94aff`](https://github.com/michyprima/Maelle/commit/3c94aff)).
- **Literal words are stored per literal operand** at the channel it names, not deduplicated. The GPU reads words up to
  the highest channel used, so give every literal operand its own channel (at most 4 a group) or the clause falls out
  of step. 0.0, 0.5 and 1.0 become inline constants. ALU `CNT` counts literal slots.
- **latte-assembler sets `CB_SHADER_MASK` to 0xF.** For 2 render targets, patch it to 0xFF.
- **latte-assembler hangs on non-numeric ADDR/CNT placeholders** instead of erroring. It does check numeric clause
  ADDR and CNT values and tells you the expected ones. TEX ADDR = 32 + CNT, rounded up to a multiple of 8.
- **Program words are little-endian** in GFD block type 7.
- **Sample with only the coordinates you mean.** Once a texture coordinate attribute carried extra values in .zw,
  `SAMPLE R0, R0` hung the GPU. `R0.xy00` works.
- Running latte-assembler on a Mac:
  `docker run --rm --platform linux/amd64 -v $PWD:/s -w /s devkitpro/devkitppc ./latte-assembler compile X.gsh --vsh X.vsh --psh X.psh`

## Display and WHB

- **If the GamePad is off when the app starts, WHB gives it no display buffer,** and it stays black after it's turned on.
  Set one up whenever the GamePad's display mode differs from the one the current buffer is for, and again after getting
  the foreground back, since WHB sets up its own then ([`a464d0e`](https://github.com/michyprima/Maelle/commit/a464d0e)).
  Anything you took from its MEM1 heap has to be allocated again then too, and what it held is lost.
- **With the TV set to 4:3 at 480i/480p, `WHBGfxInit` gives the TV a 640x480 buffer.** A layout worked out for 854x480 is
  squeezed to three quarters of its width ([`11a16d5`](https://github.com/michyprima/Maelle/commit/11a16d5)).
- **A connected GamePad costs about 0.2-0.35 ms of CPU a frame** for the system's streaming, in any screen arrangement.
- **The system font is there for your own text.** `OSGetSharedData(OS_SHAREDDATATYPE_FONT_STANDARD, 0, &data, &size)`
  gives a TrueType font that stb_truetype can draw from
  ([`1d231d8`](https://github.com/michyprima/Maelle/commit/1d231d8)).

## Audio

- **Sample order is easy to swap on big-endian.** If you pack stereo as `(right << 16) | left` in a 32-bit word and hand
  it to SDL as 16-bit pairs, right comes first in memory on the Wii U and plays on the left
  ([`1e11cb9`](https://github.com/michyprima/Maelle/commit/1e11cb9)).
- **Output buffers of 512 samples** let an emulator fall further behind before running dry than 1024 do
  ([`eea6f2f`](https://github.com/michyprima/Maelle/commit/eea6f2f)).
- **`AXRegisterDeviceFinalMixCallback` lets you capture what the mixer actually plays.** Its struct, from decaf:
  `int32_t **data; uint16_t channels, samples, devices, channelsOut`, with `data[device * channels + channel]`. The mixer
  runs in 3 ms frames at 48 kHz ([`454b271`](https://github.com/michyprima/Maelle/commit/454b271)).
- SDL 2.32.10's Wii U backend uses two 512-sample buffers and one AX voice per channel, moving loop offsets from a 3 ms
  frame callback.

## Sockets (nsysnet)

Found while porting libslirp ([`44664d9`](https://github.com/michyprima/Maelle/commit/44664d9)). Each looked fine on a
desktop:

- **`poll()` returns -1 with `EINVAL` straight away** for an empty fd array, and when any fd is above 31. A poll loop then
  spins. Poll sockets one at a time instead.
- **`fcntl()` only supports `F_GETFL` and `F_SETFL`.** There's no close-on-exec (`F_GETFD`).
- **UDP `recvfrom()` fails with `EMSGSIZE` (122) unless the buffer is large,** whatever the datagram's size. 8192 bytes
  works and 1512 doesn't.
- **`TCP_NODELAY` gives `ENOPROTOOPT`** (harmless). `connect()` returning `EINPROGRESS` is normal.

## Controllers and GamePad peripherals

- **Pro and Classic Controllers come through KPAD,** with Pro Controller support enabled
  ([`531cd62`](https://github.com/michyprima/Maelle/commit/531cd62)).
- **`VPADInit` is deprecated and does nothing** on current firmware ([`2d38b57`](https://github.com/michyprima/Maelle/commit/2d38b57)).
- **`OSEnableHomeButtonMenu(FALSE)` lets an app use the HOME button itself.** Turn the system's menu back on only once
  the button is released, or the same press opens both
  ([`98c3f63`](https://github.com/michyprima/Maelle/commit/98c3f63)).
- **Read the controllers just before emulating a frame,** not after drawing one. In Pokémon Black 2 that cut the time
  from a press to the frame's display from 75.7 to 66.7 ms on average, and the read costs about 0.02 ms
  ([`6f4b56d`](https://github.com/michyprima/Maelle/commit/6f4b56d)). When you read faster than the GamePad sends,
  `VPADRead` reports `VPAD_READ_NO_SAMPLES`. Keep the last state then.
- **The GamePad camera** opens with `CAMInit` at 15 fps and gives NV12 frames ([`9746603`](https://github.com/michyprima/Maelle/commit/9746603)).
- **Headphones in the GamePad's jack** show in `VPADStatus.usingHeadphones` ([`a4b729d`](https://github.com/michyprima/Maelle/commit/a4b729d)).
- **The GamePad's IR port only speaks IrDA with its own framing** (0xA5 header, session ID, CRC8, handshake; see wut's
  `libirc`). A real DS searching for a partner in Pokémon Black/White, held at the GamePad for about 80 s at 115200 baud
  in both ANY and WAIT modes, gave no data. ANY mode reports "connected" at once with no partner. Polls with no data
  return 0 but leave the buffer unwritten. Other bit rates weren't tried, and the receiver wasn't checked against a known
  sender, so this doesn't rule IR out completely. It does mean the GamePad can't simply stand in for a DS's IR.
