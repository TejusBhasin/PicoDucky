# PicoDucky Firmware

| Path | What it is |
|---|---|
| `pico_fido.uf2` | Ready-to-flash Pico FIDO image built for this board (RP2350A / `pico2`, 2 MB flash). This is the one to flash. |
| `flash_nuke.uf2` | Raspberry Pi flash nuke — erases the QSPI flash so the board comes up as a blank mass-storage device. |
| `pico-fido/` | Submodule tracking upstream [pico-fido](https://github.com/polhenarejos/pico-fido) v7.6, for reference and rebuilding. |

## Flashing

1. Hold the boot button (the one marked `B`, `SW1`) while plugging the board into a USB-C port
   or cable. It enumerates as a mass-storage device named `RP2350`.
2. Drag `pico_fido.uf2` onto it. The board reboots and the LEDs blink; it is now a FIDO key.
3. To wipe the device, flash `flash_nuke.uf2` the same way, then flash `pico_fido.uf2` again.

## Does the USB-C change need new firmware?

No. V3.0 replaces the USB-A PCB edge plug with a USB-C receptacle, but the board is still a
USB 2.0 full-speed device on the same two RP2350 pins (`USB_DM` / `USB_DP`, 27 Ω series
resistors, USBLC6-2SC6 ESD). Everything that differs is on the board:

- CC1/CC2 are pulled down with 5.1 kΩ (R15/R16), so a C-to-C cable sees a sink and applies
  VBUS. RP2350 has no CC pins and no firmware role in this.
- VBUS is tied to both connector rows (A4B9 / B4A9). There is no PD negotiation to implement.
- No VBUS-sense or power-switch GPIO exists on either revision, so nothing changed there.

The same `pico_fido.uf2` runs on a V2.2 (USB-A) and a V3.0 (USB-C) board.

## Board pin map

Verified against both the V2.2 EasyEDA netlist and the V3.0 KiCad board — the RP2350 wiring
is identical between the two revisions; only the USB connector differs.

| Function | RP2350 pin | GPIO |
|---|---|---|
| LED1 red / green / blue | 31 / 32 / 33 | GPIO19 / GPIO20 / GPIO21 |
| LED2 red / green / blue | 16 / 17 / 18 | GPIO12 / GPIO13 / GPIO14 |
| Button `SW2` (`BTN`) | 15 | GPIO11 |
| Boot button `SW1` | 60 | `QSPI_SS` (BOOTSEL) |
| USB D− / D+ | 51 / 52 | `USB_DM` / `USB_DP` |
| QSPI flash | 55–60 | `QSPI_SD3` … `QSPI_SS` |

The LEDs are common-anode RGB with a 1 kΩ resistor per channel, so a channel lights when its
GPIO is driven **low**.

pico-fido's stock LED driver (`led_pico`) drives a single GPIO, so even a correct build lights
only one channel of one LED. A stock `pico2` build points that driver at `PICO_DEFAULT_LED_PIN`
(GPIO25), which is unconnected on this board — pin 37 has no net — so it blinks nothing. The
shipped `pico_fido.uf2` is a PicoDucky build (it reports the USB product string `PicoDucky`)
with the LED pin remapped to the board.

## Rebuilding

The submodule tracks upstream pico-fido v7.6, so a build from it produces the stock image, not
the shipped one. To build the firmware itself:

```sh
git submodule update --init --recursive
# needs pico-sdk 2.x (with tinyusb) and arm-none-eabi-gcc, see the upstream README
export PICO_SDK_PATH=/path/to/pico-sdk
./pico-fido/build_pico_fido.sh      # builds pico and pico2; the board uses pico2
```

The LED driver takes its pin from `PICO_DEFAULT_LED_PIN` at compile time (the SDK header only
defines it `#ifndef`), so a stock build can be pointed at one of the board's channels — here the
green channel of LED1:

```sh
cmake .. -DPICO_BOARD=pico2 -DCMAKE_C_FLAGS="-DPICO_DEFAULT_LED_PIN=20"
```

That one-liner is not a substitute for the shipped image: it lights a single colour, and it has
not been built in this repo.

Additional documentation can be found on [picoducky.rudymakes.com/docs](https://picoducky.rudymakes.com/docs)
