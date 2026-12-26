# nvram-adapter

A small KiCad 10 board that puts a battery-backed 1M × 8 SRAM on a breadboard, **in the place and with nearly the
pinout of the ROM/RAM breadboard adapter** (`../rom-ram-breadboard-adapter`,
[GitHub](https://github.com/sparkybrit/rom-ram-breadboard-adapter)) as it is used in Sparky1: there, the adapter
carries a Dallas DS1250AB-70 NVSRAM, a 512K × 8 SRAM with its lithium cell and power-fail control bonded into
one DIP-32 package. The DS1250 is no longer made, so this board builds the same thing from parts that are:

- the SRAM used on the sister SRAM board,
- a supervisor chip that does the DS1250's power-fail switching and write protection,
- a CR2032 in a holder.

Built for Sparky1 (`../sparky1`, [GitHub](https://github.com/sparkybrit/sparky1)), the MC68030 breadboard
computer, where the NVRAM holds the boot image at `0x01000000` and is written in-circuit by `../nvram-programmer`.
Sparky1's `CLAUDE.md` describes how the NVRAM is used.

It is also **the prototype for the NVRAM and reset circuit of `../sparky1-backplane`'s NVRAM card**: U2's `/RESET`
goes off the board on J2.12, SW1 is a manual reset, and the whole 1 MB is addressed from the bus (A19 on J1.20),
so all of it is proven here first (2026-11-25).

**It is no longer a drop-in for Sparky1 as wired** (see [The interface](#the-interface-the-rom-ram-adapters-pins-with-four-changes)):
J1.20 is A19, not +5 V, so +5 V must come in on J2.18 or J3, and the breadboard row at J1.20 must be rewired first.

**Rev A is fitted to Sparky1 and works (2026-12-19)**: see [Fitted to Sparky1 and tested](#fitted-to-sparky1-and-tested-2026-12-19).

Public repo: <https://github.com/sparkybrit/nvram-adapter>. Started 2026-11-24.

## Parts

| Ref | Part | Notes |
|---|---|---|
| U1 | Lyontek **LY62W10248ML-55LLI**, 1M × 8 SRAM, TSOP-II-44 | As on `../sram-breadboard-adapter` (8 of them there, proven over 127 h of testing). 55 ns, 2.7–5.5 V, data retention down to 1.5 V. Symbol and footprint copied from that repo. |
| U2 | Maxim **MAX6365PKA46+T**, SOT23-8 | Supervisor with battery switchover and chip-enable gating. `46` = 4.50/4.63/4.75 V threshold; `P` = open-drain active-low `/RESET`; MAX6365 = the manual-reset variant. Bought from DigiKey, November 2026. |
| BT1 | MPD **BU2032SM-BT-GTR** SMD CR2032 holder | Bought from DigiKey, November 2026. KiCad has no footprint for it, so `lib/nvram-adapter.pretty` has one drawn from MPD's drawing (rev G). |
| J1, J2 | 1×20 2.54 mm headers | The ROM/RAM adapter's interface, with four pins changed. See below. |
| J3 | Phoenix MKDS 1,5/2-5.08 screw terminal | A +5 V input, alongside J2.18 (either will do). Pin 1 (upper) +5 V, pin 2 (lower) GND, labelled `+5V` and `GND` on the silkscreen above and below it. Wire entry faces the left board edge. |
| SW1 | C&K **PTS810** SMD tactile switch (KiCad `Button_Switch_SMD:SW_SPST_PTS810`), 4.2 × 3.2 mm | Manual reset: pulls U2's `/MR` to GND. Labelled `RST` on the silkscreen. In stock: a PTS810-style switch, checked against the footprint on 2026-12-09 (2.15 mm leg pitch; the legs along each long side are joined, as the footprint numbers them). |
| D1, R2 | Green LED, 0603; 1 kΩ, 0603 | Power LED on +5 V (about 3 mA), labelled `PWR`. On +5 V, not VRAM, so it never draws on the cell. |
| R3 | 1 kΩ, 0603 | Feeds the cell to J2.15 (`VBAT_EXT`) for an RTC. See [VBAT on J2.15](#vbat-on-j215). |
| C1–C5, R1 | 0603/0805 on top, 0402 on the bottom | See [Power](#power). |

Datasheets are in the private `../datasheets` repo ([GitHub](https://github.com/sparkybrit/datasheets)), each as the
PDF plus a Markdown transcription — read the `.md`:

- `Lyontek LY62W10248/`
- `Maxim MAX6365/` (19-1658 Rev 5, 10/11)
- `MPD BU2032SM-BT/` (drawing BU2032SM-BT-GTR rev G, 08/18/23)
- `Dallas DS1250AB/`, the part this board replaces

## The interface: the ROM/RAM adapter's pins, with four changes

J1 and J2 are at the ROM/RAM adapter's exact pad positions (J1 pin 1 at (170.175, 49.53) mm, J2 pin 1 at
(170.175, 67.31), both running to pin 20 at x = 121.915). The board is the adapter's 20.65 mm high, with the same right-hand edge,
but shortened at the left to 99.735 mm (2026-11-25). The
nets match its interface file `module/interfaces/ROM_RAM_ADAPTER.json` except on four pins, changed on 2026-11-25
(bold):

| | Pins |
|---|---|
| J1 | 1–19 `A0`–`A18`; **20 `A19`** (the adapter's `+5V`) |
| J2 | 1, 2 `GND`; 3–10 `D0`–`D7`; 11 `GND`; **12 `/RESET`** (the adapter's `/RAMCE`); 13 `/ROMCE`; 14 `GND`; **15 `VBAT_EXT`** (`/RAMOE`); 16 `/ROMOE`; 17 `GND`; **18 `+5V`** (`/RAMWE`); 19 `/ROMWE`; 20 `GND` |

**The pins carry what their names say.** The ROM/RAM adapter's U1 socket is drawn for an SST39SF040, which
differs from the DS1250 on pins 3, 29 and 31, so Sparky1's fitted v1 adapter is bodged so that J1.15 carries A14,
J1.16 A15 and J2.19 `ROMWE` the DS1250's `/WE` (Sparky1's `CLAUDE.md`, Hardware table). This board needs no bodge:
J1.15 is A14, J1.16 is A15 and J2.19 is `/WE`, exactly as the breadboard wiring already expects.

Only the ROM strobes are used, because in Sparky1 the DS1250 sits in the adapter's U1, the ROM socket, where
`/ROMCE` carries the boot ROM's chip select (`/ROMCS`, `0x01000000`) and `/ROMWE` carries CPU R/W. The RAM
strobes (the ROM/RAM adapter's empty U2 socket) are unconnected on Sparky1 (its `schematic/WIRING.md` lists J2.12,
J2.15 and J2.18 as "U2 is empty"), so this board reuses them: **J2.12 carries `/RESET`**, **J2.18 is a +5 V input**
and **J2.15 carries the cell, through R3**. Nothing on Sparky1's breadboard reaches J2.12 until a wire is added from it to the
68030's `/RESET`, nor J2.18 until a wire brings it +5 V.

**+5 V can come from the breadboard on J2.18 or from the screw terminal J3**; they are the same net, so the board
can be powered either way without wiring J3 (2026-11-25). J2.18 sits between `/WE` (J2.19) and `GND` (J2.17).
The board draws at most about 65 mA (SRAM 60 mA, LED 3 mA, U2), well within one header pin and breadboard contact.

**J1.20 is SRAM A19**, so the whole 1 MB is addressed from the bus (the solder jumper that used to pick a 512K half
is gone). **Before fitting this board to Sparky1, rewire the breadboard row at J1.20**: today it is +5 V. Left as
it is, it selects the upper half; worse, with neither J2.18 nor J3 wired the board is unpowered while +5 V sits on an SRAM input,
which back-powers VRAM through the SRAM's input clamp and can push current towards the cell. Wire J1.20's row to
the CPU's A19 (or to GND for the lower half) and +5 V to J2.18's row (or J3). Whether Sparky1's `/ROMCS` decode covers a full 1 MB
is Sparky1's business: with a 512 KB window A19 just picks the half.

### VBAT on J2.15

**J2.15 carries the cell's voltage for an RTC's VBAT pin** (2026-12-07), through R3 (1 kΩ) from BT1+, as net
`VBAT_EXT`; it is labelled `VBAT` on the silkscreen. It is the cell itself, not VRAM, which sits at +5 V whenever the
board is powered and would exceed an RTC's VBAT rating (3.5 V on a DS1307). R3 is there because J2.15 sits next to
a GND pin on a breadboard: it limits a short to about 3 mA instead of draining the cell (and the SRAM's contents),
and limits any current an RTC pushes back into a cell that must never be charged. An RTC's backup draw of about
1 µA drops 1 mV across it. **Never enable an RTC's trickle charger** (DS1339, DS3231 family) on this pin.

## How it works

```
J3 +5V ──► U2 VCC        OUT ──► VRAM ──► U1 VCC, CE2, C3–C5
CR2032 ──► U2 BATT
/ROMCE ──► U2 /CE_IN  /CE_OUT ──► U1 /CE      /ROMOE ──► U1 /OE      /ROMWE ──► U1 /WE
```

- **Normal operation** (+5 V above the threshold): U2 connects VCC to OUT (3.1 Ω, up to 150 mA; the SRAM takes
  60 mA at most) and passes `/ROMCE` through a transmission gate to the SRAM's `/CE` in 1.5–7 ns.
- **Power failing** (+5 V below 4.50–4.75 V, typ 4.63): `/RESET` asserts and the chip-enable gate opens: `/CE_RAM`
  is pulled up to OUT, so the SRAM ignores the bus. If a cycle is in progress, `/CE_OUT` is held low for 12 µs
  first so it can finish. This is the DS1250AB's write protection (its V<sub>TP</sub> is 4.50/4.62/4.75 V, the
  same window).
- **Backup**: once VCC has also fallen below VBAT, OUT switches to the cell. `/CE_RAM` sits at OUT, which meets
  the SRAM's data-retention condition (`CE# ≥ VCC − 0.2 V`).
- **Power-up**: the reverse, with `/RESET` (and so the gate) held for 150–280 ms after VCC passes the threshold.
  **U2 never starts from the battery alone**: a new board must see +5 V once before it will back anything up.

**CE2 is tied to VRAM**, so `/CE_RAM` alone selects the chip. **A19** comes from J1.20.

**Reset.** SW1 pulls `/MR` low (internal 20 kΩ pull-up, debounced inside U2, so no capacitor). `/RESET` then
asserts while it is held and for 150–280 ms after release, and goes off the board on **J2.12**.
`/RESET` is open-drain, so it wire-ORs with the 68030's own `/RESET` (which the CPU drives during a `RESET`
instruction) and with the backplane's 74LS07. R1 (100 kΩ) pulls it up to **+5 V, not VRAM**, which keeps it from
drawing on the cell; the system's own, stronger pull-up does the real work. Two consequences:

- **A manual reset also write-protects the SRAM**: `/MR` asserts reset inside U2, which opens the chip-enable gate,
  so the SRAM ignores the bus for as long as `/RESET` is low. The CPU is held in reset over the same time.
- **Sink current.** The MAX6365 specifies `/RESET`'s V<sub>OL</sub> (0.3 V max) only up to 1.6 mA, that is a pull-up
  of 3.3 kΩ or more to 5 V. The backplane's 4k7 (1.1 mA) is within it; the 1 kΩ the breadboard needed (5 mA) is
  not, and V<sub>OL</sub> there is unspecified. If the bus keeps 1 kΩ, buffer `/RESET` through an open-drain gate
  (a 74LVC1G07, or the backplane's 74LS07), or check V<sub>OL</sub> on the scope against the 68030's V<sub>IL</sub>.

Timing is better than what it replaces: the SRAM is 55 ns plus at most 7 ns in the gate, against the
DS1250AB-70's 70 ns.

### Battery life

Backup current is the SRAM's data-retention current plus U2's: the LLI grade's `IDR` is 4 µA typical, 50 µA
max over temperature (at 25 °C much less than the max), and U2's `IBACK` under 1 µA typical, 3 µA max. A CR2032
holds about 220 mAh, so roughly **five years at typical currents and six months at the worst-case figures**. The
DS1250 promises ten years. If that matters, the SL grade of the LY62W10248 (3 µA typ, 10 µA max at 25 °C) is the
part to buy; it is a drop-in. The power LED is on +5 V and costs the cell nothing. An RTC on J2.15 adds its
backup current (typically 0.5–1 µA), taking perhaps 10–20% off those figures.

The cell can be changed with +5 V applied without losing data (U2 does not switch while VCC is above the threshold).

## Power

- **+5V** comes in on J2.18 or J3, and reaches U2's VCC, C1, C2, R1 and R2/D1; it is routed as tracks.
- **VRAM** (U2's OUT) is the whole of **In2.Cu**. U1's two VCC pins, CE2, U2's OUT and C3–C5 reach it by
  via, each pad with its own via within about 1.5 mm.
- **GND** is the whole of **In1.Cu**, plus fills on F.Cu and B.Cu.

**Decoupling follows the SRAM board's lesson.** On `../sram-breadboard-adapter` the 100 nF capacitors sat off the
end of each package; that gave an occasional single-bit read error until 0402s were hand-soldered across each
chip's supply pins (Sparky1's "Improve decoupling capacitor placement"). So here C4 and C5 (100 nF 0402) are on
the **bottom side, directly under U1's two VCC/VSS pairs** (pins 11/12 and 33/34), C3 (10 µF) is at U2's OUT, C1
(100 nF) at U2's VCC and C2 (10 µF) is +5 V bulk.

**Under the cell holder.** The holder has a plastic floor between the cell and the board, and MPD's drawing asks for
no keep-out (it marks the centre as an optional area for adhesive), so copper may run under BT1. The 20.6 mm
no-copper circle that used to be there was removed on 2026-11-25. One rule area remains, `BT1 spring finger`
(about 8.5 × 7 mm, from 4.5 mm right of BT1's centre to pad 2): it keeps tracks and vias, but not the GND fill,
out from under the holder's negative spring, which sits over a window in the floor and can be pushed down onto
the board by the cell.

## The board

- **Outline:** 99.735 × 20.65 mm, x 72.35–172.085, y 48.082–68.732. The ROM/RAM adapter's outline (which starts at
  x 63.525) with its left end cut back as far as the parts allow, so it still drops into the same place on the
  breadboard and takes 8.8 mm less of it.
- **Four layers:** F.Cu signals + GND fill, In1.Cu GND plane, In2.Cu VRAM plane, B.Cu signals + GND fill.
- **Rules:** 0.2 mm tracks and 0.15 mm clearance by default (0.5 mm for the Power netclass: `+5V`, `GND`, `/VRAM`,
  `/VBAT`), 0.6/0.3 mm vias, 0.3 mm copper to edge.
- **Placement**, left to right, packed courtyard to courtyard (about 0.1 mm gaps): J3 at the left edge; BT1
  (+ on the left, at (99.70, 58.407)); SW1 at BT1's right-hand end (118.04, 58.42), its courtyard ending just
  short of the headers' pin 20, which puts the reset button nearer the middle of the board and close to U2
  (moved there on 2026-12-07; SW1 used to sit between J3 and BT1); then, between the header rows, C2, R1, U2
  with C1 and C3, R3 (between C3 and U1, above J2.15), U1 (pin 1 bottom left, pins 1–22 facing J2), R2 and D1.
  U1 fits between the rows with 1.7 mm to spare on each side.
- **Silkscreen title**: `NVRAM adapter  rev A` and the repo URL (on two lines) are on the top, at the right-hand
  end above and below R2/D1, the only free space there; the bottom silkscreen is blank.

### Status

**The board is routed** (re-routed 2026-12-07 after moving BT1 and SW1), by Freerouting from scratch: 0
unconnected items and no clearance errors, 50 vias, none in a pad.
Signals are on F.Cu and B.Cu only; In1.Cu (GND) and In2.Cu (VRAM) are unbroken planes, reached by vias. Power
nets are 0.5 mm, necked to 0.3–0.375 mm at U1's and U2's pins. Partial hand routing from 2026-11-29 (commit
`b569bfb`) was discarded in favour of it. Reviewed by eye in KiCad on 2026-12-09; two jogs in A0 (at J1.1 and U1 pin 5) were straightened by hand.

### Routing with Freerouting

**Use `kicad-tools/tools/route.py`** (since 2026-12-26; `lib/kicad-tools` once the submodule is moved up to a
commit that has it, `../kicad-tools` until then). It does the whole round trip on a copy and replaces the
project's board only if `pcb_check.py` passes (below):

```sh
uv run --no-project python -I ../kicad-tools/tools/route.py -C . --from-scratch            # route, check, leave the project alone
uv run --no-project python -I ../kicad-tools/tools/route.py -C . --ses WORK/out.ses --install   # install that result
```

Without `--from-scratch` it keeps the tracks there are and routes only what is unrouted. `route.toml` holds this
board's settings: `In1.Cu` and `In2.Cu` are planes, every via 0.6/0.3 mm. A from-scratch run takes under a
minute, and **its result is not always clean**: on 2026-12-26 three such runs each left two `starved_thermal`
errors at J2's GND pins (11 and 17), and the tool refused to install them. Look the result over in KiCad as well;
the check does not judge how the routing looks.

Freerouting 2.6.0 is at `~/Applications/freerouting-2.6.0.jar`, with OpenJDK 25 (installed 2026-12-06). What the
tool does, and why, from doing it by hand in December:

1. It copies the whole project, so the `.kicad_pro` is beside the board under the same name, and exports the DSN
   with `pcbnew.ExportSpecctraDSN`. Without the project file pcbnew uses default rules (0.2 mm clearance, no
   Power class), and saving a board writes a default `.kicad_pro` that then fails DRC with false clearance
   errors: the tool puts the real one back after every pcbnew step.
2. It edits the DSN:
   - deletes the `(plane GND (polygon F.Cu …))` and `B.Cu` entries: the outer GND fills are pours, not planes,
     and as planes they block those layers;
   - sets `In1.Cu` and `In2.Cu` to `(type power)`, or Freerouting routes signals through the planes;
   - checks there is a `Power` class (`+5V GND /VRAM /VBAT`, width 500);
   - with `--from-scratch`, empties `(wiring …)` (it otherwise keeps fragments of old tracks, which dangle).
3. It runs Freerouting headless, outside VS Code's snap environment (which breaks Java's GTK loading), with its
   analytics switched off.
4. It imports the session with `pcbnew.ImportSpecctraSES` (which replaces unlocked tracks and vias) and sets
   every via back to 0.6/0.3 mm: the import gives Power-net vias the netclass's 0.8/0.4 mm and leaves the others'
   drill unset.
5. `pcb_check.py` refills the zones, runs ERC and DRC, and looks for vias on SMD pads.

## Checks

```sh
uv run --no-project python -I ../kicad-tools/tools/pcb_check.py -C .     # exit 0 pass, 1 fail, 2 could not run
```

`pcb_check.py` copies the project and, on the copy, runs ERC and then DRC with the zones refilled, schematic
parity and every severity, and compares what it finds with **`pcb-baseline.json`**, the six warnings below
(approved by Graeme, 2026-12-26). Anything else fails it: a new violation, an unconnected item, a parity issue,
a via on an SMD pad, or a track stored on a net other than the one its copper is on. It never writes to the
project. The commands underneath, for a look by hand (they exit 0 whatever they find unless given
`--exit-code-violations`):

```sh
kicad-cli sch erc nvram-adapter.kicad_sch
kicad-cli pcb drc --schematic-parity --severity-all --refill-zones nvram-adapter.kicad_pcb
```

Expected DRC warnings: silkscreen clipped by the board edge at J1's and J2's references (the headers' pads sit 0.6 mm from the edge,
as on the ROM/RAM adapter) and at J3's outline, U1's own pin-1 marker text overlapping itself, two `lib_footprint_mismatch` for J1 and
J2 (their silkscreen outlines, and J2's pin-1 corner, were deleted on this board to make room for the pin names).
Anything else is new.

**Silkscreen text** (2026-12-09) is KiCad's stroke font, as on `../sram-breadboard-adapter`, with every stroke
**at least 0.15 mm**: JLCPCB, PCBWay and OSH Park quote 0.15 mm minimum line width and 0.8 mm minimum height
(`../atf1504as-breadboard-adapter`'s notes), and thinner text may be thinned or dropped. Part references are
1.0 mm with 0.15 mm strokes, as on the SRAM board; the title and URL are 0.8 mm bold (0.16 mm), close to the SRAM
board's 0.762 mm bold title block. The pin names stay 0.8 mm: the SRAM board's 1.524 mm only fits on 2.54 mm
pitch running vertically, and a mix of vertical 1.524 mm and horizontal 0.8 mm names was tried on 2026-12-09 and
rejected as a mess.

**Pin names on the silkscreen**: every header pin is named in 0.8 mm text (0.15 mm strokes) in the 1.7 mm between the header pads and
U1's pads, as the ROM/RAM adapter does. The strobes are shortened to `~{CE}`, `~{OE}`, `~{WE}` and `~{RST}` (J2.12)
to fit 2.54 mm. Mock-ups for checking by eye: `kicad-cli pcb export pdf --mode-single --layers
F.Cu,F.SilkS,Edge.Cuts --scale 2.5 -o prints/nvram-adapter-mockup.pdf nvram-adapter.kicad_pcb`, and the same with
`B.Cu,B.SilkS,Edge.Cuts --mirror` for the bottom (`prints/` is gitignored).

**Editing the board by script**: `pcbnew`'s `BOARD.Remove()` and `FOOTPRINT.Remove()` segfault in KiCad 10.0.8's
Python module (2026-11-25), so remove items by editing the file through `lib/kicad-tools/tools/sexp.py`, and use
`pcbnew` only to add, move and refill.

Before ordering:

- ~~Look over the routing in KiCad~~: done 2026-12-09 (see [Status](#status)); DRC with **no** unconnected items.
- ~~Re-check the BU2032SM footprint against MPD's drawing and a real holder~~: done 2026-12-09. The pads match the
  drawing (3.20 × 4.20 mm at 29.30 mm centres), and a real holder laid on a 1:1 print sits with both tabs on their
  pads, + on the left and its spring finger over the rule area.
- Check the headers' position against a fitted ROM/RAM adapter or its `.kicad_pcb`: done 2026-12-09 against
  `../rom-ram-breadboard-adapter/flash-breadboard-adaptor.kicad_pcb`, all 40 pads at identical positions.
- Recompare J1/J2 with `ROM_RAM_ADAPTER.json`: load the board with KiCad's `pcbnew` Python module (system
  `python3`), and for each connector in the JSON check each pad's net name (less the leading `/`) against it.
  Expect exactly four differences, the deliberate ones: J1.20 `A19` for `+5V`, J2.12 `~{RESET}` for `~{RAMCE}`,
  J2.15 `VBAT_EXT` for `~{RAMOE}` and J2.18 `+5V` for `~{RAMWE}`. Done 2026-12-09: exactly those four.
- Settle the bus `/RESET` pull-up against U2's 1.6 mA sink (see [Reset](#how-it-works)).

## Files

| Path | What |
|---|---|
| `nvram-adapter.kicad_pro`, `.kicad_sch`, `.kicad_pcb` | The project. One sheet. |
| `lib/nvram-adapter.kicad_sym` | `LY62W10248ML-55LLI` (copied from the SRAM board, footprint and datasheet fields updated) and `MAX6365PKA46` (new). |
| `lib/nvram-adapter.pretty/` | `TSOP-II-44_400MIL_LTK` (copied from the SRAM board) and `BatteryHolder_MPD_BU2032SM-BT_1x2032` (new). |
| `lib/kicad-tools/` | Submodule, [kicad-tools](https://github.com/sparkybrit/kicad-tools): the sister boards use it for their `module/` interface symbols. Its `kisch.py` wrote the first version of this schematic; its `sexp.py` reads and writes KiCad files. |
| `prints/` | Gitignored: 1:1 prints and mock-ups for checking parts and layout by eye. |

The schematic and board were first generated by scripts (2026-11-24) and are now edited in KiCad like any other
project; the KiCad files are the source.

## Fitted to Sparky1 and tested (2026-12-19)

Rev A replaced the ROM/RAM adapter and its DS1250AB on Sparky1's breadboard, in the same rows. Logs, the
DS1250's last image and every read-back are in `../sparky1/tests/output/2026-12-19-nvram-adapter/` (untracked);
Sparky1's schematic draws the board since `../sparky1` `32cea60`, with this repo as a submodule at tag `rev-a`.

**As wired there** (Graeme): J1.20 (A19) to GND, so only the lower 512 KB is used, because the nvram-programmer
drives only A0–A18 and an A19 wired to the CPU would float while it holds the bus; +5 V and GND on J3; J2.18,
J2.12 (`/RESET`) and J2.15 (`VBAT`) unconnected. J2.19 (`/WE`) is the programmer's line with a 10 kΩ pull-up,
split from the CPU's R/W since 2026-11-27; a jumper joins the two for the bare-metal tests.

| Test | Result |
|---|---|
| Program: `nvram_write` of the DS1250's last image, 512 KB (U-Boot) | `Verified.`; U-Boot's banner, then Linux booted from the CompactFlash to its shell prompt |
| Read back with `nvram_read`, board running | identical to the image, all 524,288 bytes |
| Power off for 20 s, then on | booted U-Boot and Linux without reprogramming; read-back identical |
| CPU writes with the jumper off: U-Boot `mw.b` and `mw.l` to `0x01070020` | NVRAM unchanged (a control write to system SRAM took); read-back identical |
| Bare-metal `cpuspace_test`, jumper off | no console output, and not a byte changed: its stack and data are in the NVRAM, so it cannot run |
| The same image after a reset, jumper on | ran and printed PASS; 919 bytes written, all in `0x70008`–`0x7FFFF` (its data and stack), the image intact |
| Restore: `nvram_write` of the U-Boot image, jumper off | `Verified.`, booted to Linux, read-back identical |

So programming, reads at the 68030's 16 MHz bus timing (U-Boot runs from it as an 8-bit port; the DS1250 it
replaced was a 70 ns part), CPU writes through `/WE`, and holding the contents through a short power-down and
power-up all work on rev A.

**The cell holds the contents: an overnight power-off, 2026-12-19/20.** The 20 s power-off above could not show
it, since Sparky1 has about 1000 µF on its 5 V rail, which could keep the SRAM above its 1.5 V retention level
that long; it showed only that U2 write-protected the SRAM through the power-down and power-up. So Graeme left
the board switched off for the night: Sparky1's supply log has the 5 V rail off at 23:27:10 and back at 07:44:41,
**8 h 17 min**, and an `nvram_read` at 07:45 was identical to the reference image, all 524,288 bytes
(`../sparky1/tests/output/2026-12-19-cf-baseline/NOTES.md`, untracked). The console was not looked at after
that power-on.

**Not shown by this:**

- **A power-off of days or longer.**
- **The upper 512 KB**: A19 was low throughout.
- **SW1 and `/RESET`** (J2.12 is unconnected), and J2.15.

## To Do

- **Decide the SRAM grade** (LLI as stocked, or SL for longer battery life), see [Battery life](#battery-life).
- **Finish the bring-up.** Done on Sparky1 on 2026-12-19 (above): D1 lights, an image programmed with
  `nvram_write`, kept over a power cycle and an overnight power-off, and read back with `nvram_read`. Still to measure or try:
  - VRAM ≈ +5 V (at C3) and J2.15 at the cell's voltage with +5 V on; VRAM following VBAT and `/CE_RAM`
    following VRAM (U2 pins 6 and 8) with +5 V off;
  - ~~a long power-off (overnight)~~: done 2026-12-19/20, 8 h 17 min off and the read-back identical (above);
    a power-off of days or longer is still untried;
  - **SW1**: `/RESET` low for 150–280 ms after release, `/CE_RAM` high meanwhile;
  - **the upper 512 KB (A19)**, which needs the nvram-programmer to drive A19: a hardware and firmware change there.
- ~~Rewire Sparky1's breadboard at J1.20~~: done 2026-12-19, J1.20 to GND.
- ~~Update Sparky1's notes~~: done 2026-12-19 (`../sparky1` `32cea60`), with its schematic.

## Things to do for the next revision

Rev A is built (December 2026). These are for rev B:

1. **Show R3's reference on the silkscreen.** On rev A it is hidden, so the resistor beside U1 pin 1 (by the
   `VBAT` pin name) is unmarked. **Already done in the KiCad files** (`296b49c`, 2026-12-17): the label sits above
   R3, horizontal, 1.0 mm with 0.15 mm strokes, and DRC is unchanged.
2. **Buffer `/RESET` so it can drive a real bus, or remove SW1.** U2's open-drain `/RESET` has V<sub>OL</sub>
   specified only up to 1.6 mA (a pull-up of 3.3 kΩ or more to 5 V), and Sparky1's breadboard and a motherboard
   both pull `/RESET` harder than that (Sparky1: 1 kΩ plus the MCP130's internal 5 kΩ, about 6 mA). See
   [Reset](#how-it-works). Either:
   - **add an open-drain buffer** between U2's `/RESET` and J2.12, e.g. a 74LVC1G07 (SOT-23-5 or SC-70) on +5 V,
     with R1 kept as the pull-up on its input; it sinks 24 mA, so any bus pull-up will do; or
   - **remove SW1** (and J2.12's `/RESET`), since without the buffer the button can't usefully reset anything off
     the board: on its own it only write-protects the SRAM while held.
3. **Add a `module/` directory defining the board's symbol, `NVRAM_ADAPTER`**, as the other adapters Sparky1 uses
   have (`../rom-ram-breadboard-adapter/module/`, `../sram-breadboard-adapter/module/`): a `modules.toml` with an
   `[NVRAM_ADAPTER]` entry (connectors J1 and J2, laid out like `ROM_RAM_ADAPTER`: J2 on the left and J1 on the
   right, pin 1 at the bottom) and a `Makefile`, from which `make -C module` generates
   `module/nvram-adapter.kicad_sym` and `module/interfaces/NVRAM_ADAPTER.json` from this schematic through
   `lib/kicad-tools`; `make -C module check` then fails if they drift. Its pins are `ROM_RAM_ADAPTER`'s except
   J1.20 `A19`, J2.12 `/RESET`, J2.15 `VBAT_EXT` and J2.18 `+5V`. Sparky1's schematic can then use this board's own
   symbol in place of the ROM/RAM adapter's.
