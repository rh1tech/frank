# FRANK PGA

<p align="center">
  <img src="./boards/3d/frank_pga-iso.png" alt="FRANK PGA 3D render" width="640">
</p>

FRANK PGA puts every output FRANK has on one two-layer board you can solder by hand. The compute is a [Pimoroni PGA2350](https://shop.pimoroni.com/products/pga2350): an RP2350B module with 16 MB flash and 8 MB PSRAM on a 64-pin grid, ideally in a socket so it can be swapped. The pinout is M2, so firmware built for M2 runs on it.

This is the 2-layer design, rev C (3.00). Rev C replaces rev B's ESP-01 socket with a Raspberry Pi RM2 radio module (Wi-Fi and Bluetooth), so RS232 now has its own pins. The first FRANK PGA, a 4-layer board, is in [frank-archive](https://github.com/rh1tech/frank-archive/tree/main/frank_pga).

- **PCB size:** 100.0 × 95.0 mm, 2 layers
- **KiCad project:** [`hardware/frank_pga/`](../hardware/frank_pga)
- **Gerbers:** [`hardware/frank_pga/gerbers/`](../hardware/frank_pga/gerbers/) (`frank_pga_3_00.zip`)
- **BOM, schematics PDF, assembly drawing:** [`hardware/frank_pga/docs/3/00/`](../hardware/frank_pga/docs/)

## What's on the board

| Subsystem | Parts | Notes |
|-----------|-------|-------|
| Compute | Pimoroni PGA2350 (RP2350B, 16 MB flash, 8 MB PSRAM) | In a PGA socket or soldered |
| Video | HDMI, VGA (DE-15) and composite (RCA) | HDMI and VGA share GPIO12–19 (a firmware picks one); composite is one pin, GPIO30 |
| Audio | TDA1387T I²S DAC, LM358 output stage | 3.5 mm line out; HDMI audio |
| Storage | microSD | SPI on GPIO4–7 (M2) and, wired in parallel, 4-bit SDIO on GPIO40, 41, 43–46; 10K pull-ups on CMD and DAT0–3 |
| PS/2 | Mini-DIN 6, TXS0104 level shifter | Keyboard and mouse on one socket (use a Y-splitter for both) |
| USB | 74HC4052 USB multiplexer, MW7211A four-port hub, four USB-A ports | CH217K current limit and USBLC6 ESD on every port |
| Wi-Fi, Bluetooth | Raspberry Pi RM2 (CYW43439, Wi-Fi 4 and Bluetooth 5.2) | gSPI as on the Pico 2 W: CLK GPIO24, DATA GPIO36, CS GPIO37, WL_ON GPIO8; green LED on the RM2's GPIO0 |
| RS232 | MAX232, IDC-10 header for a DB9 bracket cable | UART1: TX GPIO38, RX GPIO39, RTS GPIO23, CTS GPIO42; DTR held on |
| Clock | DS3231MZ RTC with a CR1220 backup cell | I²C on GPIO28/29 |
| Tape | 3.5 mm input, CD4069 shaper | GPIO22 |
| Expansion | 2×6 pin header, 2.54 mm | Nine free GPIOs, 3.3 V, GND, VBUS |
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
| RS232 | IDC-10 box header, pin n = DB9 pin n with a ribbon crimped straight onto an IDC DB9 (DTK-style bracket). A motherboard-style COM bracket (header 1 DCD, 2 RXD, 3 TXD, …) is wired differently and does not fit |
| EXPANSION | 2×6 header: 1 3.3 V, 2 GND, 3–11 GPIO20, 21, 26, 27, 31, 32, 33, 34, 35, 12 VBUS |
| USB MODE | The RP2350's USB to the hub (host) or to the USB-C socket (device, for flashing) |
| POWER | Power switch |
| RP BOOT, RP Reset | BOOTSEL and reset of the PGA2350 |
| Jumpers | Mouse PU (mouse pull-ups), USB Debug, Force On |

## GPIO map

| GPIO | Function |
|------|----------|
| 0, 1 | PS/2 mouse clock, data (UART0 TX/RX on the UART header when the mouse is unused) |
| 2, 3 | PS/2 keyboard clock, data |
| 4–7 | microSD DAT0, CS (DAT3), CLK, CMD (SPI) |
| 8 | RM2 WL_ON (Wi-Fi and Bluetooth on) |
| 9–11 | I²S DATA, BCLK, LRCK |
| 12–19 | HDMI or VGA (R, G, B, sync) |
| 20, 21, 26, 27, 31–35 | Expansion header |
| 22 | Tape input |
| 23 | RS232 RTS (UART1) |
| 24 | RM2 gSPI CLK |
| 25 | Blue LED |
| 28, 29 | I²C SDA, SCL (DS3231) |
| 30 | Composite video |
| 36, 37 | RM2 gSPI DATA, CS |
| 38, 39 | RS232 TX, RX (UART1 TX/RX on the aux pin function) |
| 40, 41 | microSD SDIO CLK, CMD |
| 42 | RS232 CTS (UART1) |
| 43–46 | microSD SDIO DAT0–3 |
| 47 | PSRAM (on the module) |

## Building it

Every part is hand-solderable. Start with the smallest parts and the ICs (USB multiplexer and hub, level shifter, DAC, regulators), then the passives, then the connectors, the socket and the switches. Check the 3.3 V and 5 V test points before fitting the PGA2350.

## First boot

1. Set USB MODE to USB-C, hold RP BOOT and connect the USB-C to a computer: the board appears as an `RP2350` drive. Copy a `.uf2` file to it, or use `picotool load`.
2. Set USB MODE back to the hub so USB keyboards and gamepads work.
3. Connect a display and power up from USB-C or the DC jack.

## Firmware

Build for frank-sdk board **M2**. GPIO38/39 are UART1 TX/RX only through the RP2350 aux pin function (function 11): select it with `UART_FUNCSEL_NUM(uart1, pin)`, not `GPIO_FUNC_UART`. For 4-bit SD, a driver uses GPIO40–46 and must leave GPIO4–7 as inputs, and the other way round. For the RM2, build the CYW43 driver with `CYW43_DEFAULT_PIN_WL_DATA_OUT`, `_DATA_IN` and `_HOST_WAKE` = 36, `_CLOCK` = 24, `_CS` = 37 and `_REG_ON` = 8 (pico-sdk's PIO gSPI, GPIO base 16), and lower the PIO clock divider when the RP2350 is overclocked.
