# Turning a USB-A PCB stick into a USB-C stick

![](../attachments/V3.0-hero.jpg)

PicoDucky is an RP2350 board the size of a USB stick: a security key / rubber-ducky in
38.5 × 15 mm. Up to V2.2 it plugged in the cheapest way a PCB can — the board *was* the
plug. Two edge fingers, a 2.0 mm stackup so the tongue gripped, done.

That works, and it is genuinely lovely for cost. It also has three problems that only show
up in use:

- **A USB-A edge plug only fits a USB-A port.** Every laptop made in the last five years is
  USB-C only.
- **The board has to be 2.0 mm thick.** Not for electrical reasons — so the 12 mm tongue is
  thick enough not to wobble in the port. 2.0 mm plus ENIG is a non-standard stackup, and
  fabs charge setup for it.
- **Edge fingers wear.** The copper is the contact, and it is also the thing that slides
  against the port's spring fingers every single time you plug it in.

V3.0 keeps the entire V2.2 circuit and replaces the plug with a real USB-C receptacle. This
is the write-up of what that actually cost — the electrical part is a five-minute job, the
mechanical and fab parts are not.

---

## The connector, and why 16 pins is enough

The part is a **SHOU HAN `TYPE-C16PIN`**, LCSC **C393939**: a 16-pin USB 2.0 receptacle —
12 contacts plus 4 shell stakes and 2 locating pegs, in a 6.65 mm shell.

A 24-pin USB-C connector is only needed for USB 3.x SuperSpeed and for USB-PD roles that
talk over the sideband. The RP2350 has a **USB 1.1 Full Speed (12 Mbit/s)** controller and
no high-speed PHY at all, so:

- No SuperSpeed pairs, no SBU1/SBU2.
- No 90 Ω differential impedance control on D+/D− (it is irrelevant at 12 Mbit/s; the two
  routes come out 17.14 mm and 16.41 mm, a 0.73 mm skew).
- No PD controller. The board asks for default USB current and nothing else.

The 16-pin part carries exactly what the design needs: VBUS, GND, D+, D−, and CC.

## The only new circuit: two resistors

USB-C replaced "VBUS is always 5 V" with a negotiation over the **CC** pins. A sink (a
device) signals itself by pulling each CC line down with **5.1 kΩ**. Without those two
resistors a C-to-C cable connects power and data and the host still supplies **nothing** —
the port never sees a sink and VBUS stays off. This is the single most common way a home-made
USB-C device "doesn't work", and it has nothing to do with the data lines.

So V3.0 adds `R15` and `R16`, 5.1 kΩ 0402, one on CC1 and one on CC2. What the host reads
back, across its three source pull-up values:

| Host Rp | Advertised current | Voltage on CC here | USB-C spec window |
|---|---|---|---|
| 56 kΩ | Default USB (500 / 900 mA) | 0.40 – 0.46 V | 0.25 – 0.61 V |
| 22 kΩ | 1.5 A | 0.89 – 1.04 V | 0.70 – 1.16 V |
| 10 kΩ | 3.0 A | 1.60 – 1.86 V | 1.31 – 2.04 V |

All three land inside spec, so the same board works on a laptop port, a phone charger and a
cheap C-to-A cable. Worst case the pulldown dissipates 2.3 mW in a part rated 62 mW.

Both CC lines are pulled down because a USB-C plug can be flipped. The board is still a USB
2.0 device, so flipping the cable only changes which CC line is used and which D+/D− pair
carries the data — all four data contacts are tied together in pairs (A6/B6, A7/B7), which is
what the spec requires for a device-side connector.

## Grounding a shell that isn't a plug

Both connector ground rows — `A1B12` and `B1A12` — plus all four shell stakes are tied to
GND. That is more than tidiness: the shell is the only thing between a user's fingers and the
ESD diode, so it has to be a solid ground, not a floating can.

The two rows sit on opposite sides of the connector and there is no room to route between
them on the front, so the tie is made on the **bottom layer**, bridged into the V2.2 ground
feed. Every ground connection still reaches the same pour.

![](../attachments/V3.0-pcb-top.png)
![](../attachments/V3.0-pcb-bottom.png)

