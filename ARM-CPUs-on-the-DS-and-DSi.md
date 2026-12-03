# ARM CPUs on the DS and DSi

How the ARM946E-S (ARM9) and ARM7TDMI (ARM7) in a DS and DSi behave in cases the ARM manuals leave as
"unpredictable", and how fast they really run. See [Hardware notes](Hardware-Notes) for what **Measured**,
**Software** and **Unverified** mean.

## Instruction edge cases

**Measured** with `tests/hardware`'s instruction ROM (`maelle-test.nds`), on a DS for both CPUs and later on a DSi in
DSi mode. Unless noted, the ARM9 and ARM7 agree.

### Status registers

- **`MSR` in User mode** only writes the condition flags. The I, F and T bits stay as they were on both CPUs
  ([`9c21289`](https://github.com/michyprima/Maelle/commit/9c21289)).
- **Reserved CPSR and SPSR bits aren't stored.** Writing all ones reads back without them. The ARM7 also has no Q flag,
  so `000000DF` is what's left there ([`01f69a8`](https://github.com/michyprima/Maelle/commit/01f69a8)).
- **`MSR` forces mode bit 4** for the CPSR and the SPSR: 00 becomes 10, 01 becomes 11, 02 becomes 12, 03 becomes 13,
  07 becomes 17, 0B becomes 1B and 0F becomes 1F. Modes 14, 18 and 1E read back as written. MSR to mode 00 reads
  back as User (`D0`) ([`f4c72f1`](https://github.com/michyprima/Maelle/commit/f4c72f1),
  [`ca8495c`](https://github.com/michyprima/Maelle/commit/ca8495c)).
- **`MSR` setting T in System mode:** the ARM7 really switches to THUMB and runs it, in both the immediate and
  register forms. The ARM9 takes an undefined instruction exception for the immediate form. The register form crashed
  and restarted the ROM, so we never got a clean result for it. In User mode neither CPU can set T.
- **The SPSR in modes that don't have one** (User and System) ([`b6aea9c`](https://github.com/michyprima/Maelle/commit/b6aea9c)):
  - Writes are ignored on both CPUs.
  - On the ARM7, `MRS` of the SPSR reads the CPSR. `MOVS`/`ANDS` to the PC keep the flags (`900000DF`).
  - On the ARM9 in System mode, `MRS` of the SPSR reads a top byte of 0 plus the CPSR's low byte. `MOVS` to the PC
    clears the flags.
  - On the ARM9 in User mode we found no simple rule. `MRS` read `60000010`, and `MOVS` after setting flags 9 gave
    flags 6. This is the one ARM9 test that still differs.

### Loads and stores

- **`STM` with the PC in the list stores the instruction's address + 12**, on both CPUs, as `STR` does
  ([`cd45824`](https://github.com/michyprima/Maelle/commit/cd45824)).
- **`STRD` with writeback, where the base is one of the two stored registers,** stores the base from before the
  writeback ([`8cc6ed6`](https://github.com/michyprima/Maelle/commit/8cc6ed6)).
- **`LDM^` that loads the PC takes the THUMB state only from the SPSR.** Bit 0 of the loaded value doesn't switch
  to THUMB. With no SPSR, the CPU stays in its current state ([`4a87391`](https://github.com/michyprima/Maelle/commit/4a87391)).
- **`LDM^` that loads the PC with bit 1 set hangs a real ARM7.**
- **`LDM^` of the User SP, with SP read right after it,** gives a mix of the old and new values, and it changed between
  builds of the test (`03020010`, `03020110`). This is the documented hazard, so it's not something to emulate.
- **`LDRT` and `STRT`** load or store and write back like post-indexed transfers. Maelle doesn't emulate their User-mode
  permission check, since nothing here has protection faults ([`c4ceab2`](https://github.com/michyprima/Maelle/commit/c4ceab2)).
- **Byte writes from the ARM9 to palette RAM are ignored**
  ([`9a87d57`](https://github.com/michyprima/Maelle/commit/9a87d57)).
- Misaligned accesses, a base in the register list, and writeback forms of `LDM`/`STM` all matched what NooDS already did.
- An ALU instruction with S that writes the PC restores the SPSR in all 12 tested forms.

### Coprocessors

From a DSi run ([`0fcb815`](https://github.com/michyprima/Maelle/commit/0fcb815)):

- **The ARM7 has no coprocessors.** Every `MRC` and `MCR` on it takes the undefined instruction exception, CP15 included.
- **On the ARM9, coprocessor 0 is undefined too.** Only CP15 answers.
- **`MRC p15` with the PC as the destination** sets N, Z, C and V from the value's top four bits and leaves the PC
  alone, as ARMv5 says.

### Multiply timing

**Measured** on a DSi in DSi mode with the speed ROM's multiply loop ([`51b9ecd`](https://github.com/michyprima/Maelle/commit/51b9ecd)).
It used six multipliers per instruction, and all 24 results match Maelle now.

| Instruction | Finishes early (m = 1 to 3) when Rs's top bytes are |
|---|---|
| ARM7 `MUL`, `MLA`, `SMULL`, `SMLAL` | all zeros or all ones |
| ARM7 `UMULL`, `UMLAL` | all zeros only. `FFFFFFF0` and `FFFFF000` take the full m = 4 |

This matches the ARM7TDMI manual. NooDS used the signed rule for the unsigned long multiplies.

### Writing tests that use exceptions

- **The ARM9 BIOS turns the protection unit off before calling the exception hook.** With libnds's data cache on, the
  handler reads stale memory, so hardware tests must turn the caches off around each test
  ([`105db7d`](https://github.com/michyprima/Maelle/commit/105db7d)).
- **The return address a caught exception records is inside the BIOS's handler,** not at the faulting instruction. It
  differs between the DS and DSi BIOSes, so expected results have to be made for the mode the ROM will run in.
- **libnds's sound needs the ARM7's mic server.** Any ARM9 that links libnds's sound functions runs `soundInit()` and
  `micInit()` before `main()`. `micInit()` waits for the ARM7's mic server, so an ARM7 that only calls
  `soundStartServer()` leaves the ARM9 stuck with white screens on real hardware too
  ([`bcf4c1f`](https://github.com/michyprima/Maelle/commit/bcf4c1f)).
- **calico's touchscreen controller calls fail without the SPI lock.** `cdcReadReg`/`cdcWriteReg` return `FF` and do
  nothing unless the caller holds `spiLock()`.

## How fast the CPUs run

**Measured** on a DSi in DSi mode with `maelle-speed.nds` ([`7cc8d32`](https://github.com/michyprima/Maelle/commit/7cc8d32)).
Ticks are timer ticks at 33.513982 MHz. Results are in `tests/hardware/speed-realdsi.bin` and
`speed-realdsi-multiply.bin`.

| What | Cost |
|---|---|
| ARM9 clock | 134 MHz |
| ARM9 code or data line not in the cache | about 22 ticks (0.66 µs) |
| ARM9 uncached write | 4 to 8 ticks |
| ARM9 with the code cache off | 9 ticks per instruction fetch |
| ARM7 `subs`/`bne` loop in ARM7 WRAM, the DSi's new WRAM, or its BIOS | 4 cycles a turn (no wait states) |
| Same, with a word read or write | 3 cycles more |
| Same loop in main RAM | 15 cycles a turn, 40 with a read |

- **The ARM9 caches replace a set's lines in turn, even while other lines in the set are free.** A test that touches
  more lines than the cache has sets pushes out its own lines. That's why the first run's "cached" times were as slow
  as its misses. (The ARM946E-S can do random or round-robin replacement. This is what you get under libnds's CP15
  setup.)
- **The ARM7 runs at full speed outside main RAM,** including its BIOS. Emulators that count every ARM7 cycle as two,
  to stand in for wait states, make BIOS delay loops and WRAM code twice as slow as on hardware.
- **This is true in DS mode too.** Maelle first ran the ARM7 at full speed in WRAM only for DSi software, and Fossil
  Fighters Champions froze in DS mode. See [Games that depend on hardware details](Games-and-Hardware-Details)
  ([`88ae7d5`](https://github.com/michyprima/Maelle/commit/88ae7d5)).
- **The ARM9 runs a cached `subs`/`bne` loop in 1 tick a turn at 134 MHz.** That makes 2 at the DS's 67 MHz (worked out,
  not measured on a DS). NooDS counts 4, which stands in for the waits it doesn't charge loads and stores, so code with
  few of those runs slower than on hardware ([`d094c6b`](https://github.com/michyprima/Maelle/commit/d094c6b)).
- **ITCM code never waits.** The ARM9's instruction TCM is outside the caches and has no fetch cost.

### What these timings decide

These aren't only about accuracy. Real software has races between the two CPUs that only come out right with the
hardware's speeds:

- **DSi Sound** blocks on a command to the ARM7 during startup. If the next worker thread on the ARM9 sends its own
  command before the ARM7 answers, three worker threads are left off their queue for good and the app stays on a white
  screen. On a DSi, the ARM9 is slower here because it fetches code its cache doesn't hold, and the ARM7 is faster
  outside main RAM ([`b063825`](https://github.com/michyprima/Maelle/commit/b063825)).
- **Flipnote Studio** hangs on exit when the ARM7's BIOS runs at half speed. See [DSi system software](DSi-System-Software)
  ([`4dabf21`](https://github.com/michyprima/Maelle/commit/4dabf21)).
- **Tokyo Beat Down** flashes black in cutscenes when the DS's ARM9 fetches code for free. The DS's ARM9 has the same
  code cache as the DSi's, and the cost matters in DS mode too. See [Games that depend on hardware details](Games-and-Hardware-Details)
  ([`fa8b161`](https://github.com/michyprima/Maelle/commit/fa8b161)).
- **KORG M01** loses sprites every other frame unless its ITCM code runs at full speed
  ([`9faa6d2`](https://github.com/michyprima/Maelle/commit/9faa6d2)).
- **Fossil Fighters Champions** freezes on its microphone screens when the ARM7's WRAM code runs at half speed
  ([`88ae7d5`](https://github.com/michyprima/Maelle/commit/88ae7d5)).
- **Phantom Hourglass** reads the SDK's V-blank count about 850 cycles after V-blank, and the ARM7 adds to it about 500
  cycles after. An emulator that lets the ARM9 run 1,024 cycles ahead of the ARM7 makes it skip updates
  ([`5cb5182`](https://github.com/michyprima/Maelle/commit/5cb5182)).

Making only one CPU's timing more accurate can break things. A cache cost for the ARM9 with the ARM7 still at half speed
broke the DSi menu's boot ("An error has occurred"). The two changes have to go together.

### The DSi's clock switch

- **`SCFG_CLK` bit 0 picks the ARM9's clock:** 67 MHz when clear, 133 MHz when set. The DSi's launcher clears it when it
  starts a DS card, and the firmware briefly clears it during boot. Running DS titles at 133 MHz makes them run up
  to twice as fast as on a DSi ([`17d62a3`](https://github.com/michyprima/Maelle/commit/17d62a3)).
- At 133 MHz, games reach their idle thread between interrupts more often. Each extra wake is an IRQ, a thread switch
  and back to idle. With the Nitro SDK's thread switch (`CP_SaveContext`/`CP_RestoreContext`), that's 32 accesses to
  the math registers at 0x4000280-0x40002BC per wake. In Pokémon Black 2's town flyby that's about 3 times as many wakes
  as at 67 MHz. Interrupts taken stay the same. This matters if your emulator's I/O path is slow
  ([`460324f`](https://github.com/michyprima/Maelle/commit/460324f)).
