# PicoDucky V3.0 — turnkey order (PCBWay)

Everything needed to order fabricated and assembled V3.0 boards. The design itself
is described in `README.md`; this file is the ordering checklist.

## What to upload

| File | Goes to |
|---|---|
| `production/Gerber.zip` | PCB fabrication |
| `production/BOM.csv` | PCB assembly (parts) |
| `production/PickAndPlace.csv` | PCB assembly (positions) |

## PCB specification

Select these when quoting; anything the fab asks that is not listed is free to be
their standard process.

| | |
|---|---|
| Dimensions | 38.7 × 15.0 mm (already in the outline layer — do not scale) |
| Layers | 2 |
| Thickness | 1.6 mm |
| Material / copper | FR4, 1 oz |
| Minimum track / clearance | 0.15 mm / 0.15 mm |
| Minimum drill | 0.3 mm |
| Copper to board edge | 0.2 mm |
| Surface finish | ENIG recommended (the USB-C shell pads and buttons see wear; HASL works but oxidises) |
| Soldermask / silkscreen | any colour |
| Castellation / impedance control | none |

No panelisation is needed. The outline contains one 2.0 mm non-plated hole for an M2
screw and two 0.65 mm non-plated locating pegs for the USB-C receptacle.

## Assembly

- Single-sided: all 43 placements are on the top side.
- 17 BOM lines, every one with an LCSC part number. Turnkey sourcing from LCSC is the
  simplest route. Several of the numbers are Extended parts at LCSC (U1, U5, U7, U8,
  D1, L1, the LEDs, R2/R3), which can carry a one-off part/feeder fee — confirm it in
  the quote.
- The M2 mounting hole is a bare 2.0 mm non-plated hole in the board, not a part. It
  is deliberately not in the BOM or the position file, so neither uploader will ask
  you to supply or place it. If you also want the screw, buy it separately.
- Coordinate frame: `PickAndPlace.csv` is in millimetres, Y up, in the same frame as
  the gerbers (board centre is not the origin — the origin is the same one the
  gerbers are plotted in). If their uploader wants Y down, invert the sign of the Y
  column only, do not re-centre.
- Rotations are KiCad rotations. Check the assembly preview for the four parts where
  a wrong rotation is not obvious from a rectangular body: **X1** (USB-C, pin row
  must face the board edge), **U1** (RP2350A, pin 1 at the corner marked on the
  silkscreen), **D1** (USBLC6-2SC6, SOT-23-6) and **LED1/LED2** (4-pin LED, pin 1
  marked).

### Parts of note

| Ref | Part | LCSC | Why it matters |
|---|---|---|---|
| X1 | `TYPE-C16PIN` (SHOU HAN) | C393939 | 16-pin USB 2.0 receptacle. Any substitute must have the same 12-contact row, 6.40 mm outer span, 4 shell stakes and 2 locating pegs — otherwise the land pattern does not fit. |
| R15, R16 | 5.1 kΩ 0402 | C25905 | **5.1 kΩ, not 5.1 Ω.** These are the CC pulldowns; without them a C-to-C cable supplies no VBUS. |
| U1 | RP2350A | C42411118 | QFN-60, exposed pad soldered to GND; the board has 5 thermal vias in the pad. |
| U8 | W25Q16JVUXIQ | C2843335 | QSPI flash, USON-8. |
| SW1, SW2 | `TS-1088-AR02016` | C720477 | Two switches: SW1 (BOOT — hold at power-up for the UF2 bootloader) and SW2 (the user button). |
| D1 | USBLC6-2SC6 | C2687116 | ESD protection on D+/D−. |

The full list is in `production/BOM.csv`.

## Before you release the order

1. Open the gerber preview and confirm the outline has no USB-A tongue at the front —
   the front is a plain 12.0 mm wide edge with the USB-C pads 0.39 mm behind it.
2. The X1 land pattern has been checked against the footprint LCSC publishes for
   C393939 and matches it (pad pitches 0.80 / 0.65 / 0.50 ×7 / 0.65 / 0.80 mm, pad
   sizes 1.15 × 0.60 and 1.15 × 0.30 mm, shell slots 1.7 mm front / 1.4 mm rear,
   shell span 8.64 mm, φ0.65 pegs 5.78 mm apart). Nothing to re-check there; the
   connector's mechanical fit still needs a physical board.
3. Check the assembly preview rotations for X1, U1, D1, LED1 and LED2 as above.
4. Order the minimum quantity first. The connector's mechanical fit and the
   receptacle's mouth position relative to the board edge have not been proven on a
   physical board yet, so build one board and test it in a USB-C port (both a C-to-C
   cable and a C-to-A cable) before ordering a larger batch.
