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
| Board outline | 38.7 × 15.0 mm, 12.0 mm wide front tongue | same outline and same front tongue |

Component placement, stackup and the 2-layer routing style are carried over from
V2.2; only the front of the board around the connector changed.

## Files

```
KiCad/          the board as a KiCad 8 project — this is the authoritative design
  PicoDucky_V3.0.kicad_pcb     board: footprints, routing, copper pours
  PicoDucky_V3.0.kicad_sch     schematic (netlist source)
  PicoDucky_V3.0.kicad_pro     board setup + design rules
  PicoDucky_V3.0-Schematic.pdf schematic PDF
  PicoDucky_V3.0-PCB.pdf       top copper / silk / mask / outline
  DRC.rpt, ERC.rpt             KiCad 8 check reports (both clean)
production/
  Gerber.zip                   fabrication + stencil set: 2 copper, 2 mask, 2 silk,
                               top paste, outline, Excellon drill, drill map,
                               Gerber job file
  BOM.csv                      assembly BOM with LCSC part numbers
  PickAndPlace.csv             assembly positions (mm, Y up, same frame as gerbers)
EasyEDA/
  PicoDucky_V3.0.epro          superseded draft — see the note at the end
```

`Turnkey-PCBWAY.md` covers ordering: what to upload, the board spec to select, and
the assembly notes.

## Design rules and stackup

Set in `PicoDucky_V3.0.kicad_pro`, matching what the V2.2 layout was drawn to:

| | |
|---|---|
| Layers | 2 (F.Cu, B.Cu) |
| Thickness | 1.6 mm |
| Minimum track width | 0.15 mm |
| Minimum clearance | 0.15 mm |
| Copper to board edge | 0.2 mm |
| Via | 0.45 mm pad / 0.3 mm drill |
| Drills | 0.3 mm (vias), 0.6 mm (4 plated shell slots), 0.65 mm NPTH (2 locating pegs), 2.0 mm NPTH (M2 mounting hole) |

The V2.x 2.0 mm thickness requirement only existed because the board itself was the
USB-A plug; it does not apply to V3.0. ENIG is still recommended, as on V2.x.

## Connector

`TYPE-C16PIN` (LCSC C393939) is a 16-pin USB 2.0 receptacle: a single row of 12
contacts plus 4 shell stakes, 2 non-plated locating pegs, body 8.94 × 7.35 mm.

Pads are numbered after the connector contacts and the schematic pins use the same
numbers:

| pad | contact | net |
|---|---|---|
| A1B12, B1A12, SH1–SH4 | GND (both rows) + shell | GND |
| A4B9, B4A9 | VBUS | VBUS |
| A6, B6 | D+ | USB+D+ |
| A7, B7 | D− | USB_D- |
| A5 | CC1 | CC1 → R15 (5.1 kΩ) → GND |
| B5 | CC2 | CC2 → R16 (5.1 kΩ) → GND |
| A8, B8 | SBU1/SBU2 | not connected (USB 2.0 only) |

The connector sits on the 12.0 mm wide front tongue. Its pad row is 0.96 mm inside
the board edge, so the front edge of the pads is 0.39 mm from the edge — inside the
0.2 mm copper-to-edge rule but as close to the edge as the rules allow. The
receptacle's moulded face is about 0.4 mm behind that pad edge, so the mouth sits at
the board edge rather than proud of it: a USB-C plug bottoms out on the front edge of
the tongue about 0.4 mm before it would seat against the connector face. R15/R16 sit
on the top side under the connector body, which leaves room for 0402 parts.

## Notes on the project files

- The board is generated as data rather than drawn by hand, so footprints are
  embedded per component (`PicoDucky:<reference>`) instead of coming from a shared
  footprint library. Editing the board in KiCad works normally; there is no library
  to install.
- The schematic uses one generic symbol per part with the net written on each pin
  (net labels, not drawn wiring) so that the netlist stays exact. It is meant to be
  read as a connection table, not as a drawn schematic.
- Footprints carry no 3D models, so no STEP export is included.

## Verification

Re-checked on the files in this folder with KiCad 8.0.9:

- **DRC** — `KiCad/DRC.rpt`: 0 violations, 0 unconnected pads. Re-run from the
  shipped `.kicad_pcb`, not carried over.
- **ERC** — `KiCad/ERC.rpt`: 0 errors, 0 warnings. The schematic is fully annotated
  (the two switches are `SW1` and `SW2`; they were previously referenced `BOOT` and
  `BUTTON`, which KiCad reports as annotation errors and which no assembly house can
  use as designators).
- **Schematic ↔ board parity** — the schematic netlist and the board's pad nets were
  compared node by node: 179 nodes each, identical net names, no node on one side
  only.
- **Connector nets** — read back from the board: A1B12/B1A12/SH1–SH4 → GND,
  A4B9/B4A9 → VBUS, A6/B6 → USB+D+, A7/B7 → USB_D-, A5 → CC1, B5 → CC2, A8/B8
  unconnected; R15 bridges CC1–GND, R16 bridges CC2–GND.
- **Land pattern** — the X1 footprint matches the footprint LCSC/EasyEDA publish for
  C393939 (same pad order and numbering, pad pitches 0.80 / 0.65 / 0.50 ×7 / 0.65 /
  0.80 mm, pad sizes 1.15 × 0.60 and 1.15 × 0.30 mm, shell slots 1.7 mm front /
  1.4 mm rear × 0.6 mm, shell span 8.64 mm, φ0.65 locating pegs 5.78 mm apart).
- **Gerbers** — the layers in `production/Gerber.zip` re-plot from this `.kicad_pcb`
  with identical geometry (only the file-header attribute format and the timestamp
  differ), and the drill file carries the same 0.3/0.6/0.65/2.0 mm tools and slots.
- **CPL** — all 43 placed parts appear with the board's own coordinates in the gerber
  frame; no part is missing or extra. The M2 mounting hole is a bare non-plated hole
  and is deliberately absent from the BOM and CPL.
- **BOM** — 17 lines, all with an LCSC part number, covering the same 43 parts.

Not checked here: the physical fit of the receptacle in a USB-C port, and whether the
shell stakes suit a 1.6 mm board (the C393939 layout note says 0.80 mm — see
"Before you order").

## Before you order

1. The X1 land pattern already matches the footprint LCSC publishes for C393939 (see
   "Verification"); the remaining check is physical — build one board and plug it in.
2. Confirm the mouth position against your cable/port: the pad row is 0.96 mm inside
   the board edge (pad edge 0.39 mm), the metal face of the receptacle sits about
   0.4 mm behind the board edge and the plastic body starts about 1.0 mm inside it.
3. The C393939 layout drawing is annotated "THICKNESS 0.80MM", while this board is
   1.6 mm. The shell stakes sit in plated through-slots and the two φ0.65 locating
   pegs are through-holes, so the part mounts normally, but on a board twice the
   thickness the stakes may not protrude underneath. Ask the assembler to confirm the
   stakes are wetted on a 1.6 mm board before committing to a batch.
4. Order from `production/Gerber.zip` plus `production/BOM.csv` and
   `production/PickAndPlace.csv`; see `Turnkey-PCBWAY.md`.

## The EasyEDA draft

`EasyEDA/PicoDucky_V3.0.epro` is an earlier attempt at the same conversion, edited
as data inside the EasyEDA Pro project format. Its connector X1 still uses the
PCB-edge footprint (`USBC_PCB`) rather than the C393939 receptacle, so its layout is
not the V3.0 board. **Do not fabricate from it.** It is kept only for reference; the
KiCad project in this folder is the design.
