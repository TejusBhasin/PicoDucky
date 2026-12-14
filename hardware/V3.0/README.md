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

- 12 SMD pads, 1.15 mm long, 0.30 mm wide (0.60 mm for the A1B12 / A4B9 / B1A12 /
  B4A9 pads), pitch 0.80 / 0.65 / 0.50 ×7 / 0.65 / 0.80 mm (outer pad centres
  6.40 mm apart)
- 4 plated shell slots: front pair 2.1 × 1.0 mm, rear pair 1.8 × 1.0 mm, Ø0.6 mm holes,
  at y = ±4.32 mm
- 2 non-plated locating pegs Ø0.65 mm at ±2.89 mm
- body 8.94 × 7.35 mm; placed with the connector origin at x = −116.5 mil, so the pad
  row ends 0.39 mm inside the board edge and the moulded body starts about 1.1 mm
  inside it. The metal shell reaches forward over the pads — confirm the mouth position
  against the C393939 drawing before ordering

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
- The two 5.1 kΩ pulldowns sit on the top side behind the pad row at `(20, ±80)` mil
  (R15 rotated 90°, R16 rotated 270°), clear of the connector body.
- VBUS, D+ and D− change layers through vias behind the pad row and run under the
  connector body on the bottom layer; the CC lines stay on the top layer.
- The connector ground is two rails: A1B12 + SH1 + SH3 + R15.2 on one, and
  B1A12 + SH2 + SH4 + R16.2 on the other. They are joined by a bottom-layer bridge at
  x = 120 mil and the top rail is tied into the V2.2 ground feed at `(34.6, 133.9)`.
- The old USB-A pad row and its two 3-mil stubs are removed; the rest of the V2.2
  routing is untouched.

## Verification

The project was checked against V2.2 by parsing the schematic and PCB data:

- **Netlist** — every component pin was extracted from the schematic and compared with
  V2.2. Apart from the connector, R15/R16 and their two ground symbols, every net is
  identical. On the connector: A1B12/B1A12/SH1–SH4 → GND, A4B9/B4A9 → VBUS,
  A6/B6 → USB+D+, A7/B7 → USB_D−, A5 → CC1 → R15 → GND, B5 → CC2 → R16 → GND.
  A8/B8 (SBU) are deliberately unconnected — the board is USB 2.0 only.
- **PCB connectivity** — copper (tracks, arcs, vias and pads) was traced per net. VBUS,
  D+, D−, CC1 and CC2 each form a single connected group that includes the connector
  pads and reaches the ESD diode / RP2350 side. All six connector ground pads plus
  R15.2 / R16.2 form one group tied into the V2.2 ground feed at `(34.6, 133.9)`; the
  rest of the ground net is on the pour, as in V2.2.
- **Clearances** — different-net copper was checked against the board's 6 mil rule.
  V3.0 introduces no new violations; the six pre-existing ones around C2/C3 are
  unchanged from V2.2.

These are offline checks of the project data, not EasyEDA's own DRC — run
**Design → Check DRC** in the editor before ordering.

## Before you order

1. Open `EasyEDA/PicoDucky_V3.0.epro` in EasyEDA Pro, run **Design → Check DRC** and
   let it update the PCB from the schematic (the project was edited as data, not inside
   the editor, so EasyEDA's own DRC has not been run).
2. Review the connector footprint against the C393939 drawing, in particular the
   shell slots, the 0.39 mm pad-to-edge gap and where the metal shell mouth sits
   relative to the board edge.
3. Export gerbers and the pick-and-place file to `production/`, and re-export
   `PCB.pdf` / `Schematic.pdf` if you keep those in the repo.
4. Standard 1.6 mm thickness is fine now; the 2.0 mm requirement only applied to the
   V2.x USB-A edge plug.
