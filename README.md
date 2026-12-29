<p align="center"><img src="docs/images/sdn_logo.png" alt="Smart DryerNet" width="640"></p>

<h3 align="center">Your whole grain dryer on one screen</h3>

<p align="center">Affordable monitoring for grain dryers, elevators and silos.<br>Built on a farm in Latvia with ESP32 and Raspberry Pi 5.</p>

<p align="center"><a href="https://smartdrayernet.lv/"><b>Website</b></a> · <a href="docs/SOFTWARE.md">Software</a> · <a href="docs/HARDWARE.md">Hardware</a> · <a href="docs/MANUALS.md">Manuals</a> · <a href="docs/PROGRESS.md">Progress with photos</a> · <a href="docs/ROADMAP.md">Roadmap</a> · <a href="https://www.instagram.com/kombainiera_dzive/">Instagram</a></p>

![SDN Connect V18, the live plant schematic](docs/images/v18_schematic.jpg)

## Why

On most small and mid-size farms the dryer, elevators and silos each have their own relay panel. Nobody sees the whole
grain flow at once. A stopped elevator or an overfilled silo at night is noticed too late, and tonnes, moisture and
drying costs are written on paper, if at all.

Smart DryerNet puts all of it on one touch screen at the dryer and on the phone.

> **Monitoring only.** SDN reads sensors, warns and advises. It never switches machines, and the existing control stays in charge.

## The system

| Part | What it is | State |
|---|---|---|
| **[SDN Connect](docs/SOFTWARE.md)** | The panel at the dryer: Raspberry Pi 5 with a 10.1" touch screen. Schematic, alarms, calibration, reports | V18 installed on the panel |
| **[SDN boards](docs/HARDWARE.md)** | Six types of ESP32 boards that read the sensors, all with one firmware | Manufactured, four types soldered and running |
| **Phone app** | The same plant on iPhone and Android, with roles and alarm acknowledgement | Working |
| **[License Center](docs/SOFTWARE.md#sdn-license-center)** | All dryers, clients and website requests in one place online | New, online since December 2026 |
| **SDN Dev** | Desktop program for drawing a plant and simulating the grain flow | Working |
| **[Website](https://smartdrayernet.lv/)** | Situation demo on the real schematic and a request form for a free visit | Online |

![Smart DryerNet system architecture](docs/images/system_architecture.jpg)

## New in SDN Connect V18

- **Connected to License Center.** One activation code links a dryer. It then reports temperature, moisture, tonnes, silo levels, elevators and alarms every 5 minutes
- **Works on site no matter what.** The schematic, sensors, on-screen alarms and calibration need neither internet nor a licence
- **Better season report**, now with water removed and moisture from manually entered batches
- **Safer rollback** to an earlier version, and fixes in the English interface

| Today at a glance | Drying advisor |
|---|---|
| ![Today](docs/images/v18_today.jpg) | ![Drying advisor](docs/images/v18_advisor.jpg) |
| **Alarm limits for every machine** | **Cost of every batch, in € per tonne** |
| ![Alarm limits](docs/images/v18_limits.jpg) | ![Drying costs](docs/images/v18_costs.jpg) |

## SDN License Center

Every connected dryer on one page: what is running, where there is an alarm, how full the silos are and which
subscription ends soon. Each client signs in with their own key and sees only their own dryers.
Requests from the website arrive here too.

![SDN License Center with sample farms](docs/images/license_center.jpg)

*Sample farms and sample data. The interface is in Latvian for now.*

## Phone app

![SDN phone app](docs/images/app_overview.jpg)

Live schematic, charts, alarms with acknowledgement and alarm limits. It is served by the Raspberry Pi itself, so there is
nothing to install from an app store. Messages also come through Telegram or ntfy, with quiet hours at night.

## Hardware

| Panel on a working MEPU dryer | Four SDN boards running |
|---|---|
| ![Panel at the dryer](docs/images/panel_mepu_installed.jpg) | ![SDN boards](docs/images/aisler_four_boards_running_2.jpg) |

| Board | Size | Purpose |
|---|---|---|
| Sensor Hub | 132 × 108 mm | Universal: 3× elevator RPM, 2× ultrasonic level, 4× 4–20 mA towers, moisture, 2× air sensor, thermocouple, flame, 3× motor current, load cell, 1-Wire |
| Dryer Node | 92 × 76 mm | Grain moisture, 2× level, 2× grain temperature, hot-air thermocouple, load cell, green / yellow / red status lamps |
| Tower Node | 100 × 80 mm | 3 towers: JSN-SR04T ultrasonic or 4–20 mA radar |
| Petkus Node | 110 × 86 mm | Cleaner: moisture, vibration, elevator RPM, running signal, load cell, grain temperature |
| Elevator Node 3 / 5 | 104 × 80 / 108 × 88 mm | Speed and running signal for 3 or 5 elevators |
| Flow Node | 110 × 86 mm | 2× load cell (impact plate / scales), 2× analogue, RPM |

Terminals, jumpers and wiring are in the [Installer Guide](docs/MANUALS.md), more photos and renders in [Hardware](docs/HARDWARE.md).

## Status

**In progress**

- Long-run test of SDN Connect V18 with real boards and sensors
- Mounting sensors on the real dryer, elevators and silos
- Soldering the Elevator and Flow nodes

**Next**

- 4–20 mA level sensors on the silos
- LoRa test for long links between silos and buildings
- A full drying season on a working dryer

What is already done and what comes later: [Roadmap](docs/ROADMAP.md).

## Tech stack

ESP32 (Arduino, MQTT, OTA) · Raspberry Pi 5 · Python · Mosquitto · HTML, CSS and JavaScript · Cloudflare Workers and D1 · KiCad

This repository holds the public documentation. The source code and board files are not public.

## Supporters

Smart DryerNet is built by one person with his own money. Thank you to the companies that help make it real:

**[AISLER](https://aisler.net/?ref=github)** made all SDN boards as a bare-board sponsorship ·
**[TME](https://www.tme.eu/)** (@tme.eu, @poweredby.tme.eu) ·
**[Würth Elektronik](https://www.we-online.com/)** ·
**[Everlight](https://everlighteurope.com/)** ·
**[WIZnet](https://wiznet.io/)** ·
**[Heltec Automation](https://heltec.org/)** ·
**[RAKwireless](https://www.rakwireless.com/)** ·
**[KYOCERA AVX](https://www.kyocera-avx.com/)** ·
**[Samtec](https://www.samtec.com/)** ·
**[Bourns](https://www.bourns.com/)**

Does your company make sensors, electronics or tools? I test them on a working grain plant and share honest results, photos and videos.

## Contact

Āris, Latvia · [smartdrayernet.lv](https://smartdrayernet.lv/) · [info@smartdrayernet.lv](mailto:info@smartdrayernet.lv) · [@kombainiera_dzive](https://www.instagram.com/kombainiera_dzive/)

*Program screens use the built-in demo mode with simulated data.*
