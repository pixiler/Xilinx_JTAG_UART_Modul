# USB JTAG + UART Module for Xilinx / AMD FPGA Boards

A single USB board that provides **JTAG and a UART** for FPGA boards with the Xilinx 14-pin, 2 mm JTAG connector.
It is built around the **FTDI FT2232H** and is meant to do the job of a Xilinx Platform Cable USB II plus a
separate USB-UART adapter. Both interfaces run at the voltage of the target board.

> **Status:** rev 0.2, schematic and PCB finished and rule-checked in KiCad 10. **Not yet built or tested in hardware.**

![Top view](Xilinx_JTAG_UART_Modul_ust.png)
![Bottom view](Xilinx_JTAG_UART_Modul_alt.png)

## Features

- FT2232H, USB 2.0 High Speed, USB Type-C connector: channel A is JTAG, channel B is the UART
- I/O levels follow the target's VREF, 1.65 V to 5.5 V, through SN74LVC1T45 level shifters
- Separate VREF input for the UART, or one shared VREF, selected with a jumper
- Open-drain reset output (SRST) on pin 14 of the JTAG connector
- Same JTAG pinout as the Platform Cable USB II, so its ribbon cable can be reused
- ESD protection on the USB, JTAG and UART data lines, and 33 Ω series resistors on TCK, TMS, TDI, SRST, TX and RX
- LEDs for USB ready, target VREF present, UART TX and UART RX
- 4-layer board, 56 x 32 mm, all parts on the top side, 0603 or larger passives, three M3 holes

## Before you connect it

- The module is powered from USB only and **does not power the target**. The target must supply VREF.
- With no VREF, the outputs of that interface stay in high impedance.
- Do not apply more than 5.5 V to a VREF pin.

## Connections

### J2: JTAG, 2x7, 2 mm

| Pin | Signal | Direction (module side) |
|---|---|---|
| 2 | VREF_JTAG | input, supplied by the target |
| 4 | TMS | output |
| 6 | TCK | output |
| 8 | TDO | input |
| 10 | TDI | output |
| 14 | SRST | output, open drain |
| 3, 5, 7, 9, 11 | GND | |
| 13 | PGND | open; R29 (not fitted) ties it to GND |
| 1, 12 | Not connected | |

### J3: UART, 1x4, 2.54 mm

| Pin | Signal | Direction (module side) |
|---|---|---|
| 1 | GND | |
| 2 | RX | input, connect to the target's TX |
| 3 | TX | output, connect to the target's RX |
| 4 | VREF_UART | input, supplied by the target |

### JP1: UART voltage source

| Jumper | UART runs at |
|---|---|
| 1-2 (marked J3) | VREF_UART, from J3 pin 4 |
| 2-3 (marked JTAG) | VREF_JTAG, from J2 pin 2 |

## Speed

These figures are calculated, not measured.

- **JTAG:** the FT2232H can produce TCK at 30, 15, 10, 7.5 or 6 MHz and lower. The delay through the level shifters
  suggests a limit of about 12 MHz with a 3.3 V target and 9 MHz with a 1.8 V target, so 10 MHz and 7.5 MHz are the
  highest usable steps.
- **UART:** up to 12 Mbaud according to the FT2232H specification.

## First use: writing the EEPROM

Vivado recognises the module only after its EEPROM has been written. This is done over USB and needs no extra header.
In the Vivado Tcl console, with values of your own choice:

```tcl
program_ftdi -write -ftdi FT2232H -serial 000000000001 -vendor "my vendor" -board "JTAG-UART" -desc "JTAG UART module"
```

- **Unplug every other FTDI-based board first**, so that the command cannot overwrite the wrong EEPROM.
- Replug the module afterwards.
- `program_ftdi` is reported not to work in Vivado 2024.1. Use 2023.2, 2024.2 or another version.
- Do not copy the EEPROM image of a Digilent or Trenz product.

## Manufacturing

- Layer order: signals and parts, GND plane, +3.3 V plane, signals
- Smallest track 0.2 mm, smallest clearance 0.15 mm, vias 0.6 mm with 0.3 mm holes
- USB pair: top layer over the GND plane, no vias, 10.0 mm and 9.4 mm long. The tracks are 0.35 mm wide where they run
  apart and 0.27 mm with a 0.23 mm gap where they run together. A 2D field calculation gives about 85 to 98 Ω differential
  (target 90 Ω ± 15 %). It assumes a 1.6 mm, 4-layer stackup with 0.21 mm of 7628 prepreg (εr 4.4) under the top layer,
  so order a comparable stackup. Not measured.
- Resistor and capacitor references are not printed on the board; use the assembly drawing.
- Gerber files are not included yet.

## Repository contents

| Path | Content |
|---|---|
| `Xilinx_JTAG_UART_Modul.kicad_*` | KiCad 10 project, schematic and PCB |
| `Xilinx_JTAG_UART_Modul.pdf` | Schematic as PDF |
| `Xilinx_JTAG_UART_Modul_montaj.pdf` | Assembly drawing |
| `JTAG_UART_Modul.pretty/` | Footprints for J1 and J3, with the silkscreen trimmed at the board edge |
| `BOM_v0.2.xlsx` | Bill of materials with part numbers and approximate prices, and the pin connection table |

The notes in the schematic and the BOM are in Turkish.

## License

Copyright (c) 2026 Eren GEÇER

This source describes Open Hardware and is licensed under the CERN-OHL-P v2 (see [LICENSE](LICENSE)).
You may redistribute and modify this documentation and make products using it under the terms of the
[CERN-OHL-P v2](https://cern.ch/cern-ohl). This documentation is distributed WITHOUT ANY EXPRESS OR IMPLIED
WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE.
Please see the CERN-OHL-P v2 for applicable conditions.

The symbols and footprints in the design files, and those in `JTAG_UART_Modul.pretty/`, come from or are derived from the
official KiCad libraries and remain under the
[KiCad library license](https://www.kicad.org/libraries/license/) (CC BY-SA 4.0 with an exception for designs).

## Disclaimer

This is an independent project. It is not affiliated with or endorsed by AMD, Xilinx, FTDI, Digilent or Trenz Electronic.
Product names are trademarks of their respective owners. Use at your own risk.
