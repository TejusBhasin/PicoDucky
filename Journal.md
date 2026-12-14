# Picoducky V2

## What am I making?
I'm building a compact USB device based on the RP2350 Chip. The goal is to create a minimalist, plug and play board that connects directly to USB-A ports and acts as a HID device, or a FIDO security key (using PicoFido).
This is the second iteration of the project. Version 1 used a RP2040 and worked well overall, but there were a few issues, like the buttons being too small and hard to press without using your nails, and the board slipping out of the usb board (Not really a design fault, I ordered 1.6mm thick pcb to save on cost for the first prototype).

### My Goals For This Project
- [ ] RP2350 MCU
- [ ] Same Size As Version 1
- [ ] Bigger Buttons
- [ ] Plugs In Directly (2.0mm Thickness)
- [ ] Cool silkscreen art

## Total Time Spent: 13 Hours

# 25th May - Schematic And Rough PCB Layout

Since I already made a board using a RP2040, remaking it using a RP2350 wasn't that difficult. There were a few new things I had to take into consideration like a new circuit for the voltage regulator but other wise it was mostly the same. [RP2350 Hardware Design Guide](https://datasheets.raspberrypi.com/rp2350/hardware-design-with-rp2350.pdf) 

Now for this version I decided to spend more time on finding cheap components that were in JLCPCB's basic library. This probably took more time than making the actual schematic, but in the end the BOM was a lot more optimized than V1, I did decide to not switch out the inductor for a cheaper one because the RP2350 guide suggested it worked best with those ones. For its ldo I went with the one the guide recommended which supplies around 1A and for the flash I also went with what the guide suggested but I just used the 8mb version instead of the 16mb.

After this I moved onto designing the PCB, I usually start by making a very rough layout of where the components will be to get a rough estimate of how much space its gonna take.

