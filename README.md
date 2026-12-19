# TE0790 to Xilinx 14-pin JTAG Adapter

A small adapter board that lets a **Trenz Electronic TE0790-03** (XMOD FTDI JTAG adapter) be used in place of a
**Xilinx Platform Cable USB II** on FPGA boards with the 14-pin, 2 mm JTAG connector.

The output connector has the same pinout as the one on the Platform Cable USB II, so the ribbon cable supplied
with that programmer can be reused. The board has the same outline as the TE0790 (20.02 x 24.65 mm) and is laid
out for **2-layer CNC milling without plated through-holes**.

> **Status:** designed and rule-checked in KiCad 10, **not yet built or tested in hardware**.

![Board preview, top and bottom](onizleme.png)

## Features

- TMS, TCK, TDO and TDI routed to the Xilinx 14-pin pinout, with 33 Ω series resistors on TCK, TMS and TDI
- I/O voltage taken from the target's VREF pin
- TE0790 UART available on a separate 3-pin header (GND, RX, TX)
- Milling-friendly layout: 0.40 mm signal tracks, 0.50 mm VREF track, copper gaps wider than 0.31 mm, 7 wire vias

## Before you connect it

- The target must supply **3.3 V on VREF**. The absolute maximum on the TE0790 VIO pin is 3.75 V; a 5 V VREF will damage it.
- Set TE0790 DIP switch S2 to **ON, OFF, OFF, ON** (S2-1 to S2-4). With S2-3 ON, the TE0790 3.3 V supply is
  tied to the target's VREF.
- Do not write to the TE0790 EEPROM with FT_PROG. It erases the Xilinx license.

## Connections

| Signal | TE0790 (J1) | Xilinx 14-pin (J2) |
|---|---|---|
| VREF / VIO | 6 | 2 |
| TMS | 12 | 4 |
| TCK | 4 | 6 |
| TDO | 8 | 8 |
| TDI | 10 | 10 |
| GND | 1, 2 | 3, 5, 7, 9, 11 |
| Not connected | 5, 9, 11 | 1, 12, 13 (PGND), 14 (HALT) |

UART header J3: pin 1 GND, pin 2 RX (TE0790 input), pin 3 TX (TE0790 output).

## Parts

| Ref | Part | Side |
|---|---|---|
| J1 | 2x6 pin header, 2.54 mm | top, soldered on the bottom |
| J2 | Molex 87832-1420, 2x7, 2 mm, shrouded, SMT | bottom |
| J3 | 1x3 right-angle pin header, 2.54 mm | top |
| R1, R3 | 33 Ω, 0805 | bottom |
| R2 | 33 Ω, 1206 | top |
| C1 | 100 nF, 0805 | bottom |

## Milling

Gerber and Excellon files are in [`cnc/`](cnc/). The origin is the lower left corner of the board.

- Isolation width: 0.30 mm at most in total, over all passes
- Drills: 0.8 mm, 1.0 mm and 3.2 mm
- Mirror the bottom layer in the CAM program and align both sides with at least two pins

## Assembly

1. Put a wire through each of the 7 vias and solder it on both sides.
2. Solder R1, R3 and C1 on the bottom and R2 on the top.
3. Solder J2 on the bottom.
4. Insert J1 from the top and solder it on the bottom. Solder the RX and TX pins of J3 on the top.
5. Check for shorts between VREF and GND and between neighbouring pins before plugging in the TE0790.

## Repository contents

| Path | Content |
|---|---|
| `TE0790_Xilinx_JTAG_Adapter.kicad_*` | KiCad 10 project, schematic and PCB |
| `TE0790_Xilinx_JTAG_Adapter.pdf` | Schematic as PDF |
| `TE0790_Adapter.pretty/` | Custom footprint for J1 (the pin order is mirrored on purpose) |
| `cnc/` | Milling and drill files |
| `_yedek_v1.0_fabrika/` | Earlier v1.0 layout, drawn for fabrication with plated holes |
| `docs/` | Links to the reference documents |
| `NOTLAR.md` | Detailed design notes (in Turkish) |

## License

Copyright (c) 2026 Eren GEÇER

This source describes Open Hardware and is licensed under the CERN-OHL-P v2 (see [LICENSE](LICENSE)).
You may redistribute and modify this documentation and make products using it under the terms of the
[CERN-OHL-P v2](https://cern.ch/cern-ohl). This documentation is distributed WITHOUT ANY EXPRESS OR IMPLIED
WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE.
Please see the CERN-OHL-P v2 for applicable conditions.

The J1 footprint in `TE0790_Adapter.pretty/` is derived from the official KiCad libraries and remains under the
[KiCad library license](https://www.kicad.org/libraries/license/) (CC BY-SA 4.0 with an exception for designs).

## Disclaimer

This is an independent project. It is not affiliated with or endorsed by Trenz Electronic, AMD or Xilinx.
Product names are trademarks of their respective owners. Use at your own risk.
