# FRANK Oldskool assembly and usage guide

<p align="center">
  <img src="./boards/3d/frank_oldskool-iso.png" alt="FRANK Oldskool 3D render" width="640">
</p>

FRANK Oldskool is the board you build your own way. Compute is a socketed Pimoroni PGA2350 module, so the RP2350B can be pulled and replaced, and the board carries a hardware PS/2 mini-DIN and a top-mounted DB9 gamepad port. It is fully compatible with M2: every firmware built for M2 runs on it.

Like FRANK PGA, it is a **2-layer** board, and nearly every part is through-hole or has a through-hole option. That keeps fabrication cheap and makes it far friendlier to hand-assembly and rework than the 4-layer boards — there are no buried planes to fight. Audio is deliberately analogue: a TDA1545A (or TDA1387T) DAC buffered by an LM358 into a green 3.5 mm jack, with a red jack for tape input through a CD4069UBE. Through-hole 6 mm tactile buttons rather than SMD.

- **PCB size:** 100.00 × 100.00 mm
- **Revision:** 2.00
- **Compute:** Pimoroni PGA2350 module (RP2350B)
- **KiCad project:** [`hardware/frank_oldskool/`](../hardware/frank_oldskool)
- **Gerbers:** [`hardware/frank_oldskool/gerbers/`](../hardware/frank_oldskool/gerbers/) (`frank_oldskool_2_00.zip`)
- **BOM, schematics PDF, assembly drawing:** [`hardware/frank_oldskool/docs/2/00/`](../hardware/frank_oldskool/docs/)

## Your choices

| Choice | Options | What it takes |
|--------|---------|---------------|
| Parts | 0805, 1206 or through-hole | Resistors and capacitors take any of the three in the same place; most ICs come in through-hole or SOIC packages |
| Power and flashing | USB-C **or** USB-B | With USB-C, fit R7 and R8 (5.1 kΩ), or a USB-C supply will not power the board |
| Video | HDMI **or** VGA | For VGA, close JP3, JP4 and JP5 and fit the VGA values of R14–R21 (see below) |
| USB host | The MW7211A hub with two stacked dual USB-A ports (four ports), **or** one USB-A port without the hub | Without the hub, close JP1 and JP2 on the bottom side |
| Audio DAC | TDA1545A (DIP-8) **or** TDA1387T (SO-8) | JP6 closed for the TDA1545A, open for the TDA1387T |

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

## HDMI or VGA resistors

R14–R21 sit between the RP2350B and the video connector. Their value depends on the output you fit:

| Resistors | HDMI | VGA |
|-----------|-----:|----:|
| R14, R16, R18 | 270 Ω | 1 kΩ |
| R15, R17, R19 | 270 Ω | 330 Ω |
| R20, R21 | 270 Ω | 100 Ω |

For VGA, also close JP3, JP4 and JP5. Leave them open for HDMI.

## Bill of materials (high-level)

The full, exact BOM is generated from the KiCad project and published as
[`docs/<rev>/bom.html`](../hardware/frank_oldskool/docs/). The headline parts are
the Pimoroni PGA2350 module, the MW7211A hub with its 74HC4052 multiplexer, the TDA1545A or
TDA1387T DAC with its LM358 buffer, the CD4069UBE tape stage and the AMS1117-3.3 regulator.

## Assembly notes

- This is a **2-layer** board with a socketed compute module, so it is the most hand-solderable
  design in the lineup. There is no QFN to hot-air.
- Resistors and capacitors use combined footprints: fit an 0805, a 1206 or a through-hole part
  (axial resistor, 5.08 mm ceramic capacitor) in the same place.
- Decide on the video output, the USB upstream connector and the USB host option before you start
  (see **Your choices**): they change which parts and jumpers you fit.
- DAC: fit **either** U7 TDA1545A (DIP-8) with JP6 closed, **or** U9 TDA1387T (SO-8) with JP6 open.
- Fit the low-profile parts first, then the tall connectors: VGA, DB9, PS/2, stacked USB and
  the barrel of the audio jacks all stand proud and will get in the way.
- The DB9 is a **top-mount male** part — check the orientation against the silkscreen before
  soldering; it is not reversible.
- The PGA2350 socket determines the board's height. Seat the module only after everything
  else is soldered and the rails have been checked.

## First boot

1. Seat the PGA2350 module, observing pin 1.
2. Hold BOOT, connect USB-C (or USB-B), release, and copy a `.uf2` to the drive that appears.
3. Connect a display to the output you fitted: HDMI or VGA.
4. Plug in a PS/2 keyboard, a USB keyboard, or both.
5. Insert a MicroSD card with ROMs or disk images.

## Firmware compatibility

FRANK Oldskool is fully compatible with M2: build for frank-sdk board **M2**, and every M2 firmware
runs on it, with the HDMI or VGA build matching the output you fitted. PSRAM comes from the PGA2350
module, so PSRAM-requiring firmware works as long as a PSRAM-equipped module is fitted. There is no
real-time clock on this board.

## Silkscreen

| Top | Bottom |
|:---:|:---:|
| <img src="./boards/frank_oldskool-top.svg" alt="FRANK Oldskool top silkscreen" width="420"> | <img src="./boards/frank_oldskool-bottom.svg" alt="FRANK Oldskool bottom silkscreen" width="420"> |

## Troubleshooting

- **No video on VGA:** check that JP3, JP4 and JP5 are closed, that R14–R21 carry the VGA values,
  and that the firmware build targets VGA rather than HDMI.
- **No power from a USB-C supply:** R7 and R8 (5.1 kΩ) are missing; a USB-C supply gives no 5 V
  without them.
- **USB devices dead without the hub:** close JP1 and JP2.
- **Gamepad reads nothing:** the DB9 is top-mount male — a reversed part will look soldered
  and still be wrong.
- **No PS/2:** check the mini-DIN shield ground and that the firmware enables hardware PS/2.
- **Board runs hot:** the AMS1117 is a linear regulator. Warm is expected; hot means check the
  3.3 V rail for a short.
- **Module not detected:** reseat the PGA2350 and confirm pin 1 orientation.
