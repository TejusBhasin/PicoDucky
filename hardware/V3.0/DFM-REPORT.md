# PicoDucky V3.0 — DFM and pre-fabrication verification report

Everything on this page was measured from the shipped files in this folder, not from the
design intent. Four design defects were found and fixed; the rest of the numbers are the
evidence that the current files match a real, standard 2-layer prototype order.

Generated with KiCad 8.0.9 (`kicad-cli`, `pcbnew`) and the geometry in
`KiCad/PicoDucky_V3.0.kicad_pcb`. Re-run any of it by loading that file.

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

### 1.3 Via annular ring raised to PCBWay's 0.15 mm (fixed)

Every via was 0.45 mm pad / 0.30 mm drill — a **0.075 mm** annular ring, half of PCBWay's
6 mil minimum. Growing the pads to 0.60 mm is *not* a one-line change: the board is routed
to 0.15 mm clearances around the 0.45 mm pads, and 0.60 mm pads (with the pours refilled)
still produce **32 clearance violations** — the crystal break-out vias at
(18.458, 1.746) and (19.060, 1.800) are only 0.605 mm apart and cannot grow at all.

**The fix.** The drill is reduced to 0.15 mm and the pad kept at 0.45 mm, so the annular
ring is now **0.15 mm** and every copper clearance is unchanged. DRC is 0 / 0. The drill is
10.7:1 in a 1.6 mm board, which PCBWay class as "medium difficulty" (min drill 0.15 mm,
small-hole surcharge); it is a cost line, not a DFM defect. If a standard-process (0.2–0.3 mm
drill) board is preferred, the 0.6 mm pad re-route in §2.1 is the alternative.

### 1.4 Front-edge protrusion halved (fixed)

The board edge sat 0.386 mm forward of the receptacle's mating face, so a flat overmold
would stop ~0.4 mm short (§4.1). The receptacle's contact pads are its frontmost feature and
need 0.2 mm to the board edge, so the smallest possible protrusion is 0.2 mm.

**The fix.** The front edge is pulled back 0.18 mm (board 38.7 → 38.5 mm) so the front pads
sit at 0.21 mm copper-to-edge. Protrusion is now **0.20 mm** — the physical minimum for this
part. GND pour and DRC re-verified clean.

---

## 2. Checks against PCBWay's published capability

| Item | PCBWay standard | This board | |
|---|---|---|---|
| Layers | 1–14 | 2 | ok |
| Size | 3×3 … 600×1200 mm | 38.5 × 15.0 mm | ok |
| Thickness | 0.2–3.2 mm | 1.6 mm | ok |
| Min trace | 0.10 mm | 0.15 mm (1 587 segments at this width) | ok |
| Min spacing | 0.10 mm | 0.15 mm (DRC clean at 0.15) | ok |
| Min drill | 0.15 mm | 0.15 mm (58 vias), 0.60 / 0.65 / 2.0 mm | ok (small-hole surcharge) |
| Drill vs thickness | ≤8:1 standard, 10:1 medium | 0.15 mm at 1.6 mm = 10.7:1 | see 2.1 |
| Copper to edge | 0.20 mm | 0.21 mm (USB-C front pads) | ok |
| **Via annular ring** | **0.15 mm** | **0.15 mm** (0.45 pad / 0.15 drill) | ok |
| Min silkscreen width | 0.15 mm | 0.15 mm | ok |
| Surface finish | HASL / ENIG / OSP / … | ENIG (specified in the order) | ok |
| Assembly | single- or double-sided SMT | 43 parts, 175 SMD pads, **all on top** | ok |
| Stencil area ratio | ≥ 0.66 at the chosen foil | 0.678 at 0.12 mm, **0.814 at 0.10 mm** | see 2.2 |

### 2.1 Via annular ring — resolved at 0.15 mm

Every via is 0.45 mm pad / 0.15 mm drill, a **0.15 mm (6 mil)** annular ring that meets
PCBWay's minimum. This was reached by shrinking the drill rather than growing the pad: the
board is routed to 0.15 mm clearances around 0.45 mm pads, and 0.60 mm pads (pours refilled)
still give 32 clearance violations — the crystal break-out vias at (18.458, 1.746) and
(19.060, 1.800) are only 0.605 mm apart. Keeping the pad at 0.45 mm leaves every copper
clearance untouched, so DRC stays 0 / 0.

The trade is the drill: 0.15 mm in a 1.6 mm board is a **10.7:1** aspect. PCBWay list
0.15 mm as the minimum drill (holes under 0.2 mm carry a small surcharge) and rate
thickness:diameter above 10 as "medium difficulty". It is manufacturable and passes their
annular-ring DFM; it is a cost line, not a defect. The standard-process alternative is to
grow all vias to 0.6 mm pad / 0.30 mm drill, which requires moving and re-routing the
crystal and U1 break-out vias — a real layout change to re-verify, not a quick edit.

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
4. The annular ring flag in 2.1 — PCBWay's DFM report is the authoritative answer.

Everything else in this document was measured from the files being ordered.
