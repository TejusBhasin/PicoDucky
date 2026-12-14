# PicoDucky V3.0 — USB-C

V3.0 is V2.2 with the USB-A PCB edge plug replaced by a USB-C receptacle, so the
board plugs into a USB-C port (or a C-to-A / C-to-C cable) instead of a USB-A port.

The electrical design is otherwise unchanged: same RP2350A, W25Q16 flash, SPX3819
LDO, crystal, ESD protection, buttons, LEDs and firmware.

## What changed vs V2.2

| | V2.2 | V3.0 |
|---|---|---|
| USB interface | PCB edge fingers (USB-A plug), board must be 2.0 mm thick | USB-C receptacle, USB 2.0 (16-pin), standard 1.6 mm board |
| CC pins | none (USB-A has no CC) | CC1/CC2 each pulled down with 5.1 kΩ (R15, R16) so C-to-C cables supply VBUS |
| Shield | n/a | 4 shell stakes tied to GND |
| Connector part | — | SHOU HAN `TYPE-C16PIN`, LCSC **C393939** |

Everything else (footprints, placement of the RP2350/flash/LDO section, stackup,
2-layer routing style) is carried over from V2.2.

## Files

- `EasyEDA/PicoDucky_V3.0.epro` — complete EasyEDA Pro project (schematic + PCB)
- `production/BOM.csv` — BOM for JLCPCB assembly (connector + two 5.1 kΩ added,
  USB-A PCB pad row removed)

`PCB.pdf`, `Schematic.pdf`, the STEP model and the gerbers are **not** included:
EasyEDA only produces them from inside the editor (see "Before you order" below).

## Connector footprint

The footprint is the LCSC/EasyEDA land pattern for C393939, converted to EasyEDA Pro:

- 12 SMD pads, 1.15 mm long, 0.254 mm wide, pitch 0.80 / 0.65 / 0.50 ×7 / 0.65 / 0.80 mm
  (outer pad centres 6.40 mm apart)
- 4 plated shell slots: front pair 2.1 × 1.0 mm, rear pair 1.8 × 1.0 mm, Ø0.6 mm holes,
  at y = ±4.32 mm
- 2 non-plated locating pegs Ø0.65 mm at ±2.89 mm
- body 8.94 × 7.30 mm; placed with the connector origin at x = −116.5 mil, the pads end
  0.4 mm inside the board edge and the body front face sits 1.2 mm inside it, so the
  shell overhangs the edge by about 1.2 mm

Pad numbers follow the connector contacts, and each symbol pin uses the same number:

| pad | contact | net |
|---|---|---|
| A1B12, B1A12, SH1–SH4 | GND (both rows) + shell | GND |
| A4B9, B4A9 | VBUS | VBUS |
| A6, B6 | D+ | USB+D+ |
| A7, B7 | D− | USB_D- |
| A5 | CC1 | CC1 → R15 → GND |
| B5 | CC2 | CC2 → R16 → GND |
| A8, B8 | SBU1/SBU2 | not connected (USB 2.0 only) |

## Layout notes

- The connector is centred on the existing 12 × 8.7 mm tongue; its origin is at
  `(-116.5, -3.937)` mil, rotation 0.
- The two 5.1 kΩ pulldowns sit on the top side behind the pad row at `(20, ±80)` mil,
  rotated 90°, clear of the connector body.
- VBUS and D+/D− change layers through vias behind the pad row; the CC lines run on
  the bottom layer under the connector body.
- The old USB-A pad row and its two 3-mil stubs are removed; the rest of the V2.2
  routing is untouched.

## Before you order

1. Open `EasyEDA/PicoDucky_V3.0.epro` in EasyEDA Pro and run **Design → Check DRC**
   (the project was edited as data, not inside the editor, so DRC has not been run).
2. Review the connector footprint against the C393939 drawing, in particular the
   shell slots, the ~0.4 mm pad-to-edge gap and the ~1.2 mm shell overhang.
3. Export gerbers and the pick-and-place file to `production/`, and re-export
   `PCB.pdf` / `Schematic.pdf` if you keep those in the repo.
4. Standard 1.6 mm thickness is fine now; the 2.0 mm requirement only applied to the
   V2.x USB-A edge plug.
