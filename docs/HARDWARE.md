# Hardware

## SDN USB-THT boards — manufactured by AISLER (December 2026)

[![PCBs by AISLER](https://img.shields.io/badge/PCBs_by-AISLER-ff8000)](https://aisler.net/?ref=github)

The first SDN boards that were actually manufactured. They were made by [AISLER](https://aisler.net/?ref=github)
as a bare-board sponsorship, and every board carries the AISLER logo. Support from
[TME](https://www.tme.eu/) and component samples from [Würth Elektronik](https://www.we-online.com/).

Design goals: small (AISLER prices by board area), all through-hole so they can be soldered by hand at home,
powered from the ESP32's USB or from 12–24 V with an optional 5 V module.

| Board | Size | Inputs |
|---|---|---|
| Sensor Hub | 132 × 108 mm | 3× RPM, 2× JSN-SR04T, 4× 4–20 mA towers, moisture, 2× air (I²C), thermocouple, flame, 3× motor current, HX711, 1-Wire |
| Dryer Node | 92 × 76 mm | Moisture, 2× level, 2× DS18B20, MCP9600 thermocouple, HX711, green / yellow / red lamps |
| Tower Node | 100 × 80 mm | 3 towers: JSN-SR04T or 4–20 mA (jumper per tower) |
| Petkus Node | 110 × 86 mm | Moisture, vibration, RPM, running, HX711, DS18B20 |
| Elevator Node 3 / 5 | 104 × 80 / 108 × 88 mm | RPM + running for 3 or 5 elevators |
| Flow Node | 110 × 86 mm | 2× HX711, 2× analogue, RPM |

All boards run one firmware (SDN-NODE 2.0); the board type is chosen on a phone during set-up.
Terminals and jumpers for every board are in the [Installer Guide](MANUALS.md).

![Boards as delivered](images/aisler_boards_delivered.jpg)

| Soldered and running | AISLER logo on the back |
|---|---|
| ![Running](images/aisler_four_boards_running.jpg) | ![AISLER logo](images/aisler_logo_dryer_back.jpg) |

| Petkus and Dryer Node | Dryer Node at the dryer |
|---|---|
| ![Petkus and Dryer](images/aisler_petkus_dryer_soldered.jpg) | ![At the dryer](images/aisler_dryer_node_at_dryer.jpg) |

## Elevator RPM Node V1.2

A dedicated 6-channel speed board with opto-isolated inputs and an LM2596 24 V → 5 V supply — the successor of the perfboard.

| Assembled | Perfboard and the bare board |
|---|---|
| ![RPM Node](images/rpm_node_v12.jpg) | ![Perfboard and PCB](images/rpm_perfboard_and_pcb.jpg) |

## Earlier designs — V2 (larger boards, not manufactured)

All boards are designed in KiCad as one family. Shared blocks:

- **Power 12–24 V DC** — PTC fuse, reverse-polarity diode, TVS, LM2596 5 V buck, AMS1117 3.3 V, separate PTC-protected sensor supply, IN / 5V / 3V3 LEDs and test points
- **ESP32 DevKit (30-pin)** in sockets, with 15 + 15 breakout contacts (pin headers or 2.54 mm screw terminals) next to the sockets
- **RS485 / Modbus** — SP3485, SM712 protection, bias resistors, 120 Ω termination jumper
- **Opto-isolated digital inputs** — LTV-814 AC-input optocouplers, so both PNP and NPN 12–24 V sensors work (one jumper)
- **Analog inputs** — 0–10 V divider or 4–20 mA shunt (jumper), ADS1115 16-bit ADC
- A labelled section, icon and status LED for every input group

> Renders below are generated from the board files. The V2 boards have not been manufactured yet.

## SDN Sensor Hub V2 — 210 × 160 mm

Latest layout — SDN Sensor Hub V2.0 in KiCad (routing in progress, November 2026):

![Hub V2.0 KiCad](images/pcb_hub_v2_kicad.jpg)


![Hub](images/pcb_hub_v2_noesp.jpg)

3D preview in the manufacturer's viewer:

![Hub 3D](images/pcb_hub_v2_3d.jpg)

Order preview:

![Hub green](images/pcb_hub_v2_green.jpg)

## Elevator Node 3 and 5 — 176 × 120 mm

![Elevator 3](images/pcb_elevator3.jpg)
![Elevator 5](images/pcb_elevator5.jpg)

## Tower Node — 176 × 120 mm

![Tower](images/pcb_tower.jpg)

## Petkus Node — 176 × 168 mm

![Petkus](images/pcb_petkus.jpg)

## Flow Node — 176 × 168 mm

![Flow](images/pcb_flow.jpg)

## Tower Node 20 and Tower Node 20 JSN — 230 × 184 mm

![Tower 20](images/pcb_tower20.jpg)
![Tower 20 JSN](images/pcb_tower20jsn.jpg)

## Elevator RPM perfboard — working

Version 2: ESP32 on the board and five opto-isolated channels, tested with three LJ12A3 inductive sensors.

| First board (3 channels) | Version 2 (5 channels) |
|---|---|
| ![First board](images/proto_rpm_perfboard_first.jpg) | ![Version 2](images/proto_rpm_board_sensors.jpg) |

Version 1:


![RPM board working](images/noria_rpm_working.jpg)

MT3608 boost 5 V → 12 V for the sensors, one PC817 per channel (2.2 kΩ LED resistor, 10 kΩ pull-up to 3.3 V).
Signal is 3.3 V without metal and 0 V with metal at the sensor. ▶ [Video](images/noria_rpm_demo.mp4)

## Prototypes

| | |
|---|---|
| ![Breadboard](images/proto_breadboard.jpg) | ![Node in box](images/proto_enclosure.jpg) |
| Breadboard stage | First node in an IP65 box |
| ![RPM board](images/proto_noria_board.jpg) | ![Panel](images/panel_hmi.jpg) |
| Elevator RPM perfboard | Pi 5 panel with the plant map |
