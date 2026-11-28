# FRANK PGA

<p align="center">
  <img src="./boards/3d/frank_pga-iso.png" alt="FRANK PGA 3D render" width="640">
</p>

FRANK PGA puts every output FRANK has on one two-layer board you can solder by hand. The compute is a [Pimoroni PGA2350](https://shop.pimoroni.com/products/pga2350): an RP2350B module with 16 MB flash and 8 MB PSRAM on a 64-pin grid, ideally in a socket so it can be swapped. The pinout is M2, so firmware built for M2 runs on it.

This is the 2-layer design (1.00). The first FRANK PGA, a 4-layer board, is in [frank-archive](https://github.com/rh1tech/frank-archive/tree/main/frank_pga).

- **PCB size:** 100.0 × 85.0 mm, 2 layers
- **KiCad project:** [`hardware/frank_pga/`](../hardware/frank_pga)
- **Gerbers:** [`hardware/frank_pga/gerbers/`](../hardware/frank_pga/gerbers/) (`frank_pga_1_00.zip`)
- **BOM, schematics PDF, assembly drawing:** [`hardware/frank_pga/docs/1/00/`](../hardware/frank_pga/docs/)

## What's on the board

| Subsystem | Parts | Notes |
|-----------|-------|-------|
| Compute | Pimoroni PGA2350 (RP2350B, 16 MB flash, 8 MB PSRAM) | In a PGA socket or soldered |
| Video | HDMI, VGA (DE-15) and composite (RCA) | All from GPIO12–19: a firmware picks one |
| Audio | TDA1387T I²S DAC, LM358 output stage, 74HC4052 audio multiplexer | 3.5 mm line out; HDMI audio |
| Storage | microSD, SPI | GPIO4–7 |
| PS/2 | Mini-DIN 6, TXS0104 level shifter | Keyboard and mouse on one socket (use a Y-splitter for both) |
| USB | 74HC4052 USB multiplexer, MW7211A four-port hub, four USB-A ports | CH217K current limit and USBLC6 ESD on every port |
| WiFi | ESP-01 / ESP-01S socket | UART on GPIO38/39, reset GPIO36 |
| Clock | DS3231MZ RTC with a CR1220 backup cell | I²C on GPIO28/29 |
| Tape | 3.5 mm input, CD4069 shaper | GPIO22 |
| Power | USB-C, or 9–12 V DC through an MP1584 buck; SY8089 3.3 V buck | SMAJ15A surge protection, polyfuses, power switch |

## Connectors and controls

| Connector or control | What it is |
|----------------------|------------|
| HDMI, VGA, RCA | Video outputs |
| USB-A × 4 (two stacked pairs) | Keyboards, mice, gamepads through the hub |
| USB-C | Power; flashing and console when USB MODE is set to it |
| DC jack | 9–12 V input |
| Mini-DIN 6 | PS/2 keyboard and mouse |
| 3.5 mm × 2 | Line out; tape input |
| UART, DEBUG | JST-SH: the RP2350's UART and SWD |
| USB MODE | The RP2350's USB to the hub (host) or to the USB-C socket (device, for flashing) |
| POWER | Power switch |
| RP BOOT, RP Reset | BOOTSEL and reset of the PGA2350 |
| ESP Boot, ESP Reset | Boot mode and reset of the ESP-01 |
| Jumpers | Mouse PU (mouse pull-ups), ESP RST, USB Debug, Force On |

## GPIO map

| GPIO | Function |
|------|----------|
| 0, 1 | PS/2 mouse clock, data |
| 2, 3 | PS/2 keyboard clock, data |
| 4–7 | microSD DAT0, CS (DAT3), CLK, CMD |
| 9–11 | I²S DATA, BCLK, LRCK (also PWM through the audio multiplexer) |
| 12–19 | HDMI, VGA (R, G, B, sync) or composite |
| 22 | Tape input |
| 23, 24, 36 | ESP-01 GPIO2, GPIO0, reset |
| 25 | LED |
| 28, 29 | I²C SDA, SCL (DS3231) |
| 38, 39 | ESP-01 RX, TX |
| 47 | PSRAM (on the module) |

## Building it

Every part is hand-solderable. Start with the smallest parts and the ICs (USB multiplexer and hub, level shifter, DAC, regulators), then the passives, then the connectors, the socket and the switches. Check the 3.3 V and 5 V test points before fitting the PGA2350.

## First boot

1. Set USB MODE to USB-C, hold RP BOOT and connect the USB-C to a computer: the board appears as an `RP2350` drive. Copy a `.uf2` file to it, or use `picotool load`.
2. Set USB MODE back to the hub so USB keyboards and gamepads work.
3. Connect a display and power up from USB-C or the DC jack.

## Firmware

Build for frank-sdk board **M2**. The ESP-01 socket takes an ESP-01S with [frank-netcard](https://github.com/rh1tech/frank-netcard) for networking.
