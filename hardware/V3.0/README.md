# PicoDucky V3.0 — USB-C

V3.0 is V2.2 with the USB-A PCB edge plug replaced by a USB-C receptacle, so the
board plugs into a USB-C port (or a C-to-A / C-to-C cable) instead of a USB-A port.

The electrical design is otherwise unchanged: same RP2350A, W25Q16 flash, SPX3819
LDO, crystal, ESD protection, buttons, LEDs and firmware.

The firmware is unchanged as well — V3.0 is still a USB 2.0 full-speed device on the
same RP2350 pins, and the CC pulldowns are hardware. See [`../../firmware/README.md`](../../firmware/README.md)
for the board pin map, the flashing steps and how to rebuild.

## What changed vs V2.2

| | V2.2 | V3.0 |
|---|---|---|
| USB interface | PCB edge fingers (USB-A plug), board must be 2.0 mm thick | USB-C receptacle, USB 2.0 (16-pin), standard 1.6 mm board |
| CC pins | none (USB-A has no CC) | CC1/CC2 each pulled down with 5.1 kΩ (R15, R16) so C-to-C cables supply VBUS |
| Shield | n/a | 4 shell stakes tied to GND |
| Connector part | — | SHOU HAN `TYPE-C16PIN`, LCSC **C393939** |
| Board outline | 38.7 × 15.0 mm, 12.0 mm wide front tongue | 38.5 × 15.0 mm; same 12.0 mm tongue, 0.18 mm shorter (front edge trimmed to the USB-C mating face) |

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
Turnkey-PCBWAY.md              order runbook: every field and remark for PCBWay
DFM-REPORT.md                  measured DFM / electrical / mechanical results
```

`Turnkey-PCBWAY.md` covers ordering: every field on PCBWay's quote and assembly forms,
what to set, and the remarks to paste. `DFM-REPORT.md` is the measured evidence behind
it — fab-capability table, electrical and thermal numbers, mechanical fit, and the
short list of things only a physical board can settle.

## Design rules and stackup

Set in `PicoDucky_V3.0.kicad_pro`, matching what the V2.2 layout was drawn to:

| | |
|---|---|
| Layers | 2 (F.Cu, B.Cu) |
| Thickness | 1.6 mm |
| Minimum track width | 0.15 mm |
| Minimum clearance | 0.15 mm |
| Copper to board edge | 0.2 mm |
| Via | 0.50 mm pad / 0.20 mm drill |
| Drills | 0.20 mm (vias), 0.6 mm (4 plated shell slots), 0.65 mm NPTH (2 locating pegs), 2.0 mm NPTH (M2 mounting hole) |

V3.0 uses 0.50 mm pad / 0.20 mm drill vias — a 0.15 mm annular ring on PCBWay's smallest
standard drill, exactly 8:1 in a 1.6 mm board. That is inside their standard process: no
small-hole surcharge, no advanced option. Reaching it took a layout pass rather than a size
change — nine break-out and stitching vias moved by 0.05–0.30 mm, the USB pair narrowed to
0.15 mm beside the ESD bridge vias, and one LED trace shifted 0.08 mm to open a corridor for
a GND stitch via (see `DFM-REPORT.md` §2.1). DRC and schematic parity are both clean.

`U1`'s exposed pad carries four 0.2 mm thermal vias at r = 2.1 mm — inside the pad
copper, under solder mask, and outside the paste aperture — with the pad's paste and
mask apertures reduced to 2.4 × 2.4 mm (50 % coverage). Vias inside a paste aperture
wick solder out of the joint, and 1:1 paste on a 3.4 mm thermal pad is enough to hold
a QFN up off its perimeter pads; both were fixed in this revision.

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

The connector sits on the 12.0 mm wide front tongue. The front edge of the pads is
0.21 mm from the board edge — just inside the 0.2 mm copper-to-edge rule, as close to
the edge as the rules allow. The receptacle's metal face is essentially flush with its
contact pads (the pads are its frontmost feature), so the mating face sits about 0.20 mm
behind the board edge: a USB-C plug bottoms out on the tongue ~0.2 mm before it would
seat against the connector face, small enough for a normal overmold recess to absorb.
This is the smallest protrusion possible with this receptacle — 0 mm would need the pads
themselves at the board edge. R15/R16 sit on the top side under the connector body,
which leaves room for 0402 parts.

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
- **Gerbers** — `production/Gerber.zip` was re-plotted from this `.kicad_pcb`, so the two
  agree by construction. The drill tools are 0.20 / 0.6 / 0.65 / 2.0 mm: 58 vias on the
  0.20 mm tool (0.15 mm annular ring), 4 plated shell slots, 2 non-plated locating pegs
  and the 2.0 mm M2 hole. The drill map is supplied as SVG.
- **Thermal pad** — read back from the plotted Gerbers: the `U1` paste and mask
  apertures are both `RotRect,2.400000X2.400000X315` (50 % of the 3.4 mm pad), and no
  via lies inside either aperture.
- **Geometry as ordered** — 58 vias at 0.50 / 0.20 mm; narrowest track 0.15 mm; closest
  copper to the board edge 0.21 mm (USB-C front pads); 44 footprints (43 parts plus the
  bare M2 hole), 175 SMD pads, all on the top side. See `DFM-REPORT.md` for the full table against PCBWay's capability.
- **CPL** — all 43 placed parts appear with the board's own coordinates in the gerber
  frame; no part is missing or extra. The M2 mounting hole is a bare non-plated hole
  and is deliberately absent from the BOM and CPL.
- **BOM** — 17 lines, all with an LCSC part number, covering the same 43 parts.

Not checked here: the physical fit of the receptacle in a USB-C port, and whether the
shell stakes suit a 1.6 mm board (the C393939 layout note says 0.80 mm — see
"Before you order").

## Before you order

Order from `production/Gerber.zip` plus `production/BOM.csv` and
`production/PickAndPlace.csv`, following `Turnkey-PCBWAY.md` field by field. Four things
in `DFM-REPORT.md` are worth reading first:

1. **Vias** (§2.1) — 0.50 mm pad / 0.20 mm drill: a 0.15 mm (6 mil) ring on PCBWay's
   smallest standard drill, exactly 8:1 in 1.6 mm. Nothing in the order is a paid advanced
   option; the one thing that matters is keeping the board at 1.6 mm.
2. **Stencil** (§2.2) — ask for 0.10 mm foil. The QFN pads are 0.2 mm wide and 0.12 mm
   is only marginal.
3. **Board protrusion** (§4.1) — reduced to 0.20 mm, the minimum the front pads allow. A
   plug whose overmold is flat may still stop ~0.2 mm short; a normal overmold recess
   clears it. Confirm with your own cables on the first board.
4. **Shell stakes on 1.6 mm** (§4.2) — the C393939 layout note says "THICKNESS 0.80MM".
   The stakes sit in through-slots and mount fine, but they will not protrude below a
   1.6 mm board. Have the assembler solder them on both sides and consider a drop of
   epoxy at the rear shell joints.

## The EasyEDA draft

`EasyEDA/PicoDucky_V3.0.epro` is an earlier attempt at the same conversion, edited
as data inside the EasyEDA Pro project format. Its connector X1 still uses the
PCB-edge footprint (`USBC_PCB`) rather than the C393939 receptacle, so its layout is
not the V3.0 board. **Do not fabricate from it.** It is kept only for reference; the
KiCad project in this folder is the design.
