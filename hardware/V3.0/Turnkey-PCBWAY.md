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

- Single-sided: every one of the 44 placements is on the top side.
- 18 BOM lines: 17 parts with LCSC part numbers, plus `SCREW1` (the M2 hole, no
  part). Turnkey sourcing from LCSC is the simplest route. Several of the numbers are
  Extended parts at LCSC (U1, U5, U7, U8, D1, L1, the LEDs, R2/R3), which can carry a
  one-off part/feeder fee — confirm it in the quote.
- `SCREW1` is the M2 mounting hole, not a part — it has no LCSC number and needs no
  placement. It is included in the position file because KiCad treats the hole as a
  footprint.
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
| BOOT, BUTTON | `TS-1088-AR02016` | C720477 | Two switches: BOOT (hold at power-up for the UF2 bootloader) and the user button. |
| D1 | USBLC6-2SC6 | C2687116 | ESD protection on D+/D−. |

The full list is in `production/BOM.csv`.

## Before you release the order

1. Open the gerber preview and confirm the outline has no USB-A tongue at the front —
   the front is a plain 12.0 mm wide edge with the USB-C pads 0.39 mm behind it.
2. Check the X1 land pattern against the C393939 drawing once (pad pitches 0.80 /
   0.65 / 0.50 ×7 / 0.65 / 0.80 mm, shell slots 2.1 × 1.0 mm front and 1.8 × 1.0 mm
   rear).
3. Check the assembly preview rotations for X1, U1, D1, LED1 and LED2 as above.
4. Order the minimum quantity first. The connector footprint and the receptacle's
   mouth position relative to the board edge have not been proven on a physical
   board yet, so build one board and test it in a USB-C port (both a C-to-C cable and
   a C-to-A cable) before ordering a larger batch.
