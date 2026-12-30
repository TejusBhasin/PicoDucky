# PicoDucky V3.0-NH — USB-C, no mounting hole

V3.0-NH is the USB-C PicoDucky with **one change: the 2.0 mm M2 mounting hole is gone**. Same
board outline, same circuit, same connector, same firmware, same placement — the rear tip is
solid copper-poured FR4 instead of a hole.

![](../attachments/V3.0-pcb-top.png)

> The render above is the V3.0 board; the only visible difference here is the missing M2 hole at
> the rear tip. For the exact geometry of this variant use
> [`KiCad/PicoDucky_V3.0-NH-PCB.pdf`](KiCad/PicoDucky_V3.0-NH-PCB.pdf).

---

## Why this variant exists: it is the easy order

Removing one non-plated hole makes the whole manufacturing order simpler, which matters if you
get one shot at it:

| | V3.0 (with hole) | V3.0-NH |
|---|---|---|
| Drill tools in the file | 4 | **3** — 0.20 / 0.60 / 0.65 mm |
| Footprints on the board | 44 | **43** |
| Parts in the BOM | 43 | 43 |
| CPL rows | 43 | 43 |
| BOM / CPL coverage of the board | 43 of 44 footprints | **43 of 43 — 100 %** |
| Bare holes the assembler has to understand | 1 (the M2 hole) | **none** |
| Anything to buy separately | M2 screws | **nothing** |

The three things that follow from that:

1. **Nothing on the board is a bare hole.** V3.0's BOM and CPL deliberately omit the mounting
   hole, which means the assembler sees 43 parts on a 44-footprint board and has to be told
   that the 44th is not missing. Here every footprint is a part, so that conversation does not
   happen and there is no line for anyone to "helpfully" add.
2. **One less drill tool.** Three tools instead of four is one less chance for a drill file to
   be mis-parsed, and it removes the only 2.0 mm hole from the order.
3. **No second purchase.** No M2 screws, no hardware to source, nothing to arrive late.