**Layout Version 1** : The board was around 3 mm wider in order to fit the new voltage regulator circuitry.
![Image](https://hc-cdn.hel1.your-objectstorage.com/s/v3/dc09d04211f7b2a306ae01e217df228a8eaa9504_screenshot_2025-05-25_195733.png)

I did not like Version 1 of the layout because it had a larger footprint than PicoDuckyV1. Plus there was a lot of empty space on the board meaning this all could be compressed down into the original footprint of the V1 (15x30mm).

**Layout Version 2** : Starting to look more like what I want

![Image](https://hc-cdn.hel1.your-objectstorage.com/s/v3/2766adefe098774449c383d28f7aeecd939c7e8e_screenshot_2025-05-25_201902.png)

I flipped the RP2350 90 Degrees counterclockwise and now everything fits nicely into the footprint of the original board (15x30mm). Also switched out the places of ldo and flash storage.

### Time Spent: 6 Hours

# 26th May - Initial Routing

Started routing the board today. I first start off with the flash traces because I had to length tune them and ensure they were all almost the same length which took A LOT of time !!! . This was a major improvement over Version 1 of the PicoDucky which had its trace lengths mismatched by a lot (~20mm). The Data pins were also routed as a differential pair and were almost the same length.

*Flash Traces*
![Image](https://hc-cdn.hel1.your-objectstorage.com/s/v3/7e0440bb7effe5b3cbf83c2dbca327302a1f26ac_screenshot_2025-05-25_220956.png)

*More Routing*
![image](https://hc-cdn.hel1.your-objectstorage.com/s/v3/6f09442b047bc605848d2496de8ddfced0155489_screenshot_2025-05-25_224210.png)

### Time Spent: 2 Hours
# 27th May - Routing and Silkscreen


Finished Routing all the traces. It was a pretty boring process but here are the results.

*Finished Routing*
![img](https://hc-cdn.hel1.your-objectstorage.com/s/v3/a4db7f83dbdb0698d1b4278af4cc0bf21dfed7af_image.png)
![img](https://hc-cdn.hel1.your-objectstorage.com/s/v3/94601abdabdc3fcd2b177295dca54f8906d1e1cd_image.png)

Also added some multicolored silkscreen!!

![Image](https://hc-cdn.hel1.your-objectstorage.com/s/v3/b02472b57571703db6217dc95cbfb1936a9a4f3b_screenshot_2025-05-27_164350.png)
![image](https://hc-cdn.hel1.your-objectstorage.com/s/v3/8daf29686f81b47bbc9f174d37d758fd65bf9e19_screenshot_2025-05-27_164725.png)

### Time Spent: 3 Hours
# May 29 - Improvements

I was using the AMS1117-3.3 as the LDO which provides up to 1A of current but also takes up a lot of space on the board. Since I don't have any GPIO pins on the board, supplying 1A would be pretty overkill and useless. My plan is to use a smaller LDO which can provide up to 500mA and then also add a ESD protection diode.

![image](https://hc-cdn.hel1.your-objectstorage.com/s/v3/a340f65fe73e02907e6bf6100d26c40dca7b446f_image.png)
![image](https://hc-cdn.hel1.your-objectstorage.com/s/v3/3056a8f7d834147f8bb30b6563d0b32f8428d1f2_image.png)


After switching to a smaller LDO I feel like there is too much free space on the board, I'm contemplating switch back to the SOT-23 package for the LDO.

### Time Spent: 2 Hours


# Sometime in June 

I recieved my board!! and phew it worked first try, everything worked, nothing was shorted, it looked beautiful with ENIG.

For testing out the firmware on it I went and used https://www.picokeys.com/pico-fido/ and installed it on my picoducky and then checked it on webauthn.io

I got PCBA so no assembly pics :p 

heres the final pcb image

![img](https://hc-cdn.hel1.your-objectstorage.com/s/v3/23ab872e737496dae9e3eb95c55f73eade428b58_reee.png)

# V3.0 — Switching To USB-C

The V2.x boards plug in with PCB edge fingers acting as the USB-A plug. That works, but it
forces a 2.0 mm board so the tongue is thick enough to grip, it never fits a USB-C-only laptop,
and an edge plug wears out with use. So V3.0 keeps the whole V2.2 circuit and replaces the plug
with a real USB-C receptacle.

What changed on the board:

- **Connector**: SHOU HAN `TYPE-C16PIN` (LCSC C393939), a 16-pin USB 2.0 receptacle — 12
  contacts plus 4 shell stakes and 2 locating pegs. It sits on the same 12 mm front tongue.
- **CC pulldowns**: 5.1 kΩ on CC1 and CC2 (R15, R16). Without these a C-to-C cable sees no sink
  and never applies VBUS. USB-A has no CC pins, so this is new.
- **Grounding**: both connector ground rows (A1B12, B1A12) and the four shell stakes are tied to
  GND, bridged on the bottom layer into the V2.2 ground feed.
- **Thickness**: back to standard 1.6 mm — the 2.0 mm requirement only existed because the board
  itself was the plug.
- **Outline**: 38.5 × 15.0 mm, with the front edge trimmed 0.18 mm so the mating face protrudes
  only 0.20 mm past the board edge.
- Everything else — RP2350A, 2 MB QSPI flash, LDO, crystal, ESD diode, two RGB LEDs, two
  buttons — is carried over unchanged from V2.2.

The layout was re-drawn as a KiCad project (`hardware/V3.0/KiCad`) because the EasyEDA project
could not take the receptacle cleanly. The V3.0 EasyEDA file in `hardware/V3.0/EasyEDA` is an
abandoned draft that still uses the PCB-edge footprint — do not fabricate from it.

Checks run on the finished files: DRC and ERC both clean, the RP2350 pad-to-net map compared
against the V2.2 EasyEDA design pin by pin (identical apart from the connector), gerbers
re-plotted from the board and byte-compared, BOM and pick-and-place cross-checked against the
footprints. Manufacturing notes are in `hardware/V3.0/DFM-REPORT.md`, and the ordering
runbook is `hardware/V3.0/Turnkey-PCBWAY.md`.

Firmware needed no change: it is still a USB 2.0 full-speed device on the same two RP2350 pins,
and the CC pulldowns are hardware. The same `pico_fido.uf2` runs on a V2.2 and a V3.0 board
(see `firmware/README.md`).

Still to prove on a real board: how the receptacle sits in a USB-C port with the 0.20 mm tongue
protrusion, and whether the shell stakes solder reliably on 1.6 mm FR4 (the C393939 drawing
assumes a 0.80 mm board).

# 14th December - Standard-process vias, so a turnkey order needs no special options

The V3.0 board ordered, but not cleanly. Every via was 0.45 mm pad / 0.15 mm drill: the ring was
right (0.15 mm), the hole was not — 0.15 mm in a 1.6 mm board is a 10.7:1 aspect, outside the
fab's standard 8:1 envelope and into the small-hole / "medium difficulty" price class. That is
the kind of thing that turns a five-minute quote into an email thread about surcharges.

So the whole design moved to **0.50 mm pad / 0.20 mm drill**: a 0.15 mm ring on the fab's
smallest standard drill, exactly 8:1 in 1.6 mm. Nothing in the order is an advanced option now.

Growing every pad 0.05 mm per side was not free. The board is routed to 0.15 mm clearances, so
the larger pads opened 16 clearance violations in the dense areas — the U1 break-outs, the
crystal break-outs, the USB ESD bridge vias, a couple of ground stitches. The fix was a layout
pass rather than a size change:

- Nine vias moved, 0.05 mm to 0.30 mm. The tightest pairs (crystal and QFN break-outs) were only
  0.60 mm apart — less than one new pad.
- The USB D+/D− pair narrowed from 0.203 mm to 0.15 mm where it runs between the ESD bridge
  vias. 0.15 mm is the board's normal signal width and it clears them by 0.175 mm.
- One LED trace (BLUE1) moved 0.08 mm down so a ground stitch via has room between it and XIN.
  Deleting that via instead split a ground island — DRC reported it as an unconnected pair,
  which is exactly why the copper is checked rather than assumed.

DRC 0 violations / 0 unconnected, schematic parity 0, ERC 0. Gerbers, drill file, BOM, CPL and
both PDFs regenerated from the updated board; no component moved, so the BOM and pick-and-place
are unchanged. Numbers in `hardware/V3.0/DFM-REPORT.md` §1.3 and §2.1.

# 14th December — A no-hole variant for a one-shot order

Ordering V3.0 has one wrinkle that has nothing to do with the electronics: the board carries a
2.0 mm non-plated mounting hole, and a non-plated hole is the one thing an assembly house has to
be told about. It is not in the BOM, it is not in the CPL, and every order needs a remark
explaining that the 44th footprint is not a missing part.

So there is now a second version, `EASYMODE-NOHOLE/`: V3.0 with that hole deleted. One
footprint, one drill tool, one mask opening per side, one line of explanation — gone. What is
left is a board where all 43 footprints are parts, which is the cleanest thing to hand an
assembler.

The change is small and was made in the KiCad project rather than by editing files: delete
`SCREW1`, re-fill the pours so the ground plane is continuous where the hole's clearance ring
used to be, remove the symbol from the schematic, re-plot. Nets, tracks and placement are
untouched, so the BOM and the pick-and-place file came out byte-identical to V3.0's.

Verified on the regenerated files: DRC 0 violations / 0 unconnected / 0 footprint errors, ERC
0 / 0, 43 footprints, 175 SMD pads (unchanged), 65 nets, 1832 tracks, and a drill file down to
three tools — 0.20 mm ×58, 0.60 mm ×4 slots, 0.65 mm ×2 pegs, no 2.0 mm hit. The ground pour was
confirmed continuous over the old hole location by testing the filled polygons, not by eye.
Against V3.0's gerbers the outline, silkscreen and paste are identical, each mask has exactly
one fewer aperture, and the copper differs only at the filled ring plus a few pour vertices that
moved by ≤0.11 mm.

One thing worth knowing before removing a mounting hole: the rear tip is solid GND pour and the
nearest track is 1.65 mm from where the hole was, so a hand-drilled 2 mm hole later shorts
nothing. That is in the README, because "no hole" is a decision someone will want to reverse.

The variant carries its own doc set — README, DFM report and the full turnkey order guide — so
the folder can be handed to someone who has never seen this project.