## The mechanical problem nobody warns you about

This is where a USB-stick USB-C conversion actually gets hard.

A USB-C receptacle is designed to be **the port**, sitting on a board's edge with its mouth
flush with the enclosure. Here it is being used the other way round: the receptacle is the
*device*, and the board slides into a cable plug. Two dimensions then decide whether it
works.

**1. The board edge versus the mating face.** The connector's contact pads are its frontmost
copper, and copper needs 0.2 mm to a routed edge. That sets a hard floor: the board edge
cannot be closer than 0.2 mm to the pad row. The original layout had the edge 0.386 mm
forward of the pads — the board stuck out past the receptacle's mating face by nearly 0.4 mm,
which is enough for a plug's overmold to stop the stick before it seats.

The fix was to pull the front edge back 0.18 mm (board 38.7 → 38.5 mm), leaving the pads at
**0.206 mm** copper-to-edge and the board edge **0.20 mm** proud of the mating face. That is
the physical minimum for this part — it cannot be zero without breaking the copper-to-edge
rule. At 0.2 mm the worst-case overmold interference is ~3 mm³, and the contacts engage over
~5 mm, so even a completely flat overmold would cost 0.2 mm of seating and nothing
electrically.

**2. Shell stakes on a 1.6 mm board.** The C393939 drawing specifies a **0.80 mm** board.
The stakes are sized for it, so on 1.6 mm FR4 they sit in their plated slots but do not
protrude underneath. Retention then comes from the solder fillet in the slots plus the 12
contact pads and the two φ0.65 locating pegs. That is probably fine for a key you leave in a
port; it is not fine for something plugged in daily. The mitigation is in the assembly
remarks (confirm the stakes are wetted, fillet both sides), with a drop of epoxy at the rear
shell/board junctions as the belt-and-braces option.

## The layout had to leave EasyEDA

V2.x was drawn in EasyEDA. The USB-C conversion is where that stopped working: the receptacle
needs 12 fine-pitch pads at 0.5 mm pitch, four through-slots and two non-plated pegs placed to
a mechanical drawing, and the footprint has to be exactly right because the part's front pads
are the datum for the whole board edge. Rather than fight it, V3.0 was re-drawn as a **KiCad 8
project** (`hardware/V3.0/KiCad`). That is now the authoritative design; the EasyEDA file in
the repo is an abandoned draft that still has the PCB-edge footprint and must not be
fabricated.

The layout itself is carried over — same placement, same 2-layer style, same 0.15 mm design
rules — because there was no reason to re-do a working board. Only the front 10 mm changed.

## Three fab problems, and how they were closed

Every one of these was found by measuring the files rather than by reading the design, and all
three are the kind of thing that shows up as a paid option or a bad first article.

**Thermal vias inside the paste aperture.** The RP2350's 3.4 mm exposed pad had five 0.3 mm
vias in the middle, with a 1:1 paste aperture over the whole pad. Paste printed over an open
barrel wicks into the hole during reflow — five barrels hold ~0.57 mm³ against ~1.4 mm³ of
paste, so up to 40 % of the solder can vanish. It also puts the board in the fab's paid
"via in pad" process class. The vias moved out to r = 2.1 mm, still inside the pad copper but
outside the paste aperture, and the mask aperture shrank to match so they are tented. Thermal
path unchanged, solder wicking impossible, "via in pad" now genuinely No.

**1:1 paste on a 60-pin QFN.** A 3.4 mm pad printed 1:1 carries ~66× the solder of one
perimeter pad — enough to hold the part up off its pads and leave the perimeter joints thin.
The aperture is now 2.4 × 2.4 mm, 50 % coverage, the usual number for a QFN thermal pad.

**Vias that were half the fab's minimum annular ring.** Every via was 0.45 mm pad / 0.30 mm
drill — a 0.075 mm ring, half of the 6 mil minimum. Growing the pads to 0.6 mm is the obvious
fix and it does not work: the board is routed to 0.15 mm clearances around 0.45 mm pads, and
0.6 mm pads produce 32 clearance violations, with the crystal break-out vias only 0.605 mm
apart. The first attempt shrank the drill instead — 0.45 / 0.15 mm — which restored the ring
but put the hole at 10.7:1 in a 1.6 mm board, past the 8:1 standard envelope and into a
small-hole surcharge.

The version that ships is **0.50 mm pad / 0.20 mm drill**: a 0.15 mm ring, a 0.2 mm hole —
the fab's smallest standard drill — and exactly 8:1 in 1.6 mm. That is inside the standard
process, with no surcharge and no advanced option. It cost a layout pass rather than a size
change: nine vias moved by 0.05–0.30 mm, the USB pair narrowed to 0.15 mm where it squeezes
past the ESD bridge vias, and one LED trace nudged 0.08 mm to open a corridor for a ground
stitch via. All of it re-verified at DRC 0 / 0.

One more, unrelated to the connector but worth saying: the QFN's 0.875 × 0.20 mm pads only
release paste reliably at a **0.10 mm stencil** (area ratio 0.81, against 0.68 for the fab's
default 0.12 mm and 0.54 for 0.15 mm). It is a line in the order, and it is easy to forget.

## Verifying the files before paying for boards

Gerbers are not the design — they are a rendering of it, and the usual failure mode is that
the two drift apart. Everything below was re-run against the committed files:

| Check | Result |
|---|---|
| DRC (KiCad 8.0.9) | 0 violations, 0 unconnected pads, 0 footprint errors |
| ERC | 0 errors, 0 warnings |
| Gerbers + drill re-exported from the board | all 11 files identical to `production/Gerber.zip` except the creation-date line |
| BOM vs board | 43 assembled refs, no missing or extra (the 44th footprint is the M2 hole) |
| Pick-and-place vs board | all 43 positions match the footprint origins within 0.01 mm, all values match |
| Vias | 58 × 0.50 / 0.20 mm, annular ring 0.15 mm, 8:1 in 1.6 mm |
| Drills | 0.20 mm ×58, 0.60 mm ×4 plated shell slots, 0.65 mm ×2 NPTH pegs, 2.0 mm ×1 NPTH |
| Connector nets | CC1/CC2 → R15/R16 5.1 kΩ → GND; VBUS on A4B9/B4A9; D+/D− on A6/B6, A7/B7; A1B12, B1A12, SH1–4 → GND |
| Board | 38.52 × 15.00 mm, 2 layers, 1.6 mm, 12.0 mm front neck |
| Front pads to board edge | 0.206 mm |

The two checks that matter most are the boring ones: the gerbers are byte-identical to what
was ordered, and DRC/ERC are clean on the file that produced them. A clean DRC on a board
that is not the board you ordered is worth nothing.

## Firmware: nothing

V3.0 is still a USB 2.0 Full Speed device on the same two RP2350 pins, through the same 27 Ω
series resistors and the same USBLC6-2SC6 ESD diode. The CC pulldowns are hardware and the
RP2350 has no CC pins to drive. The same `pico_fido.uf2` runs on a V2.2 board and a V3.0
board, and the pin map is unchanged.

## What only a real board can answer

Three things, and no amount of file checking closes them:

1. **Does it seat?** Plug in the cables you actually use — one C-to-C, one C-to-A, and the
   chunkiest overmold you own — and look for a gap at the neck. The 0.20 mm protrusion is the
   physical minimum, so this is the one place the design has no margin left.
2. **Do the stakes hold?** They were sized for a 0.80 mm board and this is 1.6 mm.
3. **Does the QFN reflow cleanly?** Whether 50 % paste coverage is right for a given
   assembler's profile is a first-article question, not a spreadsheet question.

Everything else — the CC negotiation, the grounding, the annular ring, the paste — is
arithmetic that is already done.

## Files

- `hardware/V3.0/KiCad/` — the KiCad 8 design (board, schematic, rules, PDFs)
- `hardware/V3.0/production/` — gerbers, drill file, BOM, pick-and-place
- `hardware/V3.0/DFM-REPORT.md` — the measured DFM, electrical and mechanical numbers
- `hardware/V3.0/Turnkey-PCBWAY.md` — every field to fill in on the order form
