# FRANK Oldskool assembly and usage guide

<p align="center">
  <img src="./boards/3d/frank_oldskool-iso.png" alt="FRANK Oldskool 3D render" width="640">
</p>

- **PCB size:** 100.00 × 100.00 mm
- **Revision:** 2.00
- **Compute:** Pimoroni PGA2350 module (RP2350B)
- **KiCad project:** [`hardware/frank_oldskool/`](../hardware/frank_oldskool)
- **Gerbers:** [`hardware/frank_oldskool/gerbers/`](../hardware/frank_oldskool/gerbers/) (`frank_oldskool_2_00.zip`)
- **BOM, schematics PDF, assembly drawing:** [`hardware/frank_oldskool/docs/2/00/`](../hardware/frank_oldskool/docs/)

## Build it

The [build guide](https://frank2350.com/hardware/frank-oldskool/build) goes through it step by step, from the parts to the first start.

## Your choices

| Choice | Options | What it takes |
|--------|---------|---------------|
| Parts | 0805, 1206 or through-hole | Resistors and capacitors take any of the three in the same place; most ICs come in through-hole or SOIC packages |
| Power and flashing | USB-C **or** USB-B | With USB-C, fit R7 and R8 (5.1 kΩ), or a USB-C supply will not power the board |
| Video | HDMI **or** VGA | For VGA, close JP3, JP4 and JP5 and fit the VGA values of R14–R21 (see below) |
| USB host | The MW7211A hub with two stacked dual USB-A ports (four ports), **or** one USB-A port without the hub | Without the hub, close JP1 and JP2 on the bottom side |
| Audio DAC | TDA1545A (DIP-8) **or** TDA1387T (SO-8) | JP6 closed for the TDA1545A, open for the TDA1387T |

## HDMI or VGA resistors

R14–R21 sit between the RP2350B and the video connector. Their value depends on the output you fit:

| Resistors | HDMI | VGA |
|-----------|-----:|----:|
| R14, R16, R18 | 270 Ω | 1 kΩ |
| R15, R17, R19 | 270 Ω | 330 Ω |
| R20, R21 | 270 Ω | 100 Ω |

For VGA, also close JP3, JP4 and JP5. Leave them open for HDMI.

## What's on the board

| Subsystem | Component(s) | Purpose |
|-----------|--------------|---------|
| Compute | Pimoroni PGA2350 module | Socketed RP2350B with flash and PSRAM |
| Video | HDMI Type A **or** VGA DE-15 | One or the other: VGA needs JP3–JP5 and its resistor values |
| Keyboard / mouse | PS/2 mini-DIN-6 | Hardware PS/2 |
| Gamepad | DB9 male, top-mount | NES pad: CLK, LATCH and two data lines (DATA1/DATA2) |
| USB host | 2 × stacked USB Type-A (4 ports) behind the MW7211A hub, or one USB-A without it | JP1/JP2 bypass the hub when it is not fitted |
| USB routing | 74HC4052 | Host multiplexing |
| USB (upstream) | USB Type-C **or** USB Type-B | USB-C needs R7 and R8 (5.1 kΩ) |
| Audio out | TDA1545A (DIP-8) or TDA1387T (SO-8) + LM358 + 3.5 mm jack (green) | Analogue DAC and buffer; JP6 selects the DAC |
| Tape in | 3.5 mm jack (red) + CD4069UBE | Cassette / audio input |
| WiFi | ESP-01 / ESP-01S module socket | Socketed WiFi; the silkscreen shows the module outline and antenna end |
| Storage | MicroSD slot | ROMs, WADs, disk images |
| Power | USB-C / USB-B, AMS1117-3.3 | 5 V in, single 3.3 V LDO rail |
| Switches | SK12D07VG3NS × 2 | Power and mode |
| Buttons | 6 mm through-hole tactile × 3 | RP Boot, RP Reset, ESP Reset |
| Mounting | 4 × Ø2.7 mm | Plain, unplated |

## Pin headers

| Header | What it is for |
|---|---|
| J1 | UART on GPIO0/1, shared with the PS/2 mouse |
| J2 | SWD, for a debug probe |
| J14 | 5 V, 3.3 V and GND, to measure the supply |
| J15 | A ready-made microSD module instead of the slot |

## Firmware compatibility

Use firmware built for **M2**, the HDMI or the VGA version to match the socket you fitted. This board has no real-time clock.

## Silkscreen

| Top | Bottom |
|:---:|:---:|
| <img src="./boards/frank_oldskool-top.svg" alt="FRANK Oldskool top silkscreen" width="420"> | <img src="./boards/frank_oldskool-bottom.svg" alt="FRANK Oldskool bottom silkscreen" width="420"> |
