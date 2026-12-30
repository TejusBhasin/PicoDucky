# PicoDucky V3.0-NH — DFM and pre-fabrication verification report

Everything on this page was measured from the shipped files in this folder, not from the
design intent. The four design defects found in V3.0 carry over fixed; the rest of the numbers
are the evidence that the current files match a real, standard 2-layer prototype order.

**This is the V3.0-NH variant**: V3.0 with the 2.0 mm M2 mounting hole removed (§1.5). Every
number below was re-measured from this folder's files, not copied from V3.0.

Generated with KiCad 8.0.9 (`kicad-cli`, `pcbnew`) and the geometry in
`KiCad/PicoDucky_V3.0-NH.kicad_pcb`. Re-run any of it by loading that file.

---

## 1. What changed in this revision

### 1.1 Thermal vias no longer sit in the solder paste (fixed)

**The defect.** `U1` (RP2350A, QFN-60) had five 0.3 mm vias inside the 3.4 mm exposed pad,
with a 1:1 paste aperture over the whole pad. Paste printed over an open via barrel wicks
into the hole during reflow: five 0.3 mm × 1.6 mm barrels hold 0.57 mm³, and the pad's 1:1
paste was only ~1.4 mm³ — up to 40 % of the solder could disappear into the board, leaving
the thermal pad with voids or a starved joint. It also put the board in PCBWay's
"via in pad" process class, which is a paid extra.

**The fix.** The four vias moved from the pad centre (r ≤ 0.9 mm) to r = 2.1 mm, under the
pad's four points — still inside the exposed-pad copper, so the thermal path is unchanged
(1 oz copper over 0.5 mm), but outside the paste aperture. The mask aperture was reduced to
the same size as the paste, so the vias are **tented** (IPC-4761 Type I-b) and no solder can
reach them. No paid fab option is needed, and "Via in pad" is now genuinely **No**.

Verified: DRC 0 violations / 0 unconnected; the drill file diff is exactly five holes out,
four holes in; the pad is still connected to GND through the four vias.

### 1.2 QFN thermal-pad paste reduced to 50 % (fixed)

A 3.4 mm exposed pad printed 1:1 carries ~66× the solder volume of one perimeter pad. On a
60-pin QFN that is enough to hold the part up on a solder bed and leave the perimeter joints
thin or open — a classic first-article failure.

Paste aperture is now 2.4 × 2.4 mm = **50 % coverage** (`solder_paste_margin -0.5`), the
usual range for a QFN thermal pad. Confirmed in the plotted Gerber: the aperture changed
from `RotRect,3.400000X3.400000X315` to `RotRect,2.400000X2.400000X315`.

### 1.3 Vias moved to PCBWay's standard 0.2 mm drill (fixed)

Every via was 0.45 mm pad / 0.30 mm drill — a **0.075 mm** annular ring, half of PCBWay's
6 mil minimum. The first fix kept the 0.45 mm pad and shrank the drill to 0.15 mm: that
restored the ring, but it put the hole at **10.7:1** in a 1.6 mm board, past the 8:1 standard
envelope, into the small-hole surcharge and "medium difficulty" pricing. It ordered; it did
not order at standard process.

**The fix.** All 58 vias are now **0.50 mm pad / 0.20 mm drill** — a **0.15 mm** annular ring
and **8:1** in 1.6 mm, which is exactly PCBWay's standard envelope: 0.2 mm is their smallest
no-surcharge drill, and 1.6 mm is the thickest board they quote it on. No advanced-process
option is left in the order.

This needed a layout pass, not a size change: growing the pads 0.05 mm per side produced
**16 clearance violations** in the dense break-out areas. Nine vias moved (0.05–0.30 mm,
none by more than half a pad), the USB D+/D− pair was narrowed from 0.203 mm to 0.15 mm
where it runs between the ESD bridge vias, and the BLUE1 trace under a GND stitch via was
shifted 0.08 mm to open a 0.99 mm corridor for it. DRC is 0 violations / 0 unconnected and
schematic parity is clean. Per-via detail in §2.1.

### 1.4 Front-edge protrusion halved (fixed)

