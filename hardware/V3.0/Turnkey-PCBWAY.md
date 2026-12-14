# PicoDucky V3.0 — PCBWay turnkey order, click by click

This is the ordering runbook: every field on PCBWay's quote and assembly forms, what to type
or tick, and why. Follow it top to bottom and you will not have to guess at a single option.

Numbers in this document come from `DFM-REPORT.md`; the design itself is described in
`README.md`. Field labels drift slightly as PCBWay updates the page — if a label is not
word-for-word identical, the surrounding group and the value are still right.

---

## 0. Before you open the browser

Upload exactly three files, all in `production/`:

| File | Goes to |
|---|---|
| `Gerber.zip` | PCB fabrication |
| `BOM.csv` | Assembly — parts |
| `PickAndPlace.csv` | Assembly — positions |

Facts you will be asked for: **2 layers, 38.5 × 15.0 mm, 1.6 mm, 43 placed parts, all on the top
side, 17 unique BOM lines, every line has an LCSC part number.**

Two things are worth knowing before you start:

- **You get 5 boards, not 1.** PCBWay's minimum for a 2-layer prototype is 5 pieces, so a
  first-article build is five attempts at the same design. That is the answer to "I only get
  one chance": order the minimum, test all five, and only then order more.
- **Nothing here is irreversible until you click "Place Order"**, and the DFM report they run
  on upload is free. Use it.

---

## 1. Get the fabrication quote

1. Go to **pcbway.com → PCB Prototype / "Quote Now"** (`pcbway.com/orderonline.aspx`).
2. Click **Add Gerber file** (or drag `Gerber.zip` onto the drop zone).
3. Wait for "Gerber file uploaded successfully" — PCBWay parses the outline, layers, drills
   and minimum features. The page fills in **Dimensions 38.5 × 15 mm** and **Layers 2**
   by itself. If either is wrong, stop: the zip is wrong, not the form.
4. Leave **"Quote Now (calculate price)"** for after the table below — some options change
   the price and you want to see it once, with everything set.

---

## 2. PCB specification — every field

Set these. Anything not listed, leave at PCBWay's default.

| Group | Field | Set to | Why |
|---|---|---|---|
| Basics | **Base Material** | FR-4 | Standard, cheapest, adequate |
| Basics | **Layers** | 2 | Auto-detected; confirm |
| Basics | **Dimensions** | 38.5 × 15 mm | Auto-detected; confirm. Do not scale |
| Basics | **PCB Qty** | 5 | Minimum. This is your first-article batch |
| Basics | **Board Thickness** | 1.6 mm | Matches the design. The 0.2 mm vias are exactly 8:1 in 1.6 mm — do not thicken the board |
| Basics | **Min Track/Spacing** | 6/6 mil (0.15/0.15 mm) | The board's true minimum; picking smaller costs more for nothing |
| Basics | **Min Hole Size** | **0.2 mm** | All 58 vias are 0.2 mm — PCBWay's smallest standard drill, so there is no small-hole surcharge |
| Basics | **Gold Fingers** | No | There is no edge connector — the USB-C is a receptacle |
| Basics | **Surface Finish** | **ENIG (Immersion gold)** | The receptacle's 12 pads and the buttons see wear; HASL works but oxidises and is not flat enough for the 0.5 mm-pitch pad row |
| Basics | **Copper Weight** | 1 oz | Design assumption for the current and thermal numbers |
| Basics | **Soldermask Color** | Green, matte black, or any | Cosmetic only |
| Basics | **Silkscreen Color** | White on green / white on black | Cosmetic only. Keep 0.15 mm minimum width — the board is already at that limit |
| Advanced | **Different Design in Panel** | 1 | One design in the panel |
| Advanced | **Delivery Form** | Single PCB | No panelisation wanted |
| Advanced | **Panel By** / **Route Process** | Panel as PCBWay prefer | They will add rails; the outline is already the finished shape |
| Advanced | **Board Outline Tolerance** | ±0.2 mm (standard) | |
| Advanced | **Castellated Holes** | No | |
| Advanced | **Impedance Control** | **No** | RP2350's USB is Full Speed (12 Mbit/s). 90 Ω differential is not applicable. Ticking this adds cost and a question you do not need |
| Advanced | **Via in Pad** | **No** | The thermal vias were moved out of the paste aperture on purpose — see `DFM-REPORT.md` §1.1. This is the box that saves the money and the wicking |
| Advanced | **Via Process** | **Tenting vias** | Every via is 0.2 mm and fully tented — no solder can get in, and the U1 thermal vias stay under mask |
| Advanced | **Remove Product No.** | Yes (recommended) | Otherwise an order number is etched into the silkscreen. If you want the order code for traceability, set No |
| Advanced | **Paper between PCBs** | No | |
| Advanced | **Electrical Test** | 100 % (default, free) | Fly-probe test on every board. Do not turn this off |
| Advanced | **Board Type / Special process** | none | No half-holes, no blind/buried, no back-drill, no semi-flex |

