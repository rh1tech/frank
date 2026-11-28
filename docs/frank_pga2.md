# FRANK PGA2

<p align="center">
  <img src="./boards/3d/frank_pga2-iso.png" alt="FRANK PGA2 3D render" width="640">
</p>

FRANK PGA2 is the dual-die FRANK built from modules: two [Pimoroni PGA2350](https://shop.pimoroni.com/products/pga2350) (RP2350B, 16 MB flash and 8 MB PSRAM each) on a two-layer board you can solder by hand. The master runs the emulator, video, sound and storage and is the USB host; the slave is free for whatever a firmware gives it. They are joined by the same two 8-bit buses as FRANK Next and FRANK Core 2, wired the same way: the slave's pinout is the Core 2 / FRANK Next rev A slave's.

> **Status:** 1.00 is ready for fabrication. No board has been built and tested yet.

- **PCB size:** 100.0 × 100.0 mm, 2 layers
- **KiCad project:** [`hardware/frank_pga2/`](../hardware/frank_pga2)
- **Gerbers:** [`hardware/frank_pga2/gerbers/`](../hardware/frank_pga2/gerbers/) (`frank_pga2_1_00.zip`)
- **BOM, schematics PDF, assembly drawing:** [`hardware/frank_pga2/docs/1/00/`](../hardware/frank_pga2/docs/)

## What's on the board

| Subsystem | Parts | Notes |
|-----------|-------|-------|
| Master | Pimoroni PGA2350 (RP2350B, 16 MB flash, 8 MB PSRAM) | In a PGA socket or soldered |
| Slave | Pimoroni PGA2350 (RP2350B, 16 MB flash, 8 MB PSRAM) | Also on the first USB hub, as a device |
| Link | Two 8-bit source-synchronous buses, frame sync, two doorbells, the slave's RUN | Master GPIO20–43 |
| Video | HDMI and VGA (DE-15) | Both from master GPIO12–19 |
| Audio | TDA1387T I²S DAC, LM358 output stage | 3.5 mm line out; HDMI audio |
| Storage | microSD, SPI | Master GPIO4–7 |
| USB | Two MW7211A hubs, two 74HC4052 USB multiplexers, four USB-A ports | The first hub carries the slave and the second hub; the second hub the four USB-A ports. CH217K current limit and USBLC6 ESD on every port |
| WiFi | ESP-01 / ESP-01S socket | Master UART on GPIO44/45 |
| Clock | DS3231MZ RTC with a CR1220 backup cell | Master I²C on GPIO2/3 |
| Tape | 3.5 mm input, CD4069 shaper | Master GPIO46 |
| Power | USB-C, or 9–12 V DC through an MP1584 buck; SY8089 3.3 V buck | SMAJ15A surge protection, polyfuses, power switch |
| Status | Blue LEDs on master GPIO8 and slave GPIO26, green power LED, red USB overcurrent LED | |

## Connectors and controls

| Connector or control | What it is |
|----------------------|------------|
| HDMI, VGA | Video outputs |
| USB-A × 4 (two stacked pairs) | Keyboards, mice, gamepads through the hub |
| USB-C | Power; flashing and console when USB MODE is set to it |
| DC jack | 9–12 V input |
| 3.5 mm × 2 | Line out; tape input |
| USB MODE | Play: the master is the USB host through the hubs (the four USB-A ports and the slave hang off them). Flash: the USB-C socket feeds the hubs, and a computer sees both modules |
| POWER | Power switch (the Force On jumper bridges it) |
| RP Boot, RP Reset (× 2) | BOOTSEL and reset of each module |
| ESP Boot, ESP Reset | Boot mode and reset of the ESP-01 |
| UART M, UART S, DEBUG × 2 | JST-SH: each module's UART (master GPIO0/1, slave GPIO24/25) and SWD |
| Jumpers | Force On (bridges POWER), USB Debug (holds USB MODE at flash) |

## GPIO map (master)

| GPIO | Function |
|------|----------|
| 0, 1 | UART0 TX, RX |
| 2, 3 | I²C SDA, SCL (DS3231) |
| 4–7 | microSD DAT0, CS (DAT3), CLK, CMD |
| 8 | Blue LED |
| 9–11 | I²S DATA, BCLK, LRCK |
| 12–19 | HDMI or VGA |
| 20–29 | Link bus A (master → slave): D0–D7, CLK, VALID |
| 30–39 | Link bus B (slave → master): D0–D7, CLK, VALID |
| 40–42 | Link FS, doorbell out, doorbell in |
| 43 | The slave's RUN |
| 44, 45 | ESP-01 RX, TX |
| 46 | Tape input |
| 47 | PSRAM (on the module) |

The slave's link is on GPIO1–23 in the Core 2 order (bus A in on 1–10, bus B out on 11–20, FS 21, doorbells 22 and 23), its UART on GPIO24/25 and its LED on GPIO26.

## Building it

Every part is hand-solderable. Fit the ICs and the passives first, then the connectors, the two PGA sockets and the switches. Check the 3.3 V and 5 V test points before fitting the modules.

## First boot

1. Set USB MODE to flash and connect the USB-C to a computer.
2. Hold the master's RP Boot and press its RP Reset: the master appears as an `RP2350` drive. Copy its `.uf2`, then do the same with the slave's buttons for the slave image.
3. Set USB MODE back to play, connect a display and a USB keyboard, and power up.

## Firmware

frank-sdk has no board file for FRANK PGA2 yet. The slave half matches frank-sdk's **SL**; the master's link pins match **NA**, but its SD card is on SPI, its I²C on GPIO2/3 and its UART on GPIO0/1.