The board edge sat 0.386 mm forward of the receptacle's mating face, so a flat overmold
would stop ~0.4 mm short (§4.1). The receptacle's contact pads are its frontmost feature and
need 0.2 mm to the board edge, so the smallest possible protrusion is 0.2 mm.

**The fix.** The front edge is pulled back 0.18 mm (board 38.7 → 38.5 mm) so the front pads
sit at 0.21 mm copper-to-edge. Protrusion is now **0.20 mm** — the physical minimum for this
part. GND pour and DRC re-verified clean.

### 1.5 Mounting hole removed (this variant)

V3.0 carries a 2.0 mm non-plated hole at the rear tip of the board (`SCREW1`, for an M2
screw). V3.0-NH deletes that footprint, and with it the drill, both mask openings and the
clearance ring it cut in the ground pours.

| | V3.0 | V3.0-NH |
|---|---|---|
| Footprints | 44 | **43** |
| Parts / BOM lines | 43 / 17 | 43 / 17 — unchanged |
| Pads | 182 (175 SMD) | **181 (175 SMD)** |
| Non-plated holes | 3 | **2** — the two 0.65 mm locating pegs |
| Drill tools | 4 | **3** — 0.20 / 0.60 / 0.65 mm |
| Nets / tracks / zones | 65 / 1832 / 3 | 65 / 1832 / 3 — unchanged |
| Outline | 38.5 × 15.0 mm | 38.5 × 15.0 mm — unchanged |

The pours were re-filled after the deletion, so the ground plane is continuous where the hole's
clearance ring used to be. Against V3.0 the copper gerbers differ only at that ring plus a
handful of pour vertices that moved by ≤0.11 mm; DRC is 0 violations / 0 unconnected and the
track and net counts are identical. The BOM and the pick-and-place file are **byte-identical**
to V3.0's, because the hole was never in either.

The consequence for the order: nothing on the board is a bare hole any more, so the BOM and
the CPL cover 100 % of the footprints and there is one less drill tool for the fab to parse.
See §16 of `Turnkey-PCBWAY.md` for why that removes a failure mode.

---

## 2. Checks against PCBWay's published capability

| Item | PCBWay standard | This board | |
|---|---|---|---|
| Layers | 1–14 | 2 | ok |
| Size | 3×3 … 600×1200 mm | 38.5 × 15.0 mm | ok |
| Thickness | 0.2–3.2 mm | 1.6 mm | ok |
| Min trace | 0.10 mm | 0.15 mm (1 595 segments at this width) | ok |
| Min spacing | 0.10 mm | 0.15 mm (DRC clean at 0.15) | ok |
| Min drill | 0.2 mm (no surcharge) | 0.20 mm (58 vias), 0.60 / 0.65 mm — 3 tools | ok |
| Drill vs thickness | ≤8:1 standard | 0.20 mm at 1.6 mm = 8:1 | ok — at the limit, see 2.1 |
| Copper to edge | 0.20 mm | 0.21 mm (USB-C front pads) | ok |
| **Via annular ring** | **0.15 mm** | **0.15 mm** (0.50 pad / 0.20 drill) | ok |
| Min silkscreen width | 0.15 mm | 0.15 mm | ok |
| Surface finish | HASL / ENIG / OSP / … | ENIG (specified in the order) | ok |
| Assembly | single- or double-sided SMT | 43 parts, 175 SMD pads, **all on top** | ok |
| Stencil area ratio | ≥ 0.66 at the chosen foil | 0.678 at 0.12 mm, **0.814 at 0.10 mm** | see 2.2 |

### 2.1 Vias — standard drill, standard ring, at the aspect-ratio limit

Every via is 0.50 mm pad / 0.20 mm drill: a **0.15 mm (6 mil)** annular ring on a **0.20 mm**
hole, which is PCBWay's smallest standard drill. In a 1.6 mm board that is **8:1** — their
standard limit, and the thickest board they quote a 0.2 mm hole on. No small-hole surcharge,
no advanced-process flag.

