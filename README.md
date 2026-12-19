# FRANK

Official page: **[frank.rh1.tech](https://frank.rh1.tech/)** — hub for all FRANK boards and firmware.

FRANK is a hardware emulation platform built around the Raspberry Pi RP2350. It started as a fork of the [Murmulator](https://murmulator.tilda.ws/) project by [Alex Ekb](https://t.me/Alex_Eburg). Over time it picked up extra video outputs, audio paths, USB and WiFi support, and several form factors.

The name comes from "Frankenstein". The board is stitched together from parts of different projects, so the name stuck.

## Looking for an older board?

This repository carries the six current boards only. FRANK, MegaFRANK, the original Old Skool FRANK, MiniFRANK, MicroFRANK, ZeroFRANK, FRANK Core 2U and Core 2 Proto, Nyx, the first FRANK PGA, FRANK Next rev A, XT8086 Alpha, the TurboSound and Hecate modules, older revisions and accessory adapters such as HDMI2VGA and USB2PS2 live in [rh1tech/frank-archive](https://github.com/rh1tech/frank-archive), each with its KiCad project, gerbers and guide.

Experimental and work-in-progress designs live in [rh1tech/frank-lab](https://github.com/rh1tech/frank-lab), FRANK PGA2 among them.

## The boards in this repo

| Board | Render | PCB size | Compute | Best for |
|-------|:------:|----------|---------|----------|
| [FRANK Next](./hardware/frank_next2) (rev B, 2.xx) | <img src="./docs/boards/3d/frank_next2-iso.png" alt="FRANK Next" width="220"> | 99.0 × 54.0 mm, 4 layers | RP2350B + RP2350A, both on-board | **Flagship.** Two RP2350 dies with 8 MB PSRAM each, TLV320DAC3100 codec (speaker and jack), RM2 WiFi/Bluetooth, RV-3032 RTC, three USB-A host ports behind a hub. |
| [FRANK PGA](./hardware/frank_pga) | <img src="./docs/boards/3d/frank_pga-iso.png" alt="FRANK PGA" width="220"> | 100.0 × 95.0 mm, 2 layers | Pimoroni PGA2350 (RP2350B module) | Every output on one hand-solderable PCB: HDMI, VGA and composite, TDA1387 audio, PS/2, USB host, RM2 Wi-Fi and Bluetooth, RS232, DS3231 RTC, tape input, 4-bit microSD, expansion header. M2 GPIO layout. |
| [FRANK Mini](./hardware/frank_mini) | <img src="./docs/boards/3d/frank_mini-iso.png" alt="FRANK Mini" width="220"> | 85.6 × 54.0 mm, 4 layers | RP2350A QFN, on-board | Credit-card size, full feature set: HDMI and VGA, TDA1387 audio, PS/2, gamepad, USB host, ESP-01S WiFi, RV-3032 RTC, 8 MB PSRAM. |
| [FRANK Oldskool](./hardware/frank_oldskool) | <img src="./docs/boards/3d/frank_oldskool-iso.png" alt="FRANK Oldskool" width="220"> | 100.0 × 100.0 mm, 2 layers | Pimoroni PGA2350 (RP2350B module) | The through-hole friendly one: HDMI and VGA, PS/2, DB9 NES gamepad, TDA1545A or TDA1387T audio, tape input, ESP-01 WiFi, four USB-A ports behind a hub, microSD. Most passives take an 0805 or a through-hole part. M2 GPIO layout. |
| [FRANK Nano](./hardware/frank_nano) | <img src="./docs/boards/3d/frank_nano-iso.png" alt="FRANK Nano" width="220"> | 42.0 × 35.0 mm, 4 layers | RP2350A QFN, on-board | The smallest: HDMI with HDMI audio, microSD, a USB-C host port (PIO-USB) for keyboard and gamepad, 16 MB flash, 8 MB PSRAM. |
| [FRANK Z0](./hardware/frank_z0) | <img src="./docs/boards/3d/frank_z0-iso.png" alt="FRANK Z0" width="220"> | 65.0 × 30.0 mm, 4 layers | RP2350B QFN, on-board | Raspberry Pi Zero size: mini HDMI, TLV320DAC3100 codec (speaker and headphones), microSD, a USB-C host port (PIO-USB), 40-pin Pi-style header, 16 MB flash, 8 MB PSRAM. |

FRANK PGA, FRANK Oldskool and FRANK Mini use the M2 GPIO layout, so firmware built for M2 runs on them (subject to the outputs each board has). FRANK Next carries two RP2350 dies: firmware must be built for that split, or the second die simply sits idle. FRANK Nano and FRANK Z0 have their own pinouts (HDMI on the HSTX pins, USB host on PIO-USB; Z0 adds a Pi-style 40-pin header).

**Status.** FRANK Oldskool 2.00 has been built and tested. FRANK Next rev B 2.00 is in fabrication and has not been built yet. Check each board's release notes before ordering.

## Supported software

Over thirty emulators and native ports run on FRANK boards.

### Console emulators

| Firmware | Platform | Repository | PSRAM required |
|----------|----------|------------|----------------|
| frank-nes | NES / Famicom (Dendy) | [frank-nes](https://github.com/rh1tech/frank-nes) | Yes (8 MB) |
| frank-snes | SNES / Super Famicom | [frank-snes](https://github.com/rh1tech/frank-snes) | Yes (8 MB) |
| frank-genesis | Sega Genesis / Mega Drive | [frank-genesis](https://github.com/rh1tech/frank-genesis) | Yes (8 MB) |
| frank-c64 | Commodore 64 | [frank-c64](https://github.com/rh1tech/frank-c64) | Yes (8 MB) |
| frank-apple | Apple IIe | [frank-apple](https://github.com/rh1tech/frank-apple) | Optional |
| frank-msx | MSX / MSX2 / MSX2+ (fMSX core) | [frank-msx](https://github.com/rh1tech/frank-msx) | Yes (8 MB) |

### PC emulation

| Firmware | Platform | Repository | PSRAM required |
|----------|----------|------------|----------------|
| frank-386 | IBM PC i386 (DOS, Windows 3.x/95, Linux) | [frank-386](https://github.com/rh1tech/frank-386) | Yes (8 MB) |

### Game engine ports

| Firmware | Game | Repository | PSRAM required |
|----------|------|------------|----------------|
| frank-idtech1 | DOOM, Heretic, Hexen, Strife (all-in-one) | [frank-idtech1](https://github.com/rh1tech/frank-idtech1) | Yes (8 MB) |
| frank-doom | DOOM (standalone) | [frank-doom](https://github.com/rh1tech/frank-doom) | Yes (8 MB) |
| frank-heretic | Heretic | [frank-heretic](https://github.com/rh1tech/frank-heretic) | Yes (8 MB) |
| frank-wolf3d | Wolfenstein 3D | [frank-wolf3d](https://github.com/rh1tech/frank-wolf3d) | Yes (8 MB) |
| frank-duke3d | Duke Nukem 3D | [frank-duke3d](https://github.com/rh1tech/frank-duke3d) | Yes (8 MB) |
| frank-prince | Prince of Persia | [frank-prince](https://github.com/rh1tech/frank-prince) | Yes (8 MB) |
| frank-digger | Digger Remastered | [frank-digger](https://github.com/rh1tech/frank-digger) | No |
| frank-quest | ScummVM (AGI, SCI, SCUMM v1–v7, GOB, KYRA — King's Quest, Monkey Island, Day of the Tentacle, Full Throttle, Gobliiins, Kyrandia and more) | [frank-quest](https://github.com/rh1tech/frank-quest) | Yes (8 MB) |

### OS and utilities

| Firmware | Description | Repository | PSRAM required |
|----------|-------------|------------|----------------|
| frank-os | Full desktop OS (Windows 95-style GUI, apps, built-in emulators) | [frank-os](https://github.com/rh1tech/frank-os) | Yes (8 MB) |
| frank-kickstart | UF2 firmware launcher with SD card browser | [frank-kickstart](https://github.com/rh1tech/frank-kickstart) | Optional |
| frank-manul | Text-mode web browser (HTTP/HTTPS via ESP-01 WiFi) | [frank-manul](https://github.com/rh1tech/frank-manul) | Yes (8 MB) |
| frank-netcard | AT modem firmware for the ESP-01 WiFi module | [frank-netcard](https://github.com/rh1tech/frank-netcard) | No |

### Murmulator firmware

The original [Murmulator](https://murmulator.ru/) project provides additional firmware that runs on FRANK boards as well:

**ZX Spectrum cores:** ZX Spectrum 48K / 128K / +3e (tecnocat, pico-spec, frut-bat, ZX Speccy P, murmulator), ZX Elf (pico-alf).

**Other cross-platform emulators:** MS-DOS IBM PC XT 8088, BK-0010 / BK-0011M, Radio 86RK, Macintosh, Atari 800, NES / Famicom / Dendy, Sega Master System / Game Gear, NEC PC Engine / TurboGrafx-16, Nintendo GameBoy / GameBoy Color, Watara Supervision, Atari Lynx, Bandai Wonderswan / Wonderswan Color, NeoGeo Pocket Color, Gamate, Game & Watch / Elektronika.

**Tools and applications:** MurmulatorOS, Picomite MMBasic, VersaTerm, the original Murmulator bootloader.

### Other compatible boards

Most firmware also runs on the archived FRANK boards ([frank-archive](https://github.com/rh1tech/frank-archive)) and on:

- Murmulator (M1 and M2)
- Olimex PICO-PC (some firmware)
- Waveshare RP2350-PiZero (some firmware)

## Getting started

1. Order or fab the PCB (gerbers are in each board's `gerbers/` directory).
2. Source the components using the BOM (`hardware/<board>/docs/<rev>/bom.html`).
3. Solder following the assembly drawing (`hardware/<board>/docs/<rev>/assembly.pdf`), starting with the smallest passives and working outwards.
4. Flash firmware: hold BOOTSEL on the RP chip, plug USB, release, copy a `.uf2` file to the drive that appears (or use `picotool load`).
5. Insert an SD card with ROMs, WADs or disk images.
6. Plug in a display, keyboard and gamepad.

For quick switching between firmware, flash [frank-kickstart](https://github.com/rh1tech/frank-kickstart) first. It gives you a graphical launcher that re-flashes from SD without touching BOOTSEL again.

## PSRAM

Most modern firmware (frank-os, frank-quest, frank-386, frank-genesis, frank-snes, frank-msx, frank-idtech1, frank-doom and so on) needs 8 MB of PSRAM. Every board here has it:

- **FRANK Next**: 8 MB per die, both on-board.
- **FRANK PGA and FRANK Oldskool**: the Pimoroni PGA2350 module carries 8 MB.
- **FRANK Mini, FRANK Nano and FRANK Z0**: 8 MB on-board.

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
- [frank.rh1.tech](https://frank.rh1.tech/) — boards, firmware and guides
- [rh1tech/frank-archive](https://github.com/rh1tech/frank-archive) — older boards, modules and accessories
- [rh1tech/frank-lab](https://github.com/rh1tech/frank-lab) — experimental designs

### Firmware repositories

Console emulators:

- [frank-nes](https://github.com/rh1tech/frank-nes) — NES / Famicom (Dendy)
- [frank-snes](https://github.com/rh1tech/frank-snes) — SNES / Super Famicom
- [frank-genesis](https://github.com/rh1tech/frank-genesis) — Sega Genesis / Mega Drive
- [frank-c64](https://github.com/rh1tech/frank-c64) — Commodore 64
- [frank-apple](https://github.com/rh1tech/frank-apple) — Apple IIe
- [frank-msx](https://github.com/rh1tech/frank-msx) — MSX / MSX2 / MSX2+

PC emulation:

- [frank-386](https://github.com/rh1tech/frank-386) — IBM PC i386 (DOS, Windows 3.x/95, Linux)

Game engine ports:

- [frank-idtech1](https://github.com/rh1tech/frank-idtech1) — DOOM, Heretic, Hexen, Strife (all-in-one)
- [frank-doom](https://github.com/rh1tech/frank-doom) — DOOM (standalone)
- [frank-heretic](https://github.com/rh1tech/frank-heretic) — Heretic
- [frank-wolf3d](https://github.com/rh1tech/frank-wolf3d) — Wolfenstein 3D
- [frank-duke3d](https://github.com/rh1tech/frank-duke3d) — Duke Nukem 3D
- [frank-prince](https://github.com/rh1tech/frank-prince) — Prince of Persia
- [frank-digger](https://github.com/rh1tech/frank-digger) — Digger Remastered
- [frank-quest](https://github.com/rh1tech/frank-quest) — ScummVM (AGI, SCI, SCUMM, GOB, KYRA)

OS and utilities:

- [frank-os](https://github.com/rh1tech/frank-os) — Full desktop OS with built-in emulators
- [frank-kickstart](https://github.com/rh1tech/frank-kickstart) — UF2 firmware launcher
- [frank-manul](https://github.com/rh1tech/frank-manul) — Text-mode web browser
- [frank-netcard](https://github.com/rh1tech/frank-netcard) — AT modem firmware for ESP-01
- [hecate](https://github.com/rh1tech/hecate) — USB-to-PS/2 bridge for the RP2040-Zero

## Author

Mikhail Matveev — software engineer and hardware developer based in Thessaloniki, Greece. Background in software architecture, QA and open-source development. Builds retro computing hardware and writes firmware for fun. More projects at [rh1.tech](https://rh1.tech).

## License

&copy; 2026 Mikhail Matveev, <xtreme@rh1.tech>

GPL v3. See [LICENSE](./LICENSE).
