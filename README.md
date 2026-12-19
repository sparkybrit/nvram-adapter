# nvram-adapter

A battery-backed 1M × 8 SRAM board for a breadboard, in the place of the
[ROM/RAM breadboard adapter](https://github.com/sparkybrit/rom-ram-breadboard-adapter) when it carries a
Dallas DS1250AB NVRAM, which is no longer made.

- **U1**: Lyontek LY62W10248ML-55LLI, 1M × 8 SRAM in TSOP-II-44, the chip used on the
  [SRAM breadboard adapter](https://github.com/sparkybrit/sram-breadboard-adapter).
- **U2**: Maxim MAX6365PKA46+T: switches the SRAM to the coin cell when +5 V fails, and blocks chip enable below
  4.63 V, matching the DS1250AB's 4.62 V write protection.
- **BT1**: CR2032 in an MPD BU2032SM-BT-GTR holder.
- **J1, J2**: the ROM/RAM adapter's two 20-pin headers, in the same places and with the same pinout except for
  four pins: J1.20 carries A19 (not +5 V), J2.12 carries U2's open-drain `/RESET`, J2.15 carries the cell (through 1 kΩ, for
  an RTC's VBAT) and J2.18 is a +5 V input. Every pin is named on the silkscreen.
- **J3**: a screw terminal for +5 V, for when it doesn't come from the breadboard on J2.18.
- **SW1**: a manual reset button on U2's `/MR`.
- **D1**: a power LED.

It is also the prototype for the NVRAM and reset circuit of the Sparky1 backplane's NVRAM card.

KiCad 10, four layers. Built for [Sparky1](https://github.com/sparkybrit/sparky1), a 68030 breadboard computer.

**Status:** schematic done, board placed and routed (by Freerouting), not yet ordered.

## Bill of materials

| Ref | Qty | Part | Package |
| --- | --- | --- | --- |
| U1 | 1 | Lyontek LY62W10248ML-55LLI, 1M × 8 SRAM | TSOP-II-44 (400 mil) |
| U2 | 1 | Maxim MAX6365PKA46+T, supervisor with battery switchover | SOT-23-8 |
| C1 | 1 | 100 nF, X7R, 16 V or more | 0603 |
| C2, C3 | 2 | 10 µF, X5R/X7R, 16 V preferred | 0805 |
| C4, C5 | 2 | 100 nF, X7R, 16 V or more (bottom side, under U1) | 0402 |
| R1 | 1 | 100 kΩ, 5% | 0603 |
| R2, R3 | 2 | 1 kΩ, 5% | 0603 |
| D1 | 1 | LED, green | 0603 |
| SW1 | 1 | C&K PTS810 tactile switch | SMD, 4.2 × 3.2 mm |
| BT1 | 1 | MPD BU2032SM-BT-GTR coin cell holder | SMD |
| — | 1 | CR2032 lithium cell | |
| J1, J2 | 2 | Pin header, 1×20 | 2.54 mm, vertical |
| J3 | 1 | Phoenix Contact MKDS 1,5/2-5.08 screw terminal | 2-pole, 5.08 mm |

Notes:

- **C2** (+5 V bulk) and **C3** (on the SRAM's backed-up supply, U2's OUT) are margin, not essential. A 1 µF
  ceramic will do for C3. So will a 10 µF tantalum in 1206 or 1210, which bridges the 0805 pads; mind the polarity,
  since the silkscreen has no + mark. The + pad of C2 is the end towards J2, and the + pad of C3 is the end away
  from R3.
- The SL grade of the LY62W10248 drops into U1's place and gives the cell a longer life.