What it costs you: there is no screw hole. See [Mounting without the
hole](#mounting-without-the-hole).

---

## What changed vs V3.0

Exactly one footprint was deleted, plus the copper and mask that went with it.

| | V3.0 | V3.0-NH |
|---|---|---|
| Footprints | 44 | **43** |
| Pads | 182 (175 SMD) | **181 (175 SMD)** |
| Non-plated holes | 3 (2 pegs + 1 M2 hole) | **2** — the two 0.65 mm locating pegs |
| Drill tools | 0.20 / 0.60 / 0.65 / 2.0 mm | **0.20 / 0.60 / 0.65 mm** |
| Ground pour at the rear tip | clearance ring around the hole | **continuous** |
| Outline | 38.5 × 15.0 mm | 38.5 × 15.0 mm |
| Nets / tracks / zones | 65 / 1832 / 3 | 65 / 1832 / 3 |

## What did not change

- **Circuit** — same RP2350A, W25Q16 flash, SPX3819 LDO, crystal, USBLC6 ESD diode, buttons,
  LEDs, and the two 5.1 kΩ CC pulldowns that make a C-to-C cable work.
- **Firmware** — the same `pico_fido.uf2`; still a USB 2.0 Full Speed device on the same pins.
- **Layout** — identical component placement and routing. `BOM.csv` and `PickAndPlace.csv` are
  **byte-identical** to V3.0's.
- **Thickness and stackup** — 1.6 mm, 2 layers, 1 oz copper, ENIG.
- **Outline** — the same 38.5 × 15.0 mm with the 12.0 mm front neck, so a V3.0 enclosure or
  lanyard layout still fits.

---

## Specifications

| | |
|---|---|
| Board | 38.5 × 15.0 mm, 2 layers, 1.6 mm, 1 oz copper |
| Finish | ENIG (recommended; HASL works but is not flat enough for the 0.50 mm-pitch pads) |
| Minimum track / spacing | 0.15 / 0.15 mm |
| Vias | 58 × 0.50 mm pad / 0.20 mm drill — 0.15 mm annular ring, 8:1 in 1.6 mm |
| Other drills | 4 × 0.60 mm plated shell slots, 2 × 0.65 mm NPTH locating pegs |
| Copper to board edge | 0.21 mm (USB-C front pads) |
| Parts | 43 placed, 17 BOM lines, all on the top side |
| Stencil | **0.10 mm** foil (the QFN pads are 0.20 mm wide) |
| Mounting hole | **none** |

---

## Files

```
KiCad/                       the board as a KiCad 8 project — authoritative
  PicoDucky_V3.0-NH.kicad_pcb        board: footprints, routing, pours (hole removed)
  PicoDucky_V3.0-NH.kicad_sch        schematic (43 symbols, no SCREW1)
  PicoDucky_V3.0-NH.kicad_pro        board setup + design rules
  PicoDucky_V3.0-NH-Schematic.pdf    schematic PDF
  PicoDucky_V3.0-NH-PCB.pdf          top copper / silk / mask / outline
  DRC.rpt, ERC.rpt                   KiCad 8 check reports (both clean)
production/
  Gerber.zip                         fabrication + stencil set: 11 files, 3 drill tools
  BOM.csv                            17 lines, 43 parts — identical to V3.0
  PickAndPlace.csv                   43 rows, all top — identical to V3.0
README.md                    this file
DFM-REPORT.md                measured DFM, electrical and mechanical numbers
Turnkey-PCBWAY.md            order runbook: every field, every remark, every residual risk
```

## Design rules and stackup

Set in `PicoDucky_V3.0-NH.kicad_pro`, matching what the V2.2 layout was drawn to:

| | |
|---|---|
| Layers | 2 (F.Cu, B.Cu) |
| Thickness | 1.6 mm |
| Minimum track width | 0.15 mm |
| Minimum clearance | 0.15 mm |
| Copper to board edge | 0.2 mm |
| Via | 0.50 mm pad / 0.20 mm drill |
| Drills | 0.20 mm (58 vias), 0.60 mm (4 plated shell slots), 0.65 mm NPTH (2 locating pegs) |

The 0.50 / 0.20 mm via is a 0.15 mm annular ring on the fab's smallest standard drill, exactly
8:1 in a 1.6 mm board — inside the standard process, no surcharge, no advanced option. Reaching
it took a layout pass in V3.0 rather than a size change (see `DFM-REPORT.md` §2.1).

`U1`'s exposed pad carries four 0.2 mm thermal vias at r = 2.1 mm — inside the pad copper, under
solder mask and outside the paste aperture — with the pad's paste and mask apertures reduced to
2.4 × 2.4 mm (50 % coverage).

---

## Connector

`TYPE-C16PIN` (LCSC C393939) — 16-pin USB 2.0 receptacle: 12 contacts, 4 shell stakes, 2
non-plated locating pegs, body 8.94 × 7.35 mm.

| pad | contact | net |
|---|---|---|
| A1B12, B1A12, SH1–SH4 | GND (both rows) + shell | GND |
| A4B9, B4A9 | VBUS | VBUS |
| A6, B6 | D+ | USB+D+ |
| A7, B7 | D− | USB_D- |
| A5 | CC1 | CC1 → R15 (5.1 kΩ) → GND |
| B5 | CC2 | CC2 → R16 (5.1 kΩ) → GND |
| A8, B8 | SBU1/SBU2 | not connected (USB 2.0 only) |

The connector sits on the 12.0 mm front tongue with the front pads 0.21 mm from the board edge,
so the board edge sits about 0.20 mm proud of the receptacle's mating face — the smallest
protrusion this part allows. `R15`/`R16` sit on the top side under the connector body.

---

## Verification

Re-run on the files in this folder with KiCad 8.0.9:

| Check | Result |
|---|---|
| **DRC** (`KiCad/DRC.rpt`) | 0 violations, 0 unconnected pads, 0 footprint errors |
| **ERC** (`KiCad/ERC.rpt`) | 0 errors, 0 warnings, 43 symbols |
| **Footprints** | 43 — `SCREW1` removed, nothing else touched |
| **Pads** | 181 total, **175 SMD — unchanged from V3.0** |
| **Nets / tracks / zones** | 65 / 1832 / 3 — unchanged from V3.0 |
| **Outline** | 38.5 × 15.0 mm, 12.0 mm front neck — unchanged |
| **Drill file** | 3 tools: 0.20 mm ×58, 0.60 mm ×4 slots, 0.65 mm ×2 NPTH. No 2.0 mm tool |
| **Ground pour** | continuous over the old hole location on both layers (checked against the filled polygons) |
| **BOM / CPL** | byte-identical to V3.0's, 43 parts / 43 rows |
| **Gerbers** | 11 files, re-plotted from this `.kicad_pcb` |

### What the gerbers look like next to V3.0

Comparing this variant's gerbers with V3.0's, coordinate set against coordinate set:

| Layer | Difference |
|---|---|
| `Edge_Cuts` | identical |
| `F_Silkscreen`, `B_Silkscreen` | identical |
| `F_Paste` | identical |
| `F_Mask`, `B_Mask` | exactly one coordinate each — the 2.0 mm opening, now gone |
| `F_Cu`, `B_Cu` | the hole's clearance ring is filled; a few pour vertices moved by ≤0.11 mm |

The copper change is a re-fill of the same pours, not a re-route: the track count, the net
count and the DRC result are all identical to V3.0, and the nearest track to the removed hole is
1.65 mm away, so the filled area is solid GND.

---

## Before you order

Order from `production/Gerber.zip` plus `production/BOM.csv` and
`production/PickAndPlace.csv`, following [`Turnkey-PCBWAY.md`](Turnkey-PCBWAY.md) field by
field. The four things worth reading first:

1. **Vias** (`DFM-REPORT.md` §2.1) — 0.50 mm pad / 0.20 mm drill: a 0.15 mm (6 mil) ring on the
   smallest standard drill, exactly 8:1 in 1.6 mm. Nothing in the order is a paid advanced
   option; the one thing that matters is keeping the board at 1.6 mm.
2. **Stencil** (`DFM-REPORT.md` §2.2) — ask for 0.10 mm foil. The QFN pads are 0.2 mm wide and
   0.12 mm is only marginal.
3. **Board protrusion** (`DFM-REPORT.md` §4.1) — 0.20 mm, the minimum the front pads allow. A
   plug whose overmold is flat may stop ~0.2 mm short; a normal overmold recess clears it.
4. **Shell stakes on 1.6 mm** (`DFM-REPORT.md` §4.2) — the C393939 stakes are sized for a
   0.80 mm board. Have the assembler solder them on both sides and consider a drop of epoxy at
   the rear shell joints.

`Turnkey-PCBWAY.md` §16 is the one-run section: what can still go wrong with a perfect order,
and the exact reply for each.

---

## Mounting without the hole

There is no screw hole, so:

- **Adhesive** — a 3M VHB or foam pad on the rear half of the board is the usual answer, and it
  is what most USB-stick PCBs in a housing use anyway.
- **Lanyard** — nothing to thread through. Use the housing, not the board.
- **Drill it later, if you must.** The rear tip is solid ground pour: the nearest track is
  1.65 mm from where V3.0's hole was, so a hand-drilled 2.0 mm hole at the same spot
  (32.46 mm from the left datum, on the centre line) shorts nothing. Use a drill press and a
  backing board; 1.6 mm FR4 chips easily.

If you want the screw hole, use [`../hardware/V3.0`](../hardware/V3.0/README.md) instead — it is
the same board with the hole present.

---

## Relationship to V3.0

- **V3.0** (`hardware/V3.0`) — the screw-mount version. Its docs are the originals.
- **V3.0-NH** (this folder) — the same board with the mounting hole removed, with its own
  complete doc set: this README, `DFM-REPORT.md` and `Turnkey-PCBWAY.md`.

Both are built from the same layout. A change to one does not automatically apply to the other;
if you edit the circuit, change both and re-run the checks in this file.

## Licence

CERN Open Hardware Licence Version 2 — Weakly Reciprocal, as the parent project
([`../LICENSE`](../LICENSE)).
