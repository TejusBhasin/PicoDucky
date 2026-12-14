# PicoDucky

PicoDucky is a minimalist, USB-stick-style RP2350 board designed for use as a security key or rubber ducky.

![](attachments/V3.0-hero.jpg)

The current revision is **V3.0 (USB-C)**, with its source files in `/hardware/V3.0`. Earlier revisions (V1.0 – V2.2, USB-A plug) are kept in `/hardware`.

There is also a **no-mounting-hole variant** in [`EASYMODE-NOHOLE/`](EASYMODE-NOHOLE/README.md): the same V3.0 board with the 2.0 mm M2 hole removed, which makes the manufacturing order simpler (three drill tools, and every footprint on the board is a part).

## Table of Contents

- [Overview](#picoducky)
- [Quick Start](#quick-start)
- [Hardware](#hardware)
	- [Pinout](#pinout)
	- [Schematic](#schematic)
	- [PCB](#pcb)
	- [BOM/Reproduction](#bomreproduction)
- [Firmware](#firmware)
- [Changelog](#changelog)
- [License](#license)

## Quick Start

To get started and use it as a security key
1. Hold the boot button on the board while plugging in the USB-C cable (the button has a `B` mark beside it).
2. The board will appear as a mass storage device.
3. Drag and drop the `pico_fido.uf2` file from `/firmware` onto the device.

The board will reboot, and the LEDs on the board should blink. It's now ready to be used as a FIDO security key.

You can head over to [webauthn.io](https://webauthn.io/) to test out your key.

Additional documentation can be found on [picoducky.rudymakes.com/docs](https://picoducky.rudymakes.com/docs)

How the USB-C conversion was done — what it took, what it broke, and what was measured before
ordering — is written up in [`articles/usb-c-conversion.md`](articles/usb-c-conversion.md).

## Hardware

### Pinout

![](attachments/V3.0-pinout.png)

Drawn from the V3.0 board: USB-C receptacle on the left, RP2350 in the middle, buttons and LEDs on the right. Pin functions are unchanged from V2.2 — only the USB connector differs. The exact RP2350 pin numbers and GPIOs are tabulated in [`firmware/README.md`](firmware/README.md#board-pin-map).

### Schematic

![](attachments/V3.0-schematic.png)

### PCB

V3.0 front and back. Every part is on the front side; the back carries the ground pour and the board marking.

<p align="center">
	<img src="attachments/V3.0-pcb-top.png" width="49%" alt="PicoDucky V3.0 front — USB-C receptacle on the left, RP2350 in the centre, buttons and LEDs on the right">
	<img src="attachments/V3.0-pcb-bottom.png" width="49%" alt="PicoDucky V3.0 back — ground pour and board marking">
</p>

All three images are rendered from the design in `/hardware/V3.0/KiCad`. The project carries no
3D models, so the component bodies in the renders are library stand-ins and the USB-C shell is an
approximation of the `TYPE-C16PIN`. They were rendered before the last front-edge trim (0.18 mm)
and the via resize — neither is visible at render scale; the exact geometry is in the
gerbers and `hardware/V3.0/KiCad/PicoDucky_V3.0-PCB.pdf`.

### BOM/Reproduction

The BOM and gerber files can be found under `/hardware/{revision}/production`

For V1.0 – V2.2 the board plugs in with USB-A PCB edge fingers, so set the board thickness to 2.0mm to ensure it fits snugly in a USB A port. V3.0 uses a USB-C receptacle instead and the standard 1.6mm thickness is fine. Getting ENIG finish is still recommended as it doesn't oxidize and wears less over time. V3.0 ships ready-to-order gerbers, BOM and pick-and-place files in `hardware/V3.0/production`, and the design itself is the KiCad project in `hardware/V3.0/KiCad` (see `hardware/V3.0/README.md` and `hardware/V3.0/Turnkey-PCBWAY.md`).

Do note that having 2.0mm and ENIG together will lead to high setup fees from your PCB fab and will be expensive. For reference getting the minimum order quantity of 5 PCBs and 2 assembled PCBs from JLCPCB with 2.0mm thickness and ENIG costs around $100.

## Firmware

This board uses [Pico Fido](https://github.com/polhenarejos/pico-fido) by [Pol Henarejos](https://github.com/polhenarejos) with slight modifications such as updating the status LED pin number for the board. The ready-to-flash image is `firmware/pico_fido.uf2`.

The USB-C conversion needs no firmware change: V3.0 is still a USB 2.0 full-speed device on the same two RP2350 pins, and the CC pulldowns that make a C-to-C cable work are on the board. The same firmware runs on a V2.2 (USB-A) and a V3.0 (USB-C) board. Board pin map, rebuild and flashing notes are in [`firmware/README.md`](firmware/README.md).

## Changelog

#### V3.0
- Replaced the USB-A PCB edge plug with a USB-C receptacle (SHOU HAN TYPE-C16PIN, USB 2.0, 16-pin, LCSC C393939)
- Added 5.1 kΩ pulldowns on CC1/CC2 so the board works with C-to-C cables
- Shield tied to GND; board thickness can now be the standard 1.6mm
- Same RP2350, flash, LDO and firmware as V2.2
#### V2.2
- Switched down the external flash from 8mb to 2mb to optimize cost
#### V2.1
- Switched down to a 8mb flash for smaller footprint
- Added a 2mm hole for keychains
- Switched back to using 2 RGB LEDs
- Optimized layout and routing compared to previous versions
#### V2.0
- Switched to the RP2350
- Used smaller SOT-23-5 LDO
- Switched to using 2 bigger buttons
- 1 Green Status LED
- Added ESD protection on USB lines
#### V1.0
First ever version
- Used the RP2040
- 16mb external flash
- Chonky SOT-223 footprint LDO
- 3 tiny buttons (very hard to click)
- 2 RBG LEDs

---
## License

This project is licensed under the CERN Open Hardware Licence Version 2 Weakly Reciprocal [(CERN OHL W)](LICENSE)