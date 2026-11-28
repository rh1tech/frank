# FRANK Nano

<p align="center">
  <img src="./boards/3d/frank_nano-iso.png" alt="FRANK Nano 3D render" width="640">
</p>

FRANK Nano is the smallest FRANK: an RP2350A with 16 MB flash and 8 MB PSRAM on a 42 × 35 mm board, with HDMI (picture and sound), a microSD slot and two USB-C ports. One port powers and flashes the board; the other is a USB host for a keyboard or a gamepad, driven by the RP2350's PIO.

- **PCB size:** 42.0 × 35.0 mm, 4 layers
- **KiCad project:** [`hardware/frank_nano/`](../hardware/frank_nano)
- **Gerbers:** [`hardware/frank_nano/gerbers/`](../hardware/frank_nano/gerbers/) (`frank_nano_1_00.zip`, with JLCPCB BOM and placement files)
- **BOM, schematics PDF, assembly drawing:** [`hardware/frank_nano/docs/1/00/`](../hardware/frank_nano/docs/)

## What's on the board

| Subsystem | Parts | Notes |
|-----------|-------|-------|
| Compute | RP2350A (QFN-60), W25Q128JV 16 MB flash, APS6404L 8 MB PSRAM | PSRAM on GPIO8 |
| Video | HDMI | HSTX, GPIO12–19 |
| Audio | HDMI audio | No analogue output |
| Storage | microSD, SPI | GPIO4–7 |
| USB | Two USB-C: the native port ("USB") and a PIO-USB host port ("PIO") | USBLC6 ESD on both |
| Power | From the "USB" port: Schottky diodes to the board (and on to the PIO port's device) and to the HDMI 5 V; ME6211 3.3 V regulator | |
| Status | Blue LED on GPIO25, green power LED | |

## Connectors and controls

| Connector or control | What it is |
|----------------------|------------|
| HDMI | Video and sound |
| USB-C "USB" | Power; flashing and console |
| USB-C "PIO" | USB host for a keyboard, mouse or gamepad (D+ GPIO20, D− GPIO21) |
| microSD | ROMs, disk images, WADs |
| BOOT, RST | BOOTSEL and reset |

## GPIO map

| GPIO | Function |
|------|----------|
| 4–7 | microSD DAT0, CS (DAT3), CLK, CMD |
| 8 | PSRAM chip select |
| 12–19 | HDMI: clock pair, D0, D1, D2 (N before P) |
| 20, 21 | PIO-USB D+, D− |
| 25 | Blue LED |

## Building it

The board uses 0402 parts and QFN packages: order it assembled from a PCB house with the JLCPCB BOM and placement files next to the gerbers.

## First boot

1. Hold BOOT and connect the "USB" port to a computer: the board appears as an `RP2350` drive. Copy a `.uf2` file to it, or use `picotool load`.
2. Connect HDMI, a keyboard or gamepad to the "PIO" port, and power from the "USB" port.

## Firmware

Build for frank-sdk board **FN**. The keyboard host is PIO-USB on GPIO20/21, so the native port stays free for the USB console.
