# ESP32-S3 Industrial I/O Controller

A compact two-layer controller board for industrial control panels. It runs from a 24 V DC supply and switches two mains loads through relays. It reads two opto-isolated 24 V inputs and communicates over RS-485 and USB-C. Designed from schematic to fabrication files in **KiCad 9**.

![3D render of the board](docs/img/board-3d.webp)

**Status:** design complete, DRC-clean, fabrication files released. The prototype has not been built yet.

| | |
|---|---|
| Board | 78 × 66 mm, 2 layers, FR-4 1.6 mm, 4 × M3 holes |
| Parts | 62 (single-sided assembly, all parts on top) |
| Mains creepage | 6.4 mm from relay contacts to low voltage |
| DRC | 0 unrouted connections, 0 schematic-to-board mismatches |

## Features

- **MCU:** ESP32-S3-WROOM-1 (Wi-Fi 2.4 GHz and Bluetooth LE), antenna at the board edge with a copper keep-out on both layers.
- **Power:** 24 V DC input with a fuse, reverse-polarity diode and TVS. A TPS54302 buck makes 5 V and an AMS1117 makes 3.3 V. The board can also run from USB-C alone, through a diode-OR.
- **Outputs:** 2 × SPDT relays (Omron G5LE-1, 5 V coil) for loads up to 250 VAC.
- **Inputs:** 2 × 24 V digital inputs, opto-isolated with PC817s.
- **Field bus:** RS-485 half duplex (SP3485) with TVS protection and a jumper-selectable 120 Ω termination.
- **USB:** USB-C, USB 2.0 full speed, ESD protected. It is used for power, programming and debug.
- **Programming:** native USB, or the UART header with BOOT and RESET buttons.

## Board views

| Top | Bottom |
|---|---|
| ![Top side](docs/img/board-top.webp) | ![Bottom side](docs/img/board-bottom.webp) |
| ![Top copper](docs/img/copper-top.svg) | ![Bottom copper](docs/img/copper-bottom.svg) |

## Design decisions

### Mains safety
- Custom net classes and a custom DRC rules file (`hardware/ESP32_Industrial.kicad_dru`):
  - 4 mm clearance and 6.4 mm creepage from any mains net to low voltage;
  - 6.4 mm from mains copper to the ground pour;
  - 2.5 mm between the two relay circuits, which may be on different phases.
- 1 mm milled slots between the coil and contact pins, and between the two relays.
- 2.5 mm contact traces: about 5 A per contact on 1 oz copper, or 10 A on 2 oz.
- The G5LE-1 gives basic coil-to-contact insulation. Reinforced insulation would need a relay rated for it.
- The mounting hole closest to the mains terminals should take a nylon screw.

### Isolated inputs
- The field nets (`DI1_24V`, `DI2_24V`, `GND_FIELD`) stay inside a dedicated area, and logic nets are kept out of it.
- A rule area blocks the ground pour in that zone.
- A 4.7 kΩ 1206 input resistor gives about 5 mA at 24 V (about 0.11 W). A 1N4148 protects each optocoupler LED against reverse wiring.

### Power stage
- Input chain: 1812 fuse (1.5 A), SS34 series diode, SMBJ26CA bidirectional TVS.
- TPS54302 output: 0.596 V × (1 + 100 k / 13.3 k) = 5.08 V. The switch node is kept short and close to the inductor.
- A 1N5819 diode-OR joins buck 5 V and USB VBUS, so firmware can be flashed with USB only.

### USB-C and RS-485
- The A and B data pins are joined under the connector, so the cable works either way up.
- The 0.5 mm-pitch fanout is hand-routed with 0.2 mm traces.
- 22 Ω series resistors, a USBLC6-2SC6 ESD array and 5.1 kΩ CC pull-downs.
- The RS-485 side has an SP3485 transceiver, an SM712 asymmetric TVS (−7 / +12 V) and a 120 Ω termination on jumper JP1.

### Layout
- Ground pours on both layers, stitched about every 5 mm; every ground pad has its own via. All vias are tented.
- Bends are 45° chamfers.
- 511 track segments and 173 vias, from 0.2 mm (USB) to 2.5 mm (mains) wide.

## Repository layout

```
hardware/          KiCad 9 project (schematic, PCB, custom DRC rules) + schematic PDF
fabrication/
  ESP32_Industrial_gerbers.zip   Upload this to the PCB manufacturer
  gerbers/                       Gerber X2 + Excellon drill files (unzipped)
  assembly/                      BOM, pick-and-place (origin: bottom-left corner), assembly drawing
docs/              Case study page (served with GitHub Pages)
```

## Ordering

- **PCB:** upload `fabrication/ESP32_Industrial_gerbers.zip`. Options: 2 layers, 1.6 mm, 1 oz copper (or 2 oz for 10 A relay loads). The milled slots are part of the board outline.
- **Assembly:** use `fabrication/assembly/BOM.csv` and `fabrication/assembly/pick_and_place.csv`. Order D3 as **SMBJ26CA** (bidirectional) and the relays with a **5 V coil**.

## Opening the project

Open `hardware/ESP32_Industrial.kicad_pro` in KiCad 9.0 or newer. It uses only KiCad's standard symbol, footprint and 3D libraries. The ESP32 module footprint is stored inside the board file, because its exposed pad was modified to use 0.3 mm thermal vias.

## License

© 2026 Nicolas Ramos. All rights reserved. This repository is published as a design portfolio. Contact me if you want to reuse the design.
