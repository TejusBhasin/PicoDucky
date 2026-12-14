# PicoDucky V3.0 — PCBWay turnkey order, click by click

This is the complete ordering runbook for one V3.0 batch: every file you upload, every field on
PCBWay's quote and assembly forms, every remark to paste, how to read their DFM report, what the
emails mean and what to reply, what to buy separately, and the acceptance test to run when the
boards land.

Follow it top to bottom and you will not have to guess at a single option, and nothing you type
will cost you a surcharge or a re-spin.

Two sources sit behind every number here:

- `DFM-REPORT.md` — the measured DFM, electrical and mechanical numbers for this design.
- `README.md` (this folder) — the design itself, its rules and its verification record.

Field labels drift slightly as PCBWay updates the page. If a label is not word-for-word
identical, the surrounding group and the value are still right. Where a field does not appear
on your version of the form, it means it is not offered for a 2-layer prototype and you can
ignore it.

---

## Contents

0. [The order at a glance](#0-the-order-at-a-glance)
1. [What you upload](#1-what-you-upload)
2. [Before you open the browser](#2-before-you-open-the-browser)
3. [Fabrication quote, step by step](#3-fabrication-quote-step-by-step)
4. [Fabrication remarks to paste](#4-fabrication-remarks-to-paste)
5. [The free DFM report](#5-the-free-dfm-report)
6. [Assembly, step by step](#6-assembly-step-by-step)
7. [Check the BOM — all 17 lines](#7-check-the-bom--all-17-lines)
8. [Check the placement — all 43 parts](#8-check-the-placement--all-43-parts)
9. [Checkout](#9-checkout)
10. [After you pay — the email sequence](#10-after-you-pay--the-email-sequence)
11. [Buy separately](#11-buy-separately)
12. [When the boards arrive](#12-when-the-boards-arrive)
13. [First-article acceptance test](#13-first-article-acceptance-test)
14. [Troubleshooting](#14-troubleshooting)
15. [Re-ordering and scaling up](#15-re-ordering-and-scaling-up)
16. [One run, one shot](#16-one-run-one-shot)
17. [One-page checklist](#17-one-page-checklist)

---

## 0. The order at a glance

Everything the two forms will ask you for, on one screen:

| Item | Value |
|---|---|
| Design | PicoDucky **V3.0** (USB-C receptacle, RP2350A) |
| Files | `production/Gerber.zip`, `production/BOM.csv`, `production/PickAndPlace.csv` |
| Board | 38.5 × 15.0 mm, 2 layers, 1.6 mm, 1 oz copper, ENIG |
| Minimum feature | 0.15 mm track, 0.15 mm spacing, 0.20 mm drill, 0.15 mm annular ring |
| Drills in the file | 0.20 mm ×58 (vias), 0.60 mm ×4 (plated shell slots), 0.65 mm ×2 (NPTH pegs), 2.0 mm ×1 (NPTH M2 hole) |
| Copper to board edge | 0.21 mm (USB-C front pads) — rule minimum is 0.20 mm |
| Parts | 43 placed, 17 BOM lines, **all on the top side** |
| Assembly | Turnkey, single side, 5 boards |
| Stencil | **0.10 mm** foil (not the default 0.12 mm) |
| Paid advanced options | **none** — no impedance control, no via-in-pad, no castellated, no small-hole surcharge |
| Quantity | 5 boards / 5 assembled (PCBWay's 2-layer prototype minimum) |

If any field on the form disagrees with this table, this table wins and the form is wrong.

**Ordering only once?** Read [section 16](#16-one-run-one-shot) before you pay. It lists what can
still go wrong when every field here is entered correctly — drill sizes, hole plating, stencil,
rails, stakes — with the exact reply for each.

---

## 1. What you upload

Exactly **three** files, all in `hardware/V3.0/production/`. Upload them in this order — the
fabrication quote comes first, the assembly data is attached to the same order afterwards.

| # | File | Goes to | Size / contents |
|---|---|---|---|
| 1 | `Gerber.zip` | PCB fabrication | 11 files, listed below — **do not unzip and upload individually** |
| 2 | `BOM.csv` | Assembly — parts list | 17 lines, every line with an LCSC number |
| 3 | `PickAndPlace.csv` | Assembly — positions (CPL) | 43 rows, all `top`, all rotation 0 |

### 1.1 What is inside `Gerber.zip`

Upload the zip as-is. PCBWay reads the job file and finds the layers by their extensions; the
list is here so you can tell a truncated download from a wrong upload.

| File | Layer | What it is |
|---|---|---|
| `PicoDucky_V3.0-F_Cu.gtl` | Top copper | Routing, pads, pours |
| `PicoDucky_V3.0-B_Cu.gbl` | Bottom copper | Ground pour and the shell bridge |
| `PicoDucky_V3.0-F_Mask.gts` | Top solder mask | Includes the 2.4 × 2.4 mm U1 aperture |
| `PicoDucky_V3.0-B_Mask.gbs` | Bottom solder mask | |
| `PicoDucky_V3.0-F_Silkscreen.gto` | Top silkscreen | Reference designators, polarity marks |
| `PicoDucky_V3.0-B_Silkscreen.gbo` | Bottom silkscreen | Board marking only |
| `PicoDucky_V3.0-F_Paste.gtp` | Top paste | Stencil apertures — required for assembly |
| `PicoDucky_V3.0-Edge_Cuts.gm1` | Board outline | 38.5 × 15.0 mm with the 12.0 mm front neck |
| `PicoDucky_V3.0.drl` | Drill (Excellon) | 4 tools: 0.20 / 0.60 / 0.65 / 2.0 mm |
| `PicoDucky_V3.0-drl_map.svg` | Drill map | Human-readable; the fab ignores it |
| `PicoDucky_V3.0-job.gbrjob` | Gerber job file | Layer stack metadata |

### 1.2 What you must **not** upload

| File | Why not |
|---|---|
| `hardware/V3.0/EasyEDA/PicoDucky_V3.0.epro` | Abandoned draft. Its connector still uses the PCB-edge footprint — fabricating it gives you the wrong board |
| Anything in `hardware/V3.0/KiCad/` | The sources. The fab cannot use a `.kicad_pcb`; only the plotted zip |
| Any earlier revision (`hardware/V1.0` … `V2.2`) | USB-A edge-plug designs with different outlines and thicknesses |
| `DFM-REPORT.md`, `README.md`, this file | Documentation, not fabrication data |

If you ever have to re-plot, do it from `KiCad/PicoDucky_V3.0.kicad_pcb` with KiCad 8.0.9 and
re-export all layers plus the drill file; then re-run the checks in `README.md` §Verification.

---

## 2. Before you open the browser

**Account.** You need a PCBWay account with a confirmed email and a delivery address. Turnkey
assembly is only quoted after you are logged in.

**Things to have ready.** Delivery address, phone number for the courier, a payment card or
PayPal, and this document open in a second tab.

**Two facts worth knowing before you start.**

- **You get 5 boards, not 1.** PCBWay's minimum for a 2-layer prototype is 5 pieces, so a
  first-article build is five attempts at the same design. That is the answer to "I only get
  one chance": order the minimum, test all five, and only then order more.
- **Nothing here is irreversible until you click "Place Order"**, and the DFM report they run
  on upload is free. Use it — it is the cheapest review you will ever get.

**What this order will and will not prove.** It proves the board can be fabricated and
assembled to the files. It does **not** prove the USB-C receptacle seats in a real port or that
the shell stakes hold on 1.6 mm FR4 — those are physical questions, answered in section 13 on
the boards themselves (`DFM-REPORT.md` §5).

**Budget lines to expect on the quote** (PCBWay fills in the amounts; nothing here is a price
promise):

1. PCB fabrication — 5 pcs, 2 layers, 1.6 mm, ENIG.
2. Engineering / stencil fee — one-off, per order.
3. Assembly setup — one-off, per side.
4. Extended-part feeder fee — per unique part that is not a "Basic" part.
5. Components — 43 placements, priced per part.
6. Shipping — you choose the method at checkout.

There is **no** small-hole surcharge, **no** impedance-control fee and **no** via-in-pad
surcharge in a correct order. If any of those three appears, something is wrong with the
upload, not with the price (section 5).

---

## 3. Fabrication quote, step by step

1. Go to **pcbway.com → PCB Prototype / "Quote Now"** (`pcbway.com/orderonline.aspx`).
2. Click **Add Gerber file** (or drag `Gerber.zip` onto the drop zone).
3. Wait for "Gerber file uploaded successfully". PCBWay parses the outline, layers, drills and
   minimum features and fills in the page. Check these four auto-detected values **before**
   touching anything else:

   | Auto-detected | Must read | If it does not |
   |---|---|---|
   | Layers | 2 | Stop — the zip is wrong |
   | Dimensions | 38.5 × 15 mm (allow ±0.05) | Stop — outline or scale is wrong |
   | Min drill / hole | 0.20 mm | Stop — an older zip with 0.15 mm holes |
   | Min track/space | 0.15 / 0.15 mm | Stop — an older zip |

4. Leave **"Quote Now (calculate price)"** until after the field table below. Some options move
   the price and you want to see it once, with everything already set.

### 3.1 Every field on the PCB specification form

Set these. Anything not listed, leave at PCBWay's default.

| Group | Field | Set to | Why |
|---|---|---|---|
| Basics | **Base Material** | FR-4 | Standard, cheapest, adequate for 12 Mbit/s USB and 150 MHz core |
| Basics | **Layers** | 2 | Auto-detected; confirm |
| Basics | **Dimensions** | 38.5 × 15 mm | Auto-detected; confirm. **Do not scale** — the front edge is a datum for the connector |
| Basics | **PCB Qty** | 5 | Minimum. This is your first-article batch |
| Basics | **Board Thickness** | **1.6 mm** | The 0.20 mm vias are exactly 8:1 in 1.6 mm. Thicker = high-aspect surcharge and stake geometry drift; thinner = the receptacle body no longer sits where the fit was checked |
| Basics | **Min Track/Spacing** | 6/6 mil (0.15/0.15 mm) | The board's true minimum. Choosing smaller buys nothing and costs more |
| Basics | **Min Hole Size** | **0.20 mm** | All 58 vias are 0.20 mm — PCBWay's smallest standard drill, so no small-hole surcharge |
| Basics | **Gold Fingers** | **No** | There is no edge connector. The USB-C is a receptacle |
| Basics | **Surface Finish** | **ENIG (immersion gold)** | The receptacle's 12 pads, the two buttons and the M2 hole all see handling. HASL works but oxidises and is not flat enough for a 0.50 mm-pitch pad row |
| Basics | **Copper Weight** | 1 oz | Design assumption for every current and thermal number in `DFM-REPORT.md` §3 |
| Basics | **Soldermask Color** | Green, matte black, or any | Cosmetic only |
| Basics | **Silkscreen Color** | White on green / white on black | Cosmetic only. The artwork is at the 0.15 mm minimum width — do not ask for a thinner line |
| Advanced | **Different Design in Panel** | 1 | One design in the panel |
| Advanced | **Delivery Form** | Single PCB | No panelisation wanted; you want five separate boards |
| Advanced | **Panel By / Route Process** | Panel as PCBWay prefer | They add rails; the outline is already the finished shape |
| Advanced | **Board Outline Tolerance** | ±0.2 mm (standard) | The 0.20 mm front-edge protrusion is a copper-to-edge number, not an outline number |
| Advanced | **Castellated Holes** | **No** | No half-holes anywhere |
| Advanced | **Impedance Control** | **No** | RP2350's USB is Full Speed (12 Mbit/s). 90 Ω differential is not applicable (`DFM-REPORT.md` §3.5). Ticking this adds cost and a question you do not need |
| Advanced | **Via in Pad** | **No** | The thermal vias were deliberately moved outside the paste aperture (`DFM-REPORT.md` §1.1). This is the box that saves both the money and the solder wicking |
| Advanced | **Via Process** | **Tenting vias** | Every via is 0.20 mm and fully tented — no solder can enter, and U1's thermal vias stay under mask |
| Advanced | **Remove Product No.** | Yes (recommended) | Otherwise an order number is etched into the silkscreen. Set No only if you want the order code for traceability |
| Advanced | **Paper between PCBs** | No | |
| Advanced | **Electrical Test** | 100 % (default, free) | Flying-probe test on every board. Do not turn this off |
| Advanced | **Board Type / Special process** | none | No half-holes, no blind/buried vias, no back-drill, no semi-flex, no carbon ink, no peelable mask, no press-fit holes |

### 3.2 The five fields people get wrong

1. **Board Thickness** — leaving it at 1.6 mm is correct. "Thicker for stiffness" breaks the 8:1
   aspect ratio *and* moves the connector away from the board surface the fit was checked at.
2. **Min Hole Size** — must be 0.20 mm. Picking 0.30 mm "to be safe" makes the fab enlarge or
   reject the drill file.
3. **Via in Pad** — must be **No**. This is the whole point of the r = 2.1 mm thermal-via move.
4. **Impedance Control** — must be **No**. There is no high-speed pair on this board.
5. **Gold Fingers** — must be **No**. It is a receptacle, not an edge plug.

Then click **Calculate / Quote Now**. Confirm the price has no small-hole, impedance or
advanced-process line, and save the quote (there is a "save/share quote" link — bookmark it so
you can come back without re-uploading).

---

## 4. Fabrication remarks to paste

There is a remarks / notes box on the quote page and again at checkout. Paste this verbatim
(the first line is the only thing you may need to edit — quantity):

```
2-layer, 1.6 mm, ENIG, 5 pcs. Design: 38.5 x 15.0 mm, 2 layers, min track/space 0.15 mm,
min drill 0.20 mm. Please note:
1) The 58 vias are 0.50 mm pad / 0.20 mm drill — a 0.15 mm (6 mil) annular ring, at your
   standard, and exactly 8:1 in a 1.6 mm board. Please do not enlarge the drills or thin
   the board.
2) All vias are tented; none are via-in-pad.
3) One 2.0 mm hole is a non-plated M2 mounting hole; two 0.65 mm holes are non-plated
   locating pegs for the USB-C receptacle. Do not plate them.
4) No impedance control required (USB Full Speed only).
5) Please do not scale the outline; the front edge is a 12.0 mm wide neck and its position
   relative to the USB-C pads is critical.
6) Electrical test 100 % on all 5 boards.
7) If you panelise, please put the breakaway tabs on the wide (rear) end of the board, not
   across the 12.0 mm USB-C end. Do not v-score the outline.
```

---

## 5. The free DFM report

PCBWay runs a DFM check on the uploaded Gerbers and shows it before you pay. Open it. For this
design the expected result is **clean, with at most two informational notes**.

| What the report says | Meaning | What to do |
|---|---|---|
| Nothing on the drill side | Expected. 0.20 mm is their smallest standard hole and 8:1 their standard aspect limit | Nothing |
| Note on the two 0.65 mm **non-plated** holes | Expected — the receptacle's locating pegs | Nothing |
| Note on the 2.0 mm **non-plated** hole | Expected — the M2 mounting hole | Nothing |
| The 0.65 mm or 2.0 mm holes listed as **plated**, or no NPTH/PTH distinction at all | The most common drill-file mistake, and the one that stops the connector seating | Stop. Tell them those three holes are non-plated by design (section 16.1). Re-upload if their parse is wrong |
| "Minimum drill 0.20 mm" or "small hole" warning | Should not appear. If it does, the zip is not this design | Stop. Re-upload `production/Gerber.zip` |
| "Aspect ratio 8:1" advisory | You are at the limit by design | Reply with the template in section 10.4; do not change the file |
| "Via in pad" flag | Should not appear — the vias are outside the paste aperture | Stop. The zip is stale; re-export from the KiCad board |
| Minimum-spacing / short / missing-outline error | The uploaded zip is not the one in this repository | Stop and re-upload rather than "fixing" it in their web editor |
| Silkscreen-over-pad warning | Should not appear; DRC covers it | Re-upload if it does |
| Copper-to-edge below 0.20 mm | Should not appear; the design is at 0.21 mm | Re-upload if it does |

Rule of thumb: **any flag other than the two non-plated-hole notes means you uploaded the wrong
file**, not that the design needs changing. Do not accept a "helpful" fix in their editor — the
files in this repository are the verified ones.

---

## 6. Assembly, step by step

Still on the same quote page, switch to the **PCB Assembly** tab (or click **"Add assembly"**).
The assembly is attached to the fabrication order, so it ships as one turnkey package.

### 6.1 Every field on the assembly form

| Group | Field | Set to | Why |
|---|---|---|---|
| Assembly | **Turnkey** (not "consigned", not "both") | Turnkey | Every BOM line has an LCSC number, so PCBWay sources everything |
| Assembly | **Assembly Side** | **Top** | All 43 placements are on the top; there is nothing on the bottom |
| Assembly | **Assembly Qty** | 5 | Match the PCB quantity |
| Assembly | **Tooling Holes** | "Added by PCBWay" (default) | Do not add tooling holes to the design — there is no room and no need |
| Assembly | **BOM file** | `BOM.csv` | 17 lines |
| Assembly | **Pick and Place / CPL file** | `PickAndPlace.csv` | 43 rows |
| Assembly | **Stencil** | **0.10 mm** foil, if the form offers a thickness | The QFN pads are 0.20 mm wide: area ratio 0.81 at 0.10 mm, 0.68 at the 0.12 mm default, 0.54 at 0.15 mm (`DFM-REPORT.md` §2.2) |
| Assembly | **Function Test** | No | Not offered for this design; you test it yourself (section 13) |
| Assembly | **Conformal Coating** | No | Nothing here needs it, and it would foul the receptacle contacts |
| Assembly | **Confirm parts placement** | **Yes — required** | This is the manual review step in section 8 |
| Assembly | **Part substitution** | "Confirm with me" / "No substitution" | A different-value regulator or CC resistor is the classic dead-board cause (section 7.4) |
| Assembly | **Acceptable quality** | IPC-A-610 Class 2 | Standard for a prototype; Class 3 buys nothing at this price point |

### 6.2 Assembly remarks to paste

```
Assembly notes:
1) Single side (top), 43 placements, 17 BOM lines.
2) Stencil: please use 0.10 mm foil. U1 is a QFN-60 with 0.20 mm wide pads; 0.12 mm is
   marginal and 0.15 mm will not release paste reliably.
3) U1 (RP2350A) thermal pad: paste aperture is 2.4 x 2.4 mm on a 3.4 mm pad (50 %) and the
   pad's four thermal vias are under solder mask. Please do not enlarge the paste aperture
   or open the mask over those vias.
4) X1 (USB-C receptacle, C393939): the 12 contacts are SMT and reflow normally, but the four
   shell stakes sit in through-slots and will not be filled by reflow. Please hand-solder or
   selectively solder the four shell stakes on both sides after reflow. Retention depends on
   them.
5) The 2.0 mm hole is an M2 mounting hole and is NOT a part — it is deliberately absent from
   the BOM and the position file.
6) Please report any part substitution before building. No different-value substitutes.
7) Do not wash or ultrasonic-clean the USB-C receptacle after assembly; keep flux out of the
   contacts.
8) Please bake moisture-sensitive parts per J-STD-033 before reflow (U1, U8 and the connector
   are the ones that matter) and use a profile for a 1.6 mm board with a large thermal pad.
9) Please send one photo of the assembled USB-C area (top side, under the shell) with the
   shipment, so the stake joints can be seen.
```

### 6.3 The one assembly step reflow cannot do

The C393939's four shell stakes are through-slot legs sized for a **0.80 mm** board. On 1.6 mm
FR4 they sit in their plated slots but do not protrude underneath, so reflow paste cannot wick
around them. That is why remark 4 asks for them to be soldered on both sides by hand.

If your assembler will not hand-solder, two options, in order of cost:

- Ask them to add a fillet on the top side only, and accept a slightly weaker anchor.
- Take the boards unassembled for X1 and solder it yourself: the 12 contacts reflow, then you
  add solder to each stake from both faces.

Retention then comes from the stake fillets plus the 12 pads plus the two φ0.65 locating pegs.
For a key you leave in a port that is fine; for something plugged in daily, add a drop of epoxy
at the two rear shell/board junctions after test (`DFM-REPORT.md` §4.2).

---

## 7. Check the BOM — all 17 lines

PCBWay parses `BOM.csv` (`Designator, Qty, Comment, Footprint, LCSC, Manufacturer Part`) and
matches each line to an LCSC part. Confirm **17/17 matched** and a total of **43 parts**.

### 7.1 The complete BOM

| # | Designators | Qty | Value / Comment | Footprint | LCSC | Manufacturer part |
|---|---|---|---|---|---|---|
| 1 | SW1 SW2 | 2 | TS-1088-AR02016 | SW-SMD-3.9x3.0 | C720477 | TS-1088-AR02016 |
| 2 | C1 C2 C3 C7 | 4 | 4.7 µF | 0402 | C23733 | CL05A475MP5NRNC |
| 3 | C6 C8 C10–C18 | 11 | 100 nF | 0402 | C1525 | CL05B104KO5NNNC |
| 4 | C19 C20 | 2 | 15 pF | 0402 | C1548 | 0402CG150J500NT |
| 5 | C21 C22 | 2 | 1 µF | 0402 | C52923 | CL05A105KA5NQNC |
| 6 | D1 | 1 | USBLC6-2SC6 | SOT-23-6 | C2687116 | USBLC6-2SC6 |
| 7 | L1 | 1 | AOTA-B201610S3R3 | IND-2.0x1.6 | C42411119 | AOTA-B201610S3R3-101-T |
| 8 | LED1 LED2 | 2 | 19-237/R6GHBHC | LED-4P-1.6x1.6 | C60105 | 19-237/R6GHBHC-A01/2T |
| 9 | R1 | 1 | 33 Ω | 0402 | C25105 | 0402WGF330JTCE |
| 10 | R2 R3 | 2 | 27 Ω | 0402 | C25100 | 0402WGF270JTCE |
| 11 | R7–R14 | 8 | 1 kΩ | 0402 | C11702 | 0402WGF1001TCE |
| 12 | R15 R16 | 2 | **5.1 kΩ** | 0402 | C25905 | 0402WGF5101TCE |
| 13 | U1 | 1 | RP2350A | QFN-60-EP-7x7 | C42411118 | RP2350A |
| 14 | U5 | 1 | SPX3819M5-3.3 | SOT-23-5 | C20617301 | SPX3819M5-L-3-3 |
| 15 | U7 | 1 | ABM8-272-T3 | CRYSTAL-3225-4P | C20625731 | ABM8-272-T3 |
| 16 | U8 | 1 | W25Q16JVUXIQ | USON-8-EP-2x3 | C2843335 | W25Q16JVUXIQ |
| 17 | X1 | 1 | TYPE-C16PIN | USB-C-16P | C393939 | TYPE-C16PIN |

Check the arithmetic: 2 + 4 + 11 + 2 + 2 + 1 + 1 + 2 + 1 + 2 + 8 + 2 + 1 + 1 + 1 + 1 + 1 = **43**.
The board has 44 footprints; the 44th is the bare M2 mounting hole `SCREW1`, correctly absent
from both the BOM and the position file.

### 7.2 The five lines to read character by character

| Ref | Must be | LCSC | Failure if wrong |
|---|---|---|---|
| R15, R16 | **5.1 kΩ** — not 5.1 Ω | C25905 | No VBUS on a C-to-C cable; the board looks dead |
| U1 | RP2350A, QFN-60 | C42411118 | Wrong part or package — board will not run |
| U5 | SPX3819M5-3.3 (3.3 V LDO) | C20617301 | Wrong output voltage kills the RP2350 |
| X1 | TYPE-C16PIN (SHOU HAN) | C393939 | Wrong connector does not fit the footprint or the tongue |
| L1 | AOTA-B201610S3R3 (3.3 µH) | C42411119 | Wrong inductance — unstable core rail |

### 7.3 Basic vs Extended parts

PCBWay prices LCSC "Basic" parts at catalogue cost and charges a **feeder/setup fee per unique
Extended part**. On this BOM the Extended set is roughly U1, U5, U7, U8, D1, L1, the two LEDs
and R2/R3 — confirm against the Basic/Extended tag shown on each matched line. This is a
one-off fee for the order, not a per-board cost, so it is the same whether you build 5 or 50.

### 7.4 Substitutions, stock and lead time

- **Out of stock:** accept a different *manufacturer* of the **same value, same package, same
  dielectric** — for passives only. Never accept a different value, a different package, or a
  "closest available" regulator, flash or crystal.
- **Never substitute:** U1, U5, U7, U8, X1, L1, D1. These are the parts the design depends on.
- **0402 capacitors:** C6–C18 are X7R/X5R 100 nF and C19/C20 are 15 pF C0G — a C0G swapped for
  X7R on the crystal load caps shifts the clock; a 15 pF swapped for 22 pF stops it starting.
- **R15/R16** are 5.1 kΩ ±1 %. A 5.1 Ω, 10 kΩ or 4.7 kΩ part all break USB-C detection.
- **Lead time:** if a part is on back-order, the whole assembly waits. Ask PCBWay for the
  longest lead time on the order before paying, and decide then whether to accept a
  same-value alternate or wait.

---

## 8. Check the placement — all 43 parts

Open the **assembly preview** (2D placement drawing) and compare it against this list. Every
part is on the top side with rotation 0, so anything rotated on screen is a parsing problem,
not a design feature.

### 8.1 The complete position list

Coordinates are millimetres, Y up, in the gerber frame (the origin sits near the USB-C end, not
at the board centre).

| Ref | Value | Package | X | Y | Rot |
|---|---|---|---|---|---|
| C1 | 4.7uF | 0402 | 19.1457 | −6.0500 | 0 |
| C2 | 4.7uF | 0402 | 18.1457 | −4.7000 | 0 |
| C3 | 4.7uF | 0402 | 17.4957 | −5.3500 | 0 |
| C6 | 100nF | 0402 | 16.9619 | 3.5625 | 0 |
| C7 | 4.7uF | 0402 | 24.3457 | 3.4500 | 0 |
| C8 | 100nF | 0402 | 23.4957 | −4.0500 | 0 |
| C10 | 100nF | 0402 | 22.0957 | −5.4500 | 0 |
| C11 | 100nF | 0402 | 22.7957 | −4.7500 | 0 |
| C12 | 100nF | 0402 | 24.1957 | −3.3500 | 0 |
| C13 | 100nF | 0402 | 25.8957 | 1.9000 | 0 |
| C14 | 100nF | 0402 | 22.8899 | 4.8300 | 0 |
| C15 | 100nF | 0402 | 18.6463 | 5.1882 | 0 |
| C16 | 100nF | 0402 | 15.2888 | 1.9296 | 0 |
| C17 | 100nF | 0402 | 16.3957 | −3.4500 | 0 |
| C18 | 100nF | 0402 | 7.5700 | −5.7200 | 0 |
| C19 | 15pF | 0402 | 29.1456 | −2.7300 | 0 |
| C20 | 15pF | 0402 | 29.0856 | 2.9000 | 0 |
| C21 | 1uF | 0402 | 7.4457 | 2.6500 | 0 |
| C22 | 1uF | 0402 | 9.9457 | 4.6325 | 0 |
| D1 | USBLC6-2SC6 | SOT-23-6 | 7.5457 | 0.1000 | 0 |
| L1 | AOTA-B201610S3R3 | IND-2.0x1.6 | 15.4457 | −5.4500 | 0 |
| LED1 | 19-237/R6GHBHC | LED-4P-1.6x1.6 | 32.4889 | −2.6790 | 0 |
| LED2 | 19-237/R6GHBHC | LED-4P-1.6x1.6 | 32.4889 | 2.7210 | 0 |
| R1 | 33 | 0402 | 21.2957 | −6.0500 | 0 |
| R2 | 27 | 0402 | 11.6957 | −0.4000 | 0 |
| R3 | 27 | 0402 | 11.6957 | 0.9100 | 0 |
| R7 | 1k | 0402 | 25.6099 | −5.9500 | 0 |
| R8 | 1k | 0402 | 23.4957 | 4.0000 | 0 |
| R9 | 1k | 0402 | 26.1856 | −1.1100 | 0 |
| R10 | 1k | 0402 | 25.4757 | −1.8100 | 0 |
| R11 | 1k | 0402 | 24.7757 | −2.5100 | 0 |
| R12 | 1k | 0402 | 21.8199 | 5.8000 | 0 |
| R13 | 1k | 0402 | 25.9499 | 6.6400 | 0 |
| R14 | 1k | 0402 | 27.3099 | 4.9700 | 0 |
| R15 | 5.1k | 0402 | 0.5080 | −2.0320 | 0 |
| R16 | 5.1k | 0402 | 0.5080 | 2.0320 | 0 |
| SW1 | TS-1088-AR02016 | SW-SMD-3.9x3.0 | 31.5956 | −5.4000 | 0 |
| SW2 | TS-1088-AR02016 | SW-SMD-3.9x3.0 | 31.4956 | 5.6000 | 0 |
| U1 | RP2350A | QFN-60-EP-7x7 | 20.1457 | 0.1000 | 0 |
| U5 | SPX3819M5-3.3 | SOT-23-5 | 7.3957 | 4.8000 | 0 |
| U7 | ABM8-272-T3 | CRYSTAL-3225-4P | 29.0956 | 0.1000 | 0 |
| U8 | W25Q16JVUXIQ | USON-8-EP-2x3 | 7.5700 | −3.9200 | 0 |
| X1 | TYPE-C16PIN | USB-C-16P | −2.9591 | 0.1000 | 0 |

### 8.2 The five parts whose orientation matters

Rotations are all 0 in the file, but the *body* is not symmetric on these, so check the preview
shows them the same way the silkscreen does:

| Part | Check in the preview |
|---|---|
| **X1** (USB-C) | The 12-pad row faces the board's **front edge**; the shell mouth points off the board |
| **U1** (RP2350A) | Pin 1 at the corner marked on the silkscreen; the package is drawn rotated 45° |
| **D1** (SOT-23-6) | Pin 1 dot matches the silkscreen |
| **LED1 / LED2** (4-pin LED) | Pin 1 marking matches the silkscreen |
| **U5** (SOT-23-5) | Pin 1 at the silkscreen mark; the LDO's output side must face the 3V3 rail |

If a part is rotated 90° or 180° in the preview, use the preview's rotate control. Do **not**
re-upload the CPL with hand-edited coordinates unless you are certain of the frame.

### 8.3 If the uploader complains about the coordinate frame

`PickAndPlace.csv` is millimetres, Y up, in the same frame as the Gerbers, and the board is not
centred on the origin. Symptoms and fixes:

- **Everything mirrored in Y** → invert the sign of the Y column only.
- **Everything offset by a constant** → the uploader is re-centring the board; tell it not to,
  or re-export the CPL from KiCad with the same origin.
- **Parts scaled or rotated as a group** → the uploader assumed inches or a different rotation
  convention; re-select "mm" and "0° = as drawn".

Do not re-centre by hand. That is how a whole panel ends up off by the board's half-width.

---

## 9. Checkout

1. **Review the two price blocks.** Fabrication (5 boards) and assembly (5 boards) are quoted
   separately. Confirm the assembly block shows 43 placements and 17 lines.
2. **Confirm the parts total and the feeder fees.** Extended parts carry a one-off fee each;
   that is expected and does not scale with quantity.
3. **Shipping.** For a first article the cheapest *trackable* option is fine — you are testing a
   design, not shipping a product. Choose tracked, not untracked: a lost first article costs
   you another two weeks.
4. **Duties and tax.** Turnkey assembly ships as goods; your country may add import VAT/duty on
   delivery. PCBWay declares the value on the commercial invoice — check it matches what you
   paid before approving.
5. **Payment.** Card or PayPal. Save the invoice PDF with the order number.
6. **Write down** the order number, the date, and the quote total. You will need them when the
   assembly drawing arrives and if anything needs a re-order.

---

## 10. After you pay — the email sequence

Expect roughly this order of events. Timings are indicative; the order page shows the current
estimate and it moves with part stock.

| When | Email | What you do |
|---|---|---|
| Same day | Order confirmation with the fabrication spec | Check the spec block against section 3.1. Wrong thickness or drill = reply immediately |
| 1–2 days | **Assembly confirmation / rendered assembly drawing** | This is the important one — compare against section 8, then approve |
| 1–2 days | DFM / engineering question (if any) | Answer with the templates below |
| Fab done | Assembly in progress | Nothing |
| Shipping | Tracking number | Check the address |

### 10.1 Approving the assembly drawing

Before you click approve, confirm on their rendered drawing:

- 43 parts placed, nothing on the bottom.
- **X1** pads facing the front edge.
- **U1** pin 1 in the marked corner, the 45° body in the right place.
- **D1**, **LED1**, **LED2**, **U5** orientation matches the silkscreen.
- **R15/R16** present near the connector (they are small and easy to miss on a drawing).
- The 2.0 mm M2 hole is empty (no part).

If any of that is wrong, do not approve — reply with the specific part and the correction.

### 10.2 If they ask to thicken the board

> Please keep the 1.6 mm thickness as drawn. The 58 vias are 0.50 mm pad / 0.20 mm drill, which
> is exactly 8:1 in 1.6 mm — your standard limit. A thicker board would push the aspect ratio
> past 8:1 and change the connector seating geometry. Please proceed at 1.6 mm.

### 10.3 If they flag the 0.20 mm drills

> The 0.20 mm drills are intentional: 58 vias at 0.50 mm pad / 0.20 mm drill, a 0.15 mm (6 mil)
> annular ring, which is your standard. Please do not enlarge the drills — that would reduce the
> annular ring below your minimum. If your system quotes a small-hole or aspect-ratio surcharge,
> please quote it and proceed.

### 10.4 If they propose a part substitution

> Please do not substitute a different value. A different manufacturer of the same value,
> package and dielectric is fine for passives only. U1, U5, U7, U8, X1, L1 and D1 must be the
> exact part numbers on the BOM. Please confirm before building.

### 10.5 If they ask about the stencil

> Please use 0.10 mm stencil foil. U1 is a QFN-60 with 0.20 mm wide pads; 0.12 mm is marginal and
> 0.15 mm will not release paste reliably.

### 10.6 If they ask about the shell stakes

> X1 is a USB-C receptacle with four through-slot shell stakes. They will not be filled by
> reflow on a 1.6 mm board — please hand-solder or selectively solder all four stakes on both
> sides after reflow. They carry the mechanical retention.

### 10.7 If they ask about the non-plated holes

> The 0.65 mm holes are the receptacle's locating pegs and the 2.0 mm hole is an M2 mounting
> hole. All three are non-plated and are not parts — they are deliberately absent from the BOM
> and the position file.

---

## 11. Buy separately

These are not on the board and not in the BOM:

| Item | Spec | Why |
|---|---|---|
| M2 machine screws | M2 × 4 mm, pan or button head | The 2.0 mm hole is bare; the screw is what holds the board to a keyring or lanyard |
| USB-C cable, C-to-C | Any data-capable cable | The test cable that only works if the CC pulldowns are right |
| USB-C to USB-A cable | Any | The second test cable, for legacy ports |
| Epoxy | 5-minute, clear | Optional: two drops at the rear shell/board junctions if the stakes feel loose (`DFM-REPORT.md` §4.2) |

---

## 12. When the boards arrive

Do this before powering anything, on a plain bench with good light:

1. **Count** — 5 boards, all the same revision.
2. **Outline** — the front neck is 12.0 mm wide and the USB-C mouth is flush with the board
   edge except for the 0.20 mm protrusion. If the board looks like a USB-A stick, you were sent
   the wrong design.
3. **Connector** — the receptacle sits flat on the tongue, all four stakes visible in their
   slots, no gap under the body.
4. **QFN** — no solder bridges between the 60 pins, no visible void ridge on the thermal pad.
5. **Passives** — no tombstoned 0402s, no parts standing on end, no missing R15/R16.
6. **Silkscreen** — designators legible; the two switches marked `SW1`/`SW2`.

If something is wrong, photograph it and contact PCBWay **before** soldering or testing — most
assembly issues are covered by their rework/quality policy.

---

## 13. First-article acceptance test

Run this on all five boards, in this order. Record every result — that record is what turns "it
works" into "it is verified", and it is what you send to anyone asking whether the design is
proven.

**Instruments:** a DMM with continuity and resistance, a bench supply or a USB power meter, the
two cables from section 11, a computer with a USB port, and the firmware from `firmware/`.

### Before power

| # | Test | Pass criteria | If it fails |
|---|---|---|---|
| 1 | **Visual** | No bridges on the QFN's 60 pins, no tombstoned 0402s, shell seated flat, four stakes wetted both sides | Rework before powering |
| 2 | **Continuity, VBUS to GND** | **Open** (no beep) | Stop — a short here destroys the port |
| 3 | **Continuity, 3V3 to GND** | Open | Stop |
| 4 | **Continuity, 1V1 to GND** | Open | Stop |
| 5 | **Resistance, CC1 to GND** | **≈ 5.1 kΩ** | R15 wrong or missing |
| 6 | **Resistance, CC2 to GND** | **≈ 5.1 kΩ** | R16 wrong or missing |

Steps 5 and 6 are the single most valuable measurements on the board: they catch the classic
USB-C conversion mistake in ten seconds.

### Mechanical (what files cannot prove)

| # | Test | Pass criteria | If it fails |
|---|---|---|---|
| 7 | **Fit, C-to-C** | Seats with no gap at the neck, no rock | Note the cable; check the overmold recess against the 0.20 mm protrusion |
| 8 | **Fit, C-to-A** | Same | Same |
| 9 | **Fit, chunkiest overmold you own** | Same, or note the gap in mm | If a flat overmold bottoms out, that is the known 0.20 mm limit, not a defect |
| 10 | **Retention** | 20 insert/remove cycles on the tightest cable: no lift, no wobble | Add stake solder or epoxy |

### Power and enumeration

| # | Test | Pass criteria | If it fails |
|---|---|---|---|
| 11 | **C-to-C port** | Enumerates as a USB device | CC pulldowns — check R15/R16 |
| 12 | **C-to-A port** | Enumerates as a USB device | VBUS / D+/D− path |
| 13 | **VBUS at connector** | 4.75–5.5 V | Cable or connector joint |
| 14 | **3V3 at C1** | 3.3 V ±3 % | U5 or its input |
| 15 | **1V1** | 1.1 V ±5 % | RP2350 internal regulator / L1 |

### Function

| # | Test | Pass criteria | If it fails |
|---|---|---|---|
| 16 | **Bootloader** — hold SW1 while plugging in | Appears as mass storage (`RPI-RP2`) | Chip, flash or crystal dead |
| 17 | **Flash firmware** — drag `pico_fido.uf2` | Reboots, LEDs blink | Firmware or flash |
| 18 | **FIDO** — `webauthn.io` | Registers and authenticates | USB data path |
| 19 | **SW2** | Expected action | Button or its pull-up |
| 20 | **LEDs** | Both LEDs show the expected colours | LED orientation or value |
| 21 | **Thermal** — 10 minutes running | U1 and U5 warm, not hot (>60 °C is a fail) | Expected rise is a few kelvin (`DFM-REPORT.md` §3.4) |

### Record sheet

Copy this per board so the batch is documented:

```
Board #___   Order #__________   Date ______
1 visual ____  2 VBUS-GND ____  3 3V3-GND ____  4 1V1-GND ____
5 CC1 ____ Ω   6 CC2 ____ Ω
7 C-to-C ____  8 C-to-A ____  9 overmold ____  10 retention ____
11 enum C-C ____  12 enum C-A ____  13 VBUS ___ V  14 3V3 ___ V  15 1V1 ___ V
16 boot ____  17 flash ____  18 FIDO ____  19 SW2 ____  20 LEDs ____  21 temp ____
Notes: ______________________________________________
```

If steps 1–21 pass on one board you have a working design and the other four are spares. If
something fails, the numbered step tells you which subsystem to look at before you re-spin.

---

## 14. Troubleshooting

| Symptom | Most likely cause | What to do |
|---|---|---|
| Works on a C-to-A cable, dead on C-to-C | CC pulldowns wrong or missing | Measure CC1/CC2 to GND; must be 5.1 kΩ, not 5.1 Ω |
| Dead on every cable, no enumeration | VBUS or 3V3 missing | Check steps 13/14; look for a short found in step 2 |
| Bootloader appears, FIDO does not | Firmware not flashed, or wrong build | Re-flash `pico_fido.uf2` |
| Intermittent enumeration | Cold joint on D+/D− or the ESD diode | Reflow D1 and the connector pads; check continuity to the RP2350 pins |
| Connector lifts or wobbles | Shell stakes not wetted | Add solder to all four stakes from both sides, or epoxy the rear junctions |
| Will not seat in a plug | Overmold bottoms on the board edge | Known 0.20 mm limit — try another cable; report the cable if it is a common one |
| QFN bridges | Paste release at the wrong stencil thickness | Rework under a microscope; confirm 0.10 mm foil on the next order |
| U1 hot (>60 °C) | Wrong LDO output, or a short on 3V3 | Measure 3V3; check U5 orientation |
| Crystal will not start | 15 pF caps swapped for 22 pF, or a C0G replaced by X7R | Check C19/C20 |
| Board will not fit a keyring | M2 screw not bought | Section 11 |

---

## 15. Re-ordering and scaling up

- **Re-order:** upload the same three files. Nothing in `production/` changes between orders
  unless the design does. Keep the order number so the spec can be copied exactly.
- **More boards:** raise PCB Qty and Assembly Qty together. The stencil, engineering and feeder
  fees are one-off and do not scale; the per-board cost falls.
- **Panelisation:** for volume, let PCBWay panel it (Delivery Form → panel) and keep
  "Different Design in Panel" at 1. Do not panel by hand — the 0.20 mm front-edge protrusion
  must stay a routed edge, not a v-scored one.
- **Any design change** — even a resistor value — means re-running the checks in `README.md`
  §Verification and regenerating all three production files before ordering. Do not hand-edit a
  gerber.

---

## 16. One run, one shot

If you only get one order, this is the section that matters. Everything below can still go wrong
when every field in this document is entered correctly. There are two families, and they are
handled in two different places:

- **Silent changes** the fab or assembler makes without asking — a drill size, a plating, a
  stencil, a rail. Caught by reading their DFM report and assembly drawing, and refused in
  writing **before** you pay.
- **Physical unknowns** no order can close — seating, stake retention, reflow. Caught by the
  acceptance test in section 13, on five boards instead of one.

### 16.1 Silent changes, and how to refuse them

| Risk | Why it happens on a perfect order | Fix |
|---|---|---|
| **Drills enlarged to 0.30 mm** | Their DFM may read 8:1 as "advanced" and upsize the holes to clear the flag | **Refuse.** 0.20 mm is the largest drill that keeps a 0.15 mm ring on a 0.50 mm pad: at 0.30 mm the ring is 0.10 mm, below their own 0.15 mm minimum. Pay the small-hole surcharge instead (16.4) |
| **Board made 1.2 or 2.0 mm** | Thickness stock preference, or a "for stiffness" suggestion | Refuse. 1.6 mm is fixed twice over: the 8:1 ratio, and the connector height the fit was checked at |
| **0.65 mm peg holes plated** | NPTH/PTH mix-up — the single most common drill mistake | The DFM must list them **non-plated**. Plated, a 0.65 mm peg will not enter a ~0.60 mm hole and the connector sits proud of the board — the one mistake that can end the run. Check it on the DFM, then again by dry-fitting X1 (16.3, step 4). Fix by reaming with a 0.65 mm bit — mechanical only, plating loss is irrelevant |
| **2.0 mm M2 hole plated** | Same | Cosmetic: ream to 2.0 mm |
| **Shell slots routed wider than 0.6 mm** | A router bit has a minimum width | Acceptable — the stake fillet fills the gap. Above ~1.0 mm, add epoxy at the rear joints |
| **Tabs or v-score across the USB-C end** | Panelisation is automatic and nobody looks at it | Remark 7 asks for tabs at the rear end. If the panel drawing shows them at the connector end, reply before they cut. **Never sand the front edge** — copper is 0.206 mm from it |
| **0.12 mm stencil instead of 0.10 mm** | Not every line offers 0.10 mm | Acceptable — area ratio 0.68 is a marginal pass (`DFM-REPORT.md` §2.2). Refuse 0.15 mm (0.54) |
| **X1 substituted** | Stock | **Never.** A different 16-pin USB-C has a different land pattern. Take the boards with X1 unplaced, or wait |
| **R15/R16 substituted with a taller body** | Stock | Refuse — there is only 0.28 mm clearance under the shell |
| **Parts not baked** | Default process | Assembly remark 8 asks for a J-STD-033 bake |
| **Assembly drawing shows X1 or U1 rotated** | CPL rotation convention | Fix it in the preview; that is the last free moment |

**The hole-sizing worry that is not a problem:** a 0.15 mm annular ring against a typical
±0.05–0.075 mm drill registration still leaves copper all round the hole. The 0.20 mm drill is
marginal in *aspect ratio*, not in ring width — which is why the answer to any drill question is
"keep 0.20 mm and 1.6 mm", never "make the hole bigger".

### 16.2 Physical unknowns, and the cheapest insurance

| Unknown | Why no order fixes it | Insurance |
|---|---|---|
| Receptacle seats in your cables | The 0.20 mm protrusion is the physical minimum; the front edge cannot be pulled back further without breaking copper-to-edge | Test C-to-C, C-to-A and your chunkiest overmold on board #1 (steps 7–9). There is no board-level fix if one bottoms out — only a different cable |
| Shell stakes hold on 1.6 mm | Stakes are sized for a 0.80 mm board | Stake soldering (remark 4), then epoxy at the rear joints if loose |
| QFN reflow / voiding | Depends on the assembler's profile | 0.10 mm stencil + 50 % paste; ask whether X-ray is offered as an option |
| Pads bridged under the shell | 12 pads at 0.50 mm pitch, partly hidden by the connector body | Loupe inspection at step 1. The free electrical test is **bare board only** — it proves nothing about the assembly |

### 16.3 The one-run playbook

1. **Get it in writing before paying.** One message covering: 0.20 mm drills unchanged, 1.6 mm
   thickness, 0.10 mm stencil, stakes hand-soldered both sides, no substitution on
   X1/U1/U5/U7/U8/L1/R15/R16, the 0.65 and 2.0 mm holes non-plated, rails at the rear end. If
   they answer all seven, the order is as safe as an order can be made.
2. **Cheap insurance:** ask for **5 extra bare boards** on the same order. Fabrication is a
   small fraction of the assembly price, and five bare boards let you hand-build a fallback if
   the assembler damages one.
3. **Approve the assembly drawing** against section 8. It is the last moment a rotation is free.
4. **On arrival, dry-fit X1 before anything else.** Pegs in their holes, body flat on the
   tongue, all four stakes in their slots. That one check catches the plating mistake.
5. **Continuity first (steps 2–6), then power.** Never plug in a board that beeps between VBUS
   and GND.
6. **One board at a time.** Prove board #1 end to end before touching #2. A failure on #1 with
   four untouched boards is a design answer; four boards used up on the same fault is not.

### 16.4 If their DFM refuses the 0.20 mm drill

> The 0.20 mm drills are the design minimum: 58 vias at 0.50 mm pad / 0.20 mm drill gives a
> 0.15 mm (6 mil) annular ring, which is your stated minimum. A 0.30 mm drill would leave a
> 0.10 mm ring and fail your own rule, and the pads cannot grow because the board is routed to
> 0.15 mm clearances. Please quote the small-hole / high-aspect surcharge for 0.20 mm and
> proceed at 1.6 mm thickness.

---

## 17. One-page checklist

Print this and tick as you go.

**Upload**
- [ ] `Gerber.zip` — 11 files, layers 2, 38.5 × 15 mm, min drill 0.20 mm
- [ ] `BOM.csv` — 17 lines, 17/17 matched, 43 parts
- [ ] `PickAndPlace.csv` — 43 rows, all top, rotation 0
- [ ] Nothing from `EasyEDA/` or `KiCad/` uploaded

**Fabrication**
- [ ] 2 layers, 38.5 × 15 mm, **1.6 mm**, 5 pcs
- [ ] Min track/space 0.15 mm, min hole **0.20 mm**
- [ ] **ENIG**, 1 oz copper
- [ ] Gold fingers **No**, Castellated **No**, Impedance **No**, Via in pad **No**
- [ ] Tenting vias, 100 % electrical test
- [ ] Fabrication remarks pasted (section 4)
- [ ] DFM report clean except the non-plated-hole notes
- [ ] DFM lists the 0.65 mm and 2.0 mm holes as **non-plated**
- [ ] Panel drawing: no tabs or v-score across the USB-C end

**Assembly**
- [ ] Turnkey, **top** side only, 5 boards
- [ ] BOM + CPL attached, 43 placements
- [ ] **0.10 mm** stencil requested
- [ ] Assembly remarks pasted (section 6.2), stakes hand-soldered
- [ ] R15/R16 = **5.1 kΩ**, U1/U5/X1/L1 part numbers confirmed
- [ ] No different-value substitutions
- [ ] Stakes hand-soldered both sides confirmed; MSL bake requested
- [ ] Assembly drawing approved against section 8

**After arrival**
- [ ] X1 dry-fits: both pegs enter, body flat, four stakes in their slots — **before any power**
- [ ] Visual inspection (section 12)
- [ ] Continuity: VBUS, 3V3, 1V1 all open to GND
- [ ] CC1/CC2 ≈ 5.1 kΩ to GND
- [ ] Seats in C-to-C, C-to-A, and the chunkiest overmold
- [ ] Enumerates on both cables, bootloader works, firmware runs
- [ ] Record sheet filled in for every board
