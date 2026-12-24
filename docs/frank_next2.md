# FRANK Next

<p align="center">
  <img src="./boards/3d/frank_next2-iso.png" alt="FRANK Next 3D render" width="640">
</p>

- **PCB size:** 99.0 × 54.0 mm, 4 layers
- **KiCad project:** [`hardware/frank_next2/`](../hardware/frank_next2)
- **Gerbers:** [`hardware/frank_next2/gerbers/`](../hardware/frank_next2/gerbers/) (`frank_next2_2_00.zip`)
- **BOM, schematics PDF, assembly drawing:** [`hardware/frank_next2/docs/2/00/`](../hardware/frank_next2/docs/)

## Build it

The [build guide](https://frank2350.com/hardware/frank-next/build) goes through it step by step, from the parts to the first start.

## What's on the board

| Subsystem | Parts | Notes |
|-----------|-------|-------|
| Master | RP2350B (QFN-80), W25Q128JV 16 MB flash, APS6404L 8 MB PSRAM | Emulation, video, sound, storage |
| Slave | RP2350A (QFN-60), W25Q128JV 16 MB flash, APS6404L 8 MB PSRAM | Radio, its own USB-C port |
| Link | Two 8-bit source-synchronous buses, frame sync, two doorbells | Master GPIO20–42 |
| Video | HDMI, driven by the master's HSTX | GPIO12–19 |
| Audio | TLV320DAC3100 codec | Speaker connector and a 3.5 mm headphone jack |
| Storage | microSD, 4-bit SDIO | GPIO0, 1, 4–7 |
| USB | CH334F hub with three USB-A host ports; TS3USB221 multiplexer | The master's USB goes to the hub or to the USB-C socket; TPD4S012 ESD on every port |
| Wireless | Raspberry Pi RM2 (CYW43439) | WiFi and Bluetooth, on the slave |
| Clock | RV-3032-C7 RTC with a CR1220 backup cell | I²C 0x51 |
| I/O expander | PCF8574 | I²C 0x20: slave reset, SD card detect, USB multiplexer |
| Tape | 3.5 mm input through a BC850 | GPIO44 |
| Status | WS2812B-2020 RGB LED | GPIO43 |
| Power | Two USB-C inputs through a TPS2116 power multiplexer, SY8089 buck | Power switch |

## Connectors and controls

| Connector | What it is |
|-----------|------------|
| HDMI | Video and HDMI audio |
| USB-A × 3 | Keyboards, mice, gamepads, USB storage (through the hub) |
| USB-C "RP2350B" | Power; flashing and console for the master |
| USB-C "RP2350A" | Power; flashing and console for the slave |
| 3.5 mm green | Headphone / line out |
| 3.5 mm pink | Tape input |
| Speaker | JST-GH connector for a small speaker |
| UART (J10) | The master's UART0 (GPIO46 TX, GPIO45 RX), 3.3 V |
| microSD | ROMs, disk images, WADs |
| MBOOT / MRST | The master's BOOTSEL and reset |
| SBOOT / SRST | The slave's BOOTSEL and reset |

**USB multiplexer.** At reset a 74LVC1G74 latches the BOOT button: held, the master's USB goes to the USB-C socket (for flashing); released, it goes to the hub and the three USB-A ports. Firmware can force either way through the PCF8574 (P2: USB-C, P3: hub).

## GPIO map (master)

| GPIO | Function |
|------|----------|
| 0, 1, 4–7 | microSD: CMD, CLK, DAT0–DAT3 (SDIO) |
| 2, 3 | I²C SDA, SCL (codec 0x18, RTC 0x51, PCF8574 0x20) |
| 8–11 | Codec MCLK, BCLK, WCLK, DIN |
| 12–19 | HDMI (clock pair first, then D0–D2, N before P) |
| 20–29 | Link bus A (master → slave): D0–D7, CLK, VALID |
| 30–39 | Link bus B (slave → master): D0–D7, CLK, VALID |
| 40–42 | Link FS, doorbell out, doorbell in |
| 43 | WS2812 LED |
| 44 | Tape input |
| 45, 46 | UART0 RX, TX (J10) |
| 47 | PSRAM chip select |

The slave's link pins are wired mirrored (bus A in on GPIO16–23 as D7..D0 with CLK 15 and VALID 14, bus B out on GPIO6–13 as D7..D0 with CLK 4 and VALID 5). Both ends still send at the full rate: [frank-sdk](https://github.com/rh1tech/frank-sdk) turns the words around on receipt. Its PSRAM is on GPIO0, its UART on GPIO24/25 (J6), the RM2 on GPIO26–29.

## Firmware

Build for frank-sdk board **NB** (master) and **SB** (slave). Revision A is **NA** + **SL**. Firmware built for the master alone runs with the slave idle.