The pad cannot simply be pushed to 0.6 mm: the board is routed to 0.15 mm clearances, and
0.6 mm pads (pours refilled) give 32 violations — the crystal break-out vias at
(18.458, 1.746) and (19.060, 1.800) were 0.605 mm apart, which is less than a 0.6 mm pad.
0.50 mm was the size that fits with a fixable violation list, so the layout moved instead:

| What changed | Why |
|---|---|
| 9 vias moved 0.05–0.30 mm | Each sat 0.001–0.05 mm short of 0.15 mm clearance against a neighbouring pad or trace at the larger pad |
| USB D+/D− narrowed 0.203 → 0.15 mm | The pair runs 0.50 mm from the opposite net's ESD bridge vias; 0.15 mm is the board's standard signal width and clears them by 0.175 mm |
| BLUE1 shifted 0.08 mm down | The GND stitch via at (24.071, −5.579) sits in a corridor between XIN and BLUE1 that was 0.913 mm wide — 0.04 mm too narrow for a 0.2 mm hole. The trace move opens it to 0.99 mm |

Verified: DRC 0 violations / 0 unconnected, schematic parity 0, and the drill file carries
58 hits on the 0.200 mm tool. The moved vias are all break-out or stitching vias; no
component moved, so the BOM and the pick-and-place file are unchanged.

### 2.2 Stencil: specify 0.10 mm

The 60 QFN pads are 0.875 × 0.20 mm. Paste release area ratio:

| Foil | Area ratio | |
|---|---|---|
| 0.15 mm | 0.543 | too low — paste will not release reliably |
| 0.12 mm (PCBWay default) | 0.678 | marginal pass |
| **0.10 mm** | **0.814** | comfortable |

Ask for a **0.10 mm** stencil for the assembly. It also trims the thermal-pad paste, which
helps 1.2.

---

## 3. Electrical simulation

### 3.1 USB-C sink detection (CC1/CC2)

`R15`/`R16` = 5.1 kΩ ±5 % from CC1/CC2 to GND — the UFP/sink value. Detection voltage seen
by the host for each of the three source pull-ups (4.75–5.5 V rail):

| Host Rp | Advertised current | V_CC here | Spec window | |
|---|---|---|---|---|
| 56 kΩ | Default USB (500/900 mA) | 0.40–0.46 V | 0.25–0.61 V | ok |
| 22 kΩ | 1.5 A | 0.89–1.04 V | 0.70–1.16 V | ok |
| 10 kΩ | 3.0 A | 1.60–1.86 V | 1.31–2.04 V | ok |

Worst-case current through a pulldown is 0.68 mA (2.3 mW in an 0402 rated 62 mW). A
C-to-C cable therefore negotiates power and a C-to-A cable works through the A-side Rp.

### 3.2 Current capacity (IPC-2221, external, 1 oz, 10 °C rise)

| Track | Width | Capacity | Actual |
|---|---|---|---|
| VBUS (narrowest) | 0.2007 mm | 0.74 A | ~36 mA (ΔT ≈ 0.01 K) |
| 3V3 (narrowest) | 0.15 mm | 0.60 A | ~34 mA |
| 1V1 | 0.2032 mm | 0.75 A | ~33 mA |

### 3.3 Power budget

RP2350A at 150 MHz ≈ 33 mA on the 1.1 V core; 3.3 V total (core input + IO + flash + 2 LEDs)
≈ 34 mA = 112 mW. `U5` (SPX3819M5-3.3) drops 1.7 V × 34 mA = **58 mW** — fine in SOT-23-5
(≈ +14 K). Total VBUS draw ≈ **35 mA, 7 % of the 500 mA USB 2.0 budget**, and well inside
the USB-C default-current advertisement the CC pulldowns request.

### 3.4 Thermal

U1 dissipates roughly 50 mW. With the four vias into the B.Cu ground plane, θJA ≈ 30–40 K/W
→ **ΔT ≈ 2–3 K above ambient**. The 50 % paste coverage in 1.2 does not change this
meaningfully; the vias, not the solder, carry the heat.

### 3.5 USB signal integrity