Then click **Calculate / Quote Now**. Expect a base price in the low single-digit dollars
plus shipping, before assembly.

---

## 3. Order remarks — paste this

There is a remarks / notes box on the quote page and again at checkout. Paste this verbatim
(the bracket is the only thing you may need to edit):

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
```

---

## 4. Read the DFM report before you pay

PCBWay runs a free DFM check on the uploaded Gerbers. Open it and confirm only these appear:

- Nothing on the drill side. 0.2 mm is their smallest standard hole and 8:1 is their standard
  aspect limit, so no small-hole or high-aspect-ratio surcharge should appear at all. If one
  does, the zip is not this design.
- Anything about the 0.65 mm non-plated holes — expected (locating pegs).

Anything else — a short, a minimum-spacing violation, a missing outline, a drill smaller
than 0.2 mm — means the uploaded zip is not the one in this repository. Stop and re-upload
rather than "fixing" it in their web editor.

---

## 5. Add assembly (turnkey)

Still on the same quote page, switch to the **PCB Assembly** tab / click **"Add assembly"**.

| Group | Field | Set to | Why |
|---|---|---|---|
| Assembly | **Turnkey** (not "consigned", not "both") | Turnkey | Every BOM line has an LCSC number, so PCBWay sources everything |
| Assembly | **Assembly Side** | **Top** | All 43 placements are on the top; there is nothing on the bottom |
| Assembly | **Assembly Qty** | 5 | Match the PCB quantity |
| Assembly | **Tooling Holes** | "Added by PCBWay" (default) | Do not add tooling holes to the design — there is no room and no need |
| Assembly | **BOM file** | `BOM.csv` | |
| Assembly | **Pick and Place / CPL file** | `PickAndPlace.csv` | |
| Assembly | **Stencil** | 0.10 mm foil, if the form offers a thickness | The QFN pads are 0.2 mm wide; 0.12 mm is marginal, 0.15 mm will not release — see `DFM-REPORT.md` §2.2 |
| Assembly | **Function Test** | No | Not offered for this; test it yourself (section 9) |
| Assembly | **Conformal Coating** | No | |
| Assembly | **Confirm parts placement** | Yes — required | This is the manual review step, see section 6 |

### 5.1 Assembly remarks — paste this too

```
Assembly notes:
1) Single side (top), 43 placements.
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
6) Please report any part substitution before building.
```

---

## 6. Map the parts and check the preview

1. PCBWay parses `BOM.csv` (17 lines, `Designator, Qty, Comment, Footprint, LCSC,
   Manufacturer Part`) and matches every line to an LCSC part. Confirm **17/17 matched** and
   that the total part count reads **43** (the board has 44 footprints; the 44th is the
   bare M2 mounting hole, `SCREW1`, which is correctly absent from both files).
2. Check these five lines character by character — a wrong value here is the classic
   first-article failure:

   | Ref | Must be | LCSC |
   |---|---|---|
   | R15, R16 | **5.1 kΩ** — not 5.1 Ω | C25905 |
   | U1 | RP2350A, QFN-60 | C42411118 |
   | U5 | SPX3819M5-3.3 (3.3 V LDO) | C20617301 |
   | X1 | TYPE-C16PIN (SHOU HAN) | C393939 |
   | L1 | AOTA-B201610S3R3 (3.3 µH) | C42411119 |

3. If a part is out of stock, **do not accept a substitute with a different value**. Accept a
   different *manufacturer* of the same value/package only, and only for passives.
4. Open the **assembly preview** (2D placement drawing) and check the four parts whose
   rotation is not obvious from a rectangular body:
   - **X1** — the 12-pad row must face the board's front edge.
   - **U1** — pin 1 at the corner marked on the silkscreen (the package is rotated 45°).
   - **D1** (SOT-23-6) — pin 1 dot matches the silkscreen.
   - **LED1 / LED2** (4-pin LED) — pin 1 marking matches the silkscreen.
   If a part is rotated 90/180°, use the preview's rotate control; do not re-upload the CPL
   with edited coordinates unless you are sure of the frame.

### 6.1 Coordinate frame, if their uploader complains

`PickAndPlace.csv` is millimetres, Y up, in the same frame as the Gerbers (the board is not
centred on the origin). If the preview shows everything mirrored or offset:

- **Mirrored in Y** → invert the sign of the Y column only.
- **Offset** → the uploader is re-centring; tell it not to, or re-export the CPL from KiCad
  with the same origin.

Do not re-centre by hand; that is how a whole panel ends up off by the board's half-width.

---

## 7. Checkout

1. Confirm the parts total and the assembly price; expect a one-off part/feeder fee for the
   Extended parts (U1, U5, U7, U8, D1, L1, the LEDs, R2/R3).
2. Shipping: for a first article, the cheapest trackable option is fine — you are testing a
   design, not shipping a product.
3. Pay, then wait for the **"assembly confirmation"** email. PCBWay sends a rendered assembly
   drawing for approval; compare it against section 6 before approving.
4. If they email about the 0.2 mm drills or ask to thicken the board (section 3, remark 1),
   reply: *"Please keep the 0.2 mm drills and the 1.6 mm thickness as drawn — the vias are
   exactly 8:1 and the annular ring depends on that. If you see a small-hole or aspect-ratio
   surcharge, quote it and proceed."*

---

## 8. While you wait — order the one part that is not on the board

The M2 screw is not in the BOM (the hole is bare). Buy M2 × 4 mm machine screws separately if
you plan to mount the board.

---

## 9. First-article acceptance test

Do this on all five boards, in this order. Record the results — this is the data that turns
"it works" into "it is verified".

**Before power**

1. **Visual**: no solder bridges on the QFN's 60 pins, no tombstoned 0402s, the USB-C shell
   seated flat with all four stakes wetted on both sides.
2. **Continuity (DMM, beep mode)**: VBUS (A4B9/B4A9) to GND — **must be open**. 3V3 to GND —
   open. 1V1 to GND — open. If any beeps, stop; do not plug it in.
3. **Resistance**: CC1–GND and CC2–GND should each read **≈5.1 kΩ**; anything near 0 Ω or
   open means R15/R16 is wrong or missing. This single measurement catches the most common
   USB-C conversion mistake.

**Mechanical** (the two things files cannot prove — `DFM-REPORT.md` §4)

4. **Fit**: plug in a **C-to-C** cable and a **C-to-A** cable. Both must seat with no gap at
   the neck and no rock. Note any cable whose overmold bottoms out on the board edge — that
   is the 0.20 mm protrusion.
5. **Retention**: 20 insert/remove cycles on the tightest cable. The receptacle must not lift
   or wobble. If it does, the shell stakes need more solder or a drop of epoxy.

**Power and enumerate**

6. Plug into a **C-to-C** port (this is the test that only works if the CC pulldowns are
   right) and into a **C-to-A** port. Both must enumerate as a USB device.
7. Measure VBUS at the connector: 4.75–5.5 V. Measure 3V3 at C1: 3.3 V ±3 %. Measure 1V1:
   1.1 V ±5 %.

**Function**

8. Hold **SW1** while plugging in → the RP2350 must appear as a USB mass-storage device
   (`RPI-RP2` / UF2 bootloader). This proves the chip, flash and crystal are all alive.
9. Flash the firmware, then check it enumerates as the HID/FIDO device on `webauthn.io`.
10. Press **SW2** → the expected action. Check both LEDs.
11. Let it run 10 minutes and touch U1 and U5: warm is fine, hot (>60 °C) is not. Expected
    rise is a few kelvin (`DFM-REPORT.md` §3.4).

If 1–11 pass on one board, you have a working design and the remaining four are spares. If
something fails, the numbered step tells you which subsystem to look at before you re-spin.

---

## 10. Cost of getting it wrong, ranked

| Mistake | Consequence | Guard |
|---|---|---|
| 5.1 Ω instead of 5.1 kΩ on CC | No VBUS on a C-to-C cable | Section 6, step 2 + test step 3 |
| Accepting a substituted regulator/flash | Dead or unstable board | Section 6, step 3 |
| Enlarging the QFN paste aperture back to 1:1 | QFN floats, open perimeter joints | Assembly remark 3 |
| Accepting a thicker board "for stiffness" | 0.2 mm vias go from 8:1 to 10:1, outside the standard envelope | Section 2, Board Thickness + Section 7, step 4 |
| Silkscreen over pads | Solderable-looking but unreliable joints | None needed — DRC covers it |
