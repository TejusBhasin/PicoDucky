# PicoDucky V3.0 — DFM and pre-fabrication verification report

Everything on this page was measured from the shipped files in this folder, not from the
design intent. Two design defects were found and fixed; the rest of the numbers are the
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

---

## 2. Checks against PCBWay's published capability

| Item | PCBWay standard | This board | |
|---|---|---|---|
| Layers | 1–14 | 2 | ok |
| Size | 3×3 … 600×1200 mm | 38.7 × 15.0 mm | ok |
| Thickness | 0.2–3.2 mm | 1.6 mm | ok |
| Min trace | 0.10 mm | 0.15 mm (1 587 segments at this width) | ok |
| Min spacing | 0.10 mm | 0.15 mm (DRC clean at 0.15) | ok |
| Min drill | 0.15 mm | 0.30 mm (58 vias), 0.60 / 0.65 / 2.0 mm | ok |
| Drill vs thickness | 0.3–0.35 mm → max 3.2 mm | 0.30 mm at 1.6 mm | ok |
| Copper to edge | 0.20 mm | 0.32 mm (SW1 pad 1) | ok |
| **Via annular ring** | **0.15 mm** | **0.075 mm** (0.45 pad / 0.30 drill) | **see 2.1** |
| Min silkscreen width | 0.15 mm | 0.15 mm | ok |
| Surface finish | HASL / ENIG / OSP / … | ENIG (specified in the order) | ok |
| Assembly | single- or double-sided SMT | 43 parts, 175 SMD pads, **all on top** | ok |
| Stencil area ratio | ≥ 0.66 at the chosen foil | 0.678 at 0.12 mm, **0.814 at 0.10 mm** | see 2.2 |

### 2.1 Open item — via annular ring is half of PCBWay's minimum

Every via on the board is 0.45 mm pad with a 0.30 mm drill, i.e. a **0.075 mm (3 mil)**
annular ring. PCBWay's standard process specifies **0.15 mm (6 mil)**. With their drill
position tolerance of ±0.075 mm, the ring can be consumed on one side — "breakout".

This is a *pre-order* flag, not a silent yield killer: PCBWay's free DFM check reports it
before you pay, and they will either build it with a small surcharge or ask you to revise.
Options, cheapest first:

1. **Send it as-is and expect the flag.** Ask for it in the order remarks (wording in
   `Turnkey-PCBWAY.md`). Prototype vias at this size are made every day; a breakout on a
   stitching via does not disconnect anything.
2. **Revise to 0.6 / 0.3 mm vias** (0.15 mm ring). This is *not* a one-line change: the
   board is routed with 0.15 mm clearances sized around 0.45 mm vias, and growing all 58
   vias produces 32 clearance violations, two of them near-shorts (the crystal vias at
   (18.458, 1.746) and (19.060, 1.800) are only 0.605 mm apart). It needs those vias moved
   and re-routed, which is a real layout change and should be re-verified, not rushed.

Recommendation: order the first article as-is (option 1). If it works, spend the layout
effort on option 2 before any batch.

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
| Board | 38.7 × 15.0 mm, 1.6 mm; front neck 12.0 mm wide × 8.7 mm long | |
| Pad row to board edge | 0.386 mm | |
| Receptacle mating face to board edge | 0.40 mm (recessed — no overhang, good for assembly) | |
| Receptacle side margin inside the neck | 1.50 mm each side | |
| Plug shell vs receptacle cavity | 0.045 mm per side, 0.08 mm vertical | ok |
| Plug shell above the board top | 0.83 mm | ok |
| Tallest part under the shell (R15/R16, 0402) | 0.28 mm clearance to the shell | ok |
| Plug shell tip vs receptacle rear | 0.70 mm inside the body | ok |
| **Board protrusion past the mating face** | **0.40 mm** | **see 4.1** |

### 4.1 Open item — the board sticks out 0.40 mm past the connector's mating face

The board's front edge is 0.40 mm forward of the receptacle's metal face. The plug's overmold
is 12.35 × 6.5 mm and lands on that face, so if an overmold's front face were perfectly flat
it would hit the neck: 0.40 × 12.0 × 1.22 mm = 5.9 mm³ of interference.

In practice every real overmold is recessed around the shell (that is what lets phones in
cases plug in), so the plug stops on the receptacle flange as intended. Consequences and how
to settle it:

- Worst case the plug seats 0.40 mm short. The shell is 6.65 mm long and the contacts engage
  over ~5 mm, so the electrical connection is unaffected.
- **Settle it on the first article**: plug in the three or four cables you will actually use
  (one C-to-C, one C-to-A, the chunkiest overmold you own) and look for a gap at the neck.
- If a cable does bottom out, the fix is a 0.4 mm × 9.4 mm relief notch in the front edge —
  a routing change, not a re-spin of the circuit.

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

1. Receptacle fit in a real USB-C port, and the 0.40 mm protrusion in 4.1.
2. Stake retention on 1.6 mm FR4 (4.2).
3. Actual reflow result: QFN voiding under the thermal pad, and whether 50 % paste is right
   for your assembler's profile.
4. The annular ring flag in 2.1 — PCBWay's DFM report is the authoritative answer.

Everything else in this document was measured from the files being ordered.