RP2350's USB controller is **USB 1.1 Full Speed (12 Mbit/s)** — there is no 480 Mbit/s HS
PHY, so 90 Ω differential impedance control is not applicable and correctly marked "none".
The D+/D− routes are 17.14 mm and 16.41 mm (0.73 mm skew), which is irrelevant at 12 Mbit/s
and well inside what FS tolerates. **Do not add "Impedance control" to the order.**

### 3.6 QSPI

SD0–SD3 = 14.03 / 14.04 / 14.07 / 14.09 mm — matched to 0.06 mm. SCLK is 10.18 mm (shorter,
which is harmless: it is a separate clock, and the data lines are the ones that must match).

---

## 4. Mechanical fit (CAD)

Geometry taken from the board file and the C393939 land pattern; the receptacle body and the
plug are modelled from their published dimensions.

| Quantity | Value | |
|---|---|---|
| Board | 38.5 × 15.0 mm, 1.6 mm; front neck 12.0 mm wide × 8.5 mm long | |
| Mounting hole | none — V3.0's 2.0 mm NPTH M2 hole is removed in this variant (§1.5) | |
| Pad front to board edge | 0.206 mm | |
| Receptacle mating face to board edge | 0.20 mm (board edge forward of the face — see 4.1) | |
| Receptacle side margin inside the neck | 1.50 mm each side | |
| Plug shell vs receptacle cavity | 0.045 mm per side, 0.08 mm vertical | ok |
| Plug shell above the board top | 0.83 mm | ok |
| Tallest part under the shell (R15/R16, 0402) | 0.28 mm clearance to the shell | ok |
| Plug shell tip vs receptacle rear | 0.70 mm inside the body | ok |
| **Board protrusion past the mating face** | **0.20 mm** | **minimum for this part — see 4.1** |

### 4.1 Board protrusion — reduced to the 0.20 mm minimum

The receptacle's contact pads are its frontmost feature (the metal face is essentially flush
with the pad row), and copper needs 0.2 mm to a routed edge. So the board edge can never be
pulled back closer than 0.2 mm past the pad row without breaking the copper-to-edge rule —
the protrusion cannot be zero with this part. It was 0.386 mm and is now **0.20 mm**: the
front edge is trimmed back to put the front pads at 0.21 mm copper-to-edge (board 38.7 →
38.5 mm).

At 0.20 mm the plug's overmold interference is ~0.2 × 12.0 × 1.22 mm ≈ 3 mm³ in the worst
case, and every real overmold is recessed around the shell by more than that (that recess is
what lets phones in cases plug in), so the plug stops on the receptacle flange as intended.
The shell is 6.65 mm long and the contacts engage over ~5 mm, so even a fully flat overmold
would only cost 0.2 mm of seating with no effect on the electrical connection.

**Settle it on the first article**: plug in the cables you will actually use (one C-to-C, one
C-to-A, the chunkiest overmold you own) and check for a gap at the neck.

### 4.2 Open item — shell stakes on a 1.6 mm board

The C393939 layout note says "THICKNESS 0.80MM". The stakes sit in plated through-slots
(1.7 mm front, 1.4 mm rear, 0.6 mm wide) and the two φ0.65 locating pegs are through-holes,
so the part mounts normally — but the stake legs are sized for a 0.8 mm board and will not
protrude below a 1.6 mm one. Retention then depends on the solder fillet in the slot plus the
12 pads and 2 pegs.

Mitigation, in order of cost: (a) have the assembler confirm the stakes are wetted and add a
fillet on both sides — it is in the order remarks; (b) after assembly, put a drop of epoxy at
the two rear shell/board junctions. Do not rely on the stakes alone as the mechanical anchor
if this board will be plugged in daily.

---

## 5. What is still unverified

These cannot be closed without physical boards, and no amount of checking files will close
them:

1. Receptacle fit in a real USB-C port, and the residual 0.20 mm protrusion in 4.1.
2. Stake retention on 1.6 mm FR4 (4.2).
3. Actual reflow result: QFN voiding under the thermal pad, and whether 50 % paste is right
   for your assembler's profile.
4. The 8:1 aspect ratio in 2.1 — it is exactly at PCBWay's standard limit, so their DFM
   report is the authoritative answer.

Everything else in this document was measured from the files being ordered.
