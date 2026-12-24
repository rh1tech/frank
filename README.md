<a href="https://frank2350.com/"><img src="https://raw.githubusercontent.com/rh1tech/frank/master/.github/frank-banner.svg" alt="FRANK: small boards that run old computers and consoles. frank2350.com, rh1.tech, by Mikhail Matveev" width="100%"></a>

<p align="center"><a href="https://frank2350.com/"><b>frank2350.com</b></a> · <a href="https://frank2350.com/firmware">All firmware</a> · <a href="https://rh1.tech/">rh1.tech</a></p>

# FRANK

FRANK is a hardware emulation platform built around the Raspberry Pi RP2350. It started as a fork of the [Murmulator](https://murmulator.tilda.ws/) project by [Alex Ekb](https://t.me/Alex_Eburg). Over time it gained more video outputs, better sound, USB, WiFi and boards of several sizes.

The name is short for Frankenstein: the first board was put together from parts of different projects.

## Looking for an older board?

This repository carries the six current boards only. FRANK, MegaFRANK, the original Old Skool FRANK, MiniFRANK, MicroFRANK, ZeroFRANK, FRANK Core 2U and Core 2 Proto, Nyx, the first FRANK PGA, FRANK Next rev A, XT8086 Alpha, the TurboSound and Hecate modules, older revisions and accessory adapters such as HDMI2VGA and USB2PS2 live in [rh1tech/frank-archive](https://github.com/rh1tech/frank-archive), each with its KiCad project, gerbers and guide.

Experimental and work-in-progress designs live in [rh1tech/frank-lab](https://github.com/rh1tech/frank-lab), FRANK PGA2 among them.

## The boards in this repo

| Board | Render | PCB size | Compute | Best for |
|-------|:------:|----------|---------|----------|
| [FRANK Next](./hardware/frank_next2) (rev B, 2.xx) | <img src="./docs/boards/3d/frank_next2-iso.png" alt="FRANK Next" width="220"> | 99.0 × 54.0 mm, 4 layers | RP2350B + RP2350A, both on-board | **Flagship.** Two RP2350 dies with 8 MB PSRAM each, TLV320DAC3100 codec (speaker and jack), RM2 WiFi/Bluetooth, RV-3032 RTC, three USB-A host ports behind a hub. |
| [FRANK PGA](./hardware/frank_pga) | <img src="./docs/boards/3d/frank_pga-iso.png" alt="FRANK PGA" width="220"> | 100.0 × 95.0 mm, 2 layers | Pimoroni PGA2350 (RP2350B module) | Every output on one hand-solderable PCB: HDMI, VGA and composite, TDA1387 audio, PS/2, USB host, RM2 Wi-Fi and Bluetooth, RS232, DS3231 RTC, tape input, 4-bit microSD, expansion header. M2 GPIO layout. |
| [FRANK Mini](./hardware/frank_mini) | <img src="./docs/boards/3d/frank_mini-iso.png" alt="FRANK Mini" width="220"> | 85.6 × 54.0 mm, 4 layers | RP2350A QFN, on-board | Credit-card size, full feature set: HDMI and VGA, TDA1387 audio, PS/2, gamepad, USB host, ESP-01S WiFi, RV-3032 RTC, 8 MB PSRAM. |
| [FRANK Oldskool](./hardware/frank_oldskool) | <img src="./docs/boards/3d/frank_oldskool-iso.png" alt="FRANK Oldskool" width="220"> | 100.0 × 100.0 mm, 2 layers | Pimoroni PGA2350 (RP2350B module) | Built your way: 0805, 1206 or through-hole parts, USB-C or USB-B, HDMI or VGA, and a USB hub with four USB-A ports or one USB-A port without it. PS/2, DB9 NES gamepad, TDA1545A or TDA1387T audio, tape input, ESP-01 WiFi, microSD. Fully compatible with M2. |
| [FRANK Nano](./hardware/frank_nano) | <img src="./docs/boards/3d/frank_nano-iso.png" alt="FRANK Nano" width="220"> | 42.0 × 35.0 mm, 4 layers | RP2350A QFN, on-board | The smallest: HDMI with HDMI audio, microSD, a USB-C host port (PIO-USB) for keyboard and gamepad, 16 MB flash, 8 MB PSRAM. |
| [FRANK Z0](./hardware/frank_z0) | <img src="./docs/boards/3d/frank_z0-iso.png" alt="FRANK Z0" width="220"> | 65.0 × 30.0 mm, 4 layers | RP2350B QFN, on-board | Raspberry Pi Zero size: mini HDMI, TLV320DAC3100 codec (speaker and headphones), microSD, a USB-C host port (PIO-USB), 40-pin Pi-style header, 16 MB flash, 8 MB PSRAM. |

FRANK PGA, FRANK Oldskool and FRANK Mini use the M2 GPIO layout, so firmware built for M2 runs on them (subject to the outputs each board has). FRANK Next carries two RP2350 dies: firmware must be built for that split, or the second die simply sits idle. FRANK Nano and FRANK Z0 have their own pinouts (HDMI on the HSTX pins, USB host on PIO-USB; Z0 adds a Pi-style 40-pin header).

**Status.** All six boards in this repository have been built and tested. Check each board's release notes before ordering.

## Firmware

The firmware is made for these boards by its own repositories. The up-to-date list, with screenshots, boards and downloads, is on [frank2350.com](https://frank2350.com/content/platforms).

### Consoles and home computers

| Firmware | Repository | PSRAM |
|---|---|---|
| NES / Famicom / Dendy | [frank-nes](https://github.com/rh1tech/frank-nes) | needed |
| Super Nintendo | [frank-snes](https://github.com/rh1tech/frank-snes) | needed |
| Sega Mega Drive / Genesis | [frank-genesis](https://github.com/rh1tech/frank-genesis) | needed |
| MSX, MSX2, MSX2+ | [frank-msx](https://github.com/rh1tech/frank-msx) | needed |
| Amstrad CPC | [frank-cpc](https://github.com/rh1tech/frank-cpc) | needed |
| BBC Micro | [frank-micro](https://github.com/rh1tech/frank-micro) | no |
| Commodore 64 | [frank-c64](https://github.com/rh1tech/frank-c64) | helps |
| Apple IIe | [frank-apple](https://github.com/rh1tech/frank-apple) | helps |
| Neo Geo | [frank-neogeo](https://github.com/rh1tech/frank-neogeo) | helps |

### Computers

| Firmware | Repository | PSRAM |
|---|---|---|
| Amiga | [frank-amiga](https://github.com/rh1tech/frank-amiga) | needed |
| eCat3 | [frank-ecat](https://github.com/rh1tech/frank-ecat) | needed |
| PC 386 | [frank-386](https://github.com/rh1tech/frank-386) | needed |
| Macintosh | [frank-mac](https://github.com/rh1tech/frank-mac) | helps |
| pico-speccy | [drewpo28/pico-speccy](https://github.com/drewpo28/pico-speccy) | helps |
| SpeccyP | [billgilbert7000/SpeccyP](https://github.com/billgilbert7000/SpeccyP) | helps |

### Games

| Firmware | Repository | PSRAM |
|---|---|---|
| Doom, Heretic, Hexen, Strife | [frank-idtech1](https://github.com/rh1tech/frank-idtech1) | needed |
| Wolfenstein 3D | [frank-wolf3d](https://github.com/rh1tech/frank-wolf3d) | needed |
| Duke Nukem 3D, NAM, Blood, Shadow Warrior, Redneck Rampage | [frank-build](https://github.com/rh1tech/frank-build) | needed |
| Prince of Persia | [frank-prince](https://github.com/rh1tech/frank-prince) | needed |
| Digger | [frank-digger](https://github.com/rh1tech/frank-digger) | no |
| ScummVM | [frank-quest](https://github.com/rh1tech/frank-quest) | needed |
| Cannon Fodder | [frank-fodder](https://github.com/rh1tech/frank-fodder) | needed |
| Carmageddon | [frank-carma](https://github.com/rh1tech/frank-carma) | needed |
| Castlevania: Symphony of the Night | [frank-castle](https://github.com/rh1tech/frank-castle) | needed |
| Diablo | [frank-diablo](https://github.com/rh1tech/frank-diablo) | needed |
| Dungeon Keeper | [frank-dk1](https://github.com/rh1tech/frank-dk1) | needed |
| Quake II | [frank-quake2](https://github.com/rh1tech/frank-quake2) | needed |
| Red Alert | [frank-redalert](https://github.com/rh1tech/frank-redalert) | needed |
| Warcraft | [frank-war1](https://github.com/rh1tech/frank-war1) | needed |
| Warcraft II | [frank-war2](https://github.com/rh1tech/frank-war2) | needed |

### Systems and tools

| Firmware | Repository | PSRAM |
|---|---|---|
| FRANK OS | [frank-os](https://github.com/rh1tech/frank-os) | helps |
| Video player | [frank-video](https://github.com/rh1tech/frank-video) | needed |
| Kickstart | [frank-kickstart](https://github.com/rh1tech/frank-kickstart) | needed |
| FRANK Dev | [frank-dev](https://github.com/rh1tech/frank-dev) | needed |
| Hardware test | [frank-test](https://github.com/rh1tech/frank-test) | helps |
| Gamepad setup | [frank-gamepad](https://github.com/rh1tech/frank-gamepad) | no |
| Manul web browser | [frank-manul](https://github.com/rh1tech/frank-manul) | needed |
| Netcard for the ESP-01 | [frank-netcard](https://github.com/rh1tech/frank-netcard) | no |
| Athena | [athena](https://github.com/rh1tech/athena) | needed |
| Hecate | [hecate](https://github.com/rh1tech/hecate) | no |
| Murmulator OS 2 | [DnCraptor/murmulator-os2](https://github.com/DnCraptor/murmulator-os2) | helps |

Hecate and Netcard do not run on the RP2350: Hecate is for an RP2040 board of its own, Netcard goes into the ESP-01 WiFi module.

Much of it also runs on the older boards in [frank-archive](https://github.com/rh1tech/frank-archive), on Murmulator 1.x and 2.0 and on some boards of Olimex, Waveshare, Pimoroni and Adafruit. The release page of each firmware lists its boards.

## Getting started

[frank2350.com](https://frank2350.com/hardware) has a build guide for every board: what to order, what to solder in which order, and the first start, with pictures. In short:

1. Order the PCB. The gerbers are in each board's `gerbers/` directory.
2. Order the parts from the list in `hardware/<board>/docs/<rev>/bom.html`.
3. Solder them with the assembly drawing, `assembly.pdf`, beside it: the small parts first, the tall ones last.
4. Hold the board's BOOT button, connect USB to a computer and let go. Copy a `.uf2` file to the drive that appears.
5. Put the games or disk images on a microSD card, connect a screen, a keyboard and a gamepad, and switch the board on.

To change firmware without a computer, install [frank-kickstart](https://github.com/rh1tech/frank-kickstart): it starts other firmware from the SD card.

## PSRAM

Most firmware needs 8 MB of PSRAM, and every board here has it: on the board itself (FRANK Next has 8 MB for each processor), or on the PGA2350 module of FRANK PGA and FRANK Oldskool.

## Repo layout

```
hardware/      Board KiCad projects: frank_next2 (FRANK Next rev B), frank_pga,
               frank_oldskool, frank_mini, frank_nano, frank_z0. Each has its gerbers/,
               docs/<rev>/ (BOM, schematics, assembly drawing) and release.sh
docs/          Board renders (docs/boards) and shared component datasheets
scripts/       render-board-3d.sh, render-board-svgs.sh: the renders in docs/boards
```

## Links

- [rh1.tech/projects/frank](https://rh1.tech/projects/frank) — project website
- [frank2350.com](https://frank2350.com/) — boards, firmware and guides
- [rh1tech/frank-archive](https://github.com/rh1tech/frank-archive) — older boards, modules and accessories
- [rh1tech/frank-lab](https://github.com/rh1tech/frank-lab) — experimental designs

## Author

Mikhail Matveev — software engineer and hardware developer based in Thessaloniki, Greece. Background in software architecture, QA and open-source development. Builds retro computing hardware and writes firmware for fun. More projects at [rh1.tech](https://rh1.tech).

## License

&copy; 2026 Mikhail Matveev, <xtreme@rh1.tech>

GPL v3. See [LICENSE](./LICENSE).
