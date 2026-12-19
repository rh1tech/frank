# FRANK Z0

<p align="center">
  <img src="./boards/3d/frank_z0-iso.png" alt="FRANK Z0 3D render" width="640">
</p>

FRANK Z0 is a FRANK on a Raspberry Pi Zero-sized board: an RP2350B with 16 MB flash and 8 MB PSRAM, mini HDMI, a TLV320DAC3100 audio codec with a speaker amplifier and a headphone output, microSD, two USB-C ports and a 40-pin Pi-style header. One USB-C port powers and flashes the board; the other is a USB host for a keyboard or gamepad, driven by the RP2350's PIO.

- **PCB size:** 65.0 × 30.0 mm, 4 layers, Pi Zero mounting holes
- **KiCad project:** [`hardware/frank_z0/`](../hardware/frank_z0)
- **Gerbers:** [`hardware/frank_z0/gerbers/`](../hardware/frank_z0/gerbers/) (`frank_z0_1_01.zip`)
- **BOM, schematics PDF, assembly drawing:** [`hardware/frank_z0/docs/1/01/`](../hardware/frank_z0/docs/)

## What's on the board

| Subsystem | Parts | Notes |
|-----------|-------|-------|
| Compute | RP2350B (QFN-80), W25Q128JV 16 MB flash, APS6404L 8 MB PSRAM | PSRAM CS on GPIO47 |
| Video | Mini HDMI | HSTX, GPIO12–19 |
| Audio | TLV320DAC3100 codec | I²S on GPIO23–26, I²C on GPIO10/11; class-D speaker output (JST GH) and a headphone header; HDMI audio |
| Storage | microSD, SPI | GPIO4–7 |
| USB | Two USB-C: the native port ("USB") and a PIO-USB host port ("PIO") | TPD4S012 ESD on both |
| Expansion | 40-pin 2.54 mm header in the Pi layout | 3.3 V, 5 V, I²C on pins 3/5, UART on pins 8/10 and 24 more GPIOs |
| Power | From the "USB" port through a 1.5 A polyfuse; Schottky diodes to the board (and on to the PIO port's device) and to the HDMI 5 V; SY8089 3.3 V buck, XC6206 1.8 V for the codec | The header's 5 V pins can feed the board too |
| Status | Blue LED on GPIO20, green power LED | |

## Connectors and controls

| Connector or control | What it is |
|----------------------|------------|
| Mini HDMI | Video and sound |
| USB-C "USB" | Power; flashing and console |
| USB-C "PIO" | USB host for a keyboard, mouse or gamepad (D+ GPIO21, D− GPIO22) |
| microSD | ROMs, disk images, WADs |
| SPK | Speaker, 2-pin JST GH 1.25 mm |
| Headphones | 3-pin header: LEFT, GND, RIGHT |
| DEBUG | SWD, 3-pin JST SH: SWDIO, GND, SWCLK |
| GPIO | 40-pin header, see below |
| BOOT, RST | BOOTSEL and reset |

## GPIO map

| GPIO | Function |
|------|----------|
| 4–7 | microSD DAT0, CS (DAT3), CLK, CMD |
| 8, 9 | UART TX, RX (header pins 8, 10) |
| 10, 11 | I²C SDA, SCL: codec and header pins 3, 5 |
| 12–19 | HDMI: clock pair, D0, D1, D2 (N before P) |
| 20 | Blue LED |
| 21, 22 | PIO-USB D+, D− |
| 23–26 | Codec I²S DIN, MCLK, BCLK, WCLK |
| 47 | PSRAM chip select |
| 0–3, 27–46 | 40-pin header |

## 40-pin header

| Pin | Signal | Pin | Signal |
|----:|--------|----:|--------|
| 1 | 3.3 V | 2 | 5 V |
| 3 | GPIO10 (SDA) | 4 | 5 V |
| 5 | GPIO11 (SCL) | 6 | GND |
| 7 | GPIO3 | 8 | GPIO8 (TX) |
| 9 | GND | 10 | GPIO9 (RX) |
| 11 | GPIO2 | 12 | GPIO30 |
| 13 | GPIO0 | 14 | GND |
| 15 | GPIO46 | 16 | GPIO45 |
| 17 | 3.3 V | 18 | GPIO44 |
| 19 | GPIO43 | 20 | GND |
| 21 | GPIO40 | 22 | GPIO39 |
| 23 | GPIO42 | 24 | GPIO41 |
| 25 | GND | 26 | GPIO38 |
| 27 | GPIO36 | 28 | GPIO37 |
| 29 | GPIO35 | 30 | GND |
| 31 | GPIO34 | 32 | GPIO33 |
| 33 | GPIO32 | 34 | GND |
| 35 | GPIO31 | 36 | GPIO1 |
| 37 | GPIO29 | 38 | GPIO28 |
| 39 | GND | 40 | GPIO27 |

## Building it

The board uses 0402 parts and QFN packages: order it assembled from a PCB house. It is a 4-layer board on the JLC04161H-2116 stackup (select it when ordering).

## First boot

1. Hold BOOT and connect the "USB" port to a computer: the board appears as an `RP2350` drive. Copy a `.uf2` file to it, or use `picotool load`.
2. Connect HDMI, a keyboard or gamepad to the "PIO" port, and power from the "USB" port.

## Firmware

Build for frank-sdk board **FZ**. The keyboard host is PIO-USB on GPIO21/22, so the native port stays free for the USB console.

## Silkscreen

| Top | Bottom |
|:---:|:---:|
| <img src="./boards/frank_z0-top.svg" alt="FRANK Z0 top silkscreen" width="420"> | <img src="./boards/frank_z0-bottom.svg" alt="FRANK Z0 bottom silkscreen" width="420"> |
