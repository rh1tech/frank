# FRANK Mini

<p align="center">
  <img src="./boards/3d/frank_mini-iso.png" alt="FRANK Mini 3D render" width="640">
</p>

FRANK Mini is a full-featured FRANK the size of a credit card. An RP2350A sits on the board with 16 MB flash and 8 MB PSRAM, and around it are HDMI and VGA, the TDA1387 audio path, PS/2, a gamepad port, two USB-A host ports, an ESP-01S WiFi socket, a real-time clock and a tape input. The pinout is M2, so firmware built for M2 runs on it.

It succeeds MiniFRANK, which is in [frank-archive](https://github.com/rh1tech/frank-archive/tree/main/minifrank).

- **PCB size:** 85.6 × 54.0 mm, 4 layers
- **KiCad project:** [`hardware/frank_mini/`](../hardware/frank_mini)
- **Gerbers:** [`hardware/frank_mini/gerbers/`](../hardware/frank_mini/gerbers/) (`frank_mini_1_00.zip`)
- **BOM, schematics PDF, assembly drawing:** [`hardware/frank_mini/docs/1/00/`](../hardware/frank_mini/docs/)

## What's on the board

| Subsystem | Parts | Notes |
|-----------|-------|-------|
| Compute | RP2350A (QFN-60), W25Q128JV 16 MB flash, ESP-PSRAM64H 8 MB PSRAM | PSRAM on GPIO8 |
| Video | HDMI and VGA (DE-15) | Both from GPIO12–19: a firmware picks one |
| Audio | TDA1387T I²S DAC, LM358 output stage, 74HC4052 audio multiplexer (the TDA1387 or the TurboSound module) | 3.5 mm line out; HDMI audio |
| Sound expansion | 2 × 5 header | I²S out and a stereo return, for the TurboSound module |
| Storage | microSD, SPI | GPIO4–7 |
| PS/2 | Mini-DIN 6, TXS0104 level shifter | Keyboard and mouse on one socket (use a Y-splitter for both) |
| Gamepad | DE-9, NES/SNES protocol | Two pads' data lines |
| USB | TS3USB221 multiplexer, MW7211A hub, two stacked USB-A ports | CH217K current limit and USBLC6 ESD on the ports |
| WiFi | ESP-01S socket | UART on GPIO20/21, shared with the gamepad's clock and latch |
| Clock | RV-3032-C7 RTC with a CR1220 backup cell | I²C on GPIO28/29 |
| Tape | 3.5 mm input, CD4069 shaper | GPIO22 |
| Power | USB-C, SY8089 buck, 1.5 A polyfuse | Power switch |
| Status | Blue LED on GPIO25, green power LED, red USB overcurrent LED | |

## Connectors and controls

| Connector or control | What it is |
|----------------------|------------|
| HDMI, VGA | Video outputs |
| USB-A × 2 (stacked) | Keyboards, mice, gamepads through the hub |
| USB-C | Power; flashing and console |
| Mini-DIN 6 | PS/2 keyboard and mouse |
| DE-9 | NES/SNES gamepads |
| 3.5 mm × 2 | Line out; tape input |
| Ext_Sound | TurboSound module header |
| UART, DEBUG | JST-SH: the RP2350's UART and SWD |
| DIP switch (3) | Audio source (TDA1387 or TurboSound), tape input, USB to the USB-C socket |
| Power switch | On/off; the Force On jumper bridges it |
| RP Boot, RP Reset | BOOTSEL and reset (two of each, either works) |
| ESP Boot, ESP Reset | Boot mode and reset of the ESP-01S |
| Jumpers | Audio, Tape, USB-C, Hub, Force On: the DIP switch's and the power switch's settings in solder, to bring the board up without them |

**USB.** A 74HC74 latches the RP Boot button at reset: held, the RP2350's USB goes to the USB-C socket (for flashing); released, it goes to the hub and the USB-A ports. The DIP switch's USB position forces the USB-C side.

## GPIO map

| GPIO | Function |
|------|----------|
| 0, 1 | PS/2 mouse clock, data (UART0 TX/RX when the mouse is unused) |
| 2, 3 | PS/2 keyboard clock, data |
| 4–7 | microSD DAT0, CS (DAT3), CLK, CMD |
| 8 | PSRAM chip select |
| 9–11 | I²S DATA, BCLK, LRCK |
| 12–19 | HDMI or VGA (R, G, B, sync) |
| 20, 21 | Gamepad clock, latch; ESP-01S TX, RX |
| 22 | Tape input |
| 25 | Blue LED |
| 26, 27 | Gamepad data 1, data 2 |
| 28, 29 | I²C SDA, SCL (RV-3032) |

## Building it

The RP2350A, its flash and the USB parts are fine-pitch: a PCB house can assemble the board from the gerbers and the BOM in `docs/1/00/`, or you can solder it with hot air and a fine iron. Fit the connectors, the battery holder and the switches last.

## First boot

1. Hold RP Boot and connect the USB-C to a computer: the board appears as an `RP2350` drive. Copy a `.uf2` file to it, or use `picotool load`.
2. Reset without holding RP Boot so the USB goes back to the hub.
3. Connect a display, a keyboard and power.

## Firmware

Build for frank-sdk board **M2**. The ESP-01S socket takes [frank-netcard](https://github.com/rh1tech/frank-netcard) for networking; firmware that uses the gamepad and the ESP-01S at once has to share GPIO20/21.
