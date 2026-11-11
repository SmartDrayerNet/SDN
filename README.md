# Smart DryerNet

**Open, low-cost monitoring for grain dryers, elevators and storage towers — built on ESP32 and Raspberry Pi 5.**

A one-person farm-tech project from Latvia by Āris · Instagram [@kombainiera_dzive](https://www.instagram.com/kombainiera_dzive/)

![SDN Connect on the Raspberry Pi 5 panel — live grain plant map](docs/images/panel_cover.jpg)

**Quick links:** [How it works](#how-it-works) · [Latest progress](#latest-progress--november-2026) · [Software](docs/SOFTWARE.md) · [Hardware](docs/HARDWARE.md) · [Build log](docs/BUILD_LOG.md) · [Roadmap](docs/ROADMAP.md) · [Support the project](#support-the-project)

---

## Why

Small and mid-size grain farms run their dryers, elevators and towers from separate relay panels.
Nobody sees the whole flow at once, problems at night (overheated burner air, a stopped elevator,
an overfilled bin) are noticed late, and tonnes, moisture and drying costs are written on paper — if at all.
Commercial SCADA systems are too expensive for sites like these.

Smart DryerNet puts the whole plant on one touch screen, live.

## What it does

| | |
|---|---|
| **Live plant map** | Grain routes, tower levels, dryer mode, temperatures, elevator speed and flow in t/h |
| **Alarms** | Overheating, stopped elevator, full bin, lost sensor — on the panel, office TV and phone |
| **Flow check** | Every grain connection is confirmed by sensors, or marked as stopped / operator-only / unknown |
| **Drying advisor** | Compares outlet moisture with the target and suggests the discharge-speed correction to the operator |
| **Incident replay** | Root cause and full chain of every incident (ESP32 → sensor → machine), replayed on the map |
| **On-site calibration** | Multi-point calibration of every sensor from the touch screen |
| **Reports** | Water removed, tonnes per day, shift notes, 14-day history, CSV / PDF export |
| **Roles** | User (no PIN), Master and Developer — with a permissions editor down to each sensor |

> **Monitoring only.** Smart DryerNet reads sensors and never switches machines — the existing control stays in charge.

## How it works

![Smart DryerNet system architecture](docs/images/system_architecture.jpg)

<details><summary>Text version</summary>


```
 Sensors                ESP32 nodes               SDN Connect                 Screens
 ───────                ───────────               ───────────                 ───────
 inductive RPM   ──┐    dryer node        ──┐     Raspberry Pi 5        ──┐   10.1" touch panel
 temp / humidity   ├──▶ elevator node       ├──▶  + Touch Display 2       ├─▶ office TV (read-only)
 DS18B20, HX711    │    tower node          │     Python server, MQTT     │   phone / laptop browser
 4–20 mA, JSN-SR04T│    Petkus cleaner node │     alarms, history,        │
 current clamps  ──┘    (Wi-Fi + MQTT, OTA)─┘     nightly backups       ──┘
```

</details>

Today every ESP32 node talks to the Pi over Wi-Fi + MQTT. For long links (100–200 m between steel silos and buildings) a LoRa extension is being planned and will be tested on site.

## Latest progress — November 2026

**SDN Connect V10 on the panel.** The Pi 5 with Touch Display 2 runs in an IP65 box with four ESP32 nodes online
(dryer, elevators, towers, Petkus cleaner). V10 adds an *Industrial PRO* diagnostics centre (Pi temperature, RAM, disk,
ESP32 Wi-Fi signal, firmware, stale or unbound sensors) and a cleaner everyday view for operators.

| Process view on the panel | Today view |
|---|---|
| ![Process view](docs/images/panel_process_view.jpg) | ![Today view](docs/images/panel_today_photo.jpg) |

| ESP32 node health | PIN access | Sensor calibration curve |
|---|---|---|
| ![ESP32 health](docs/images/panel_esp32_health_photo.jpg) | ![PIN keypad](docs/images/panel_pin_photo.jpg) | ![Calibration](docs/images/panel_calibration_photo.jpg) |

**Elevator RPM board, version 2.** Five opto-isolated channels on one ESP32, tested with three LJ12A3 inductive sensors —
the speed shows up live on the plant map.

| First perfboard (3 channels) | ESP32 on the new board | 5-channel board with sensors | Live test on the panel |
|---|---|---|---|
| ![First RPM board](docs/images/proto_rpm_perfboard_first.jpg) | ![ESP32 assembly](docs/images/proto_esp32_assembly.jpg) | ![RPM board with sensors](docs/images/proto_rpm_board_sensors.jpg) | ![RPM test on panel](docs/images/proto_rpm_board_on_panel.jpg) |

**SDN Sensor Hub V2.0 — routing in KiCad.** All input groups (power, elevators, motors, towers 4–20 mA, air/dryer, load cell,
grain moisture, ultrasonic level, flame + RS485) are placed and labelled; track routing is in progress before the first order.

![Sensor Hub V2.0 in KiCad](docs/images/pcb_hub_v2_kicad.jpg)

Full timeline: [docs/BUILD_LOG.md](docs/BUILD_LOG.md)

## Software

**SDN Dev** (macOS, Windows planned) — drag-and-drop plant designer with 140+ ready parts (intake pits, elevators, conveyors, towers,
dryers, cleaners, gates, ESP32 nodes) and a grain-flow simulator. Sensors are placed exactly where they will be mounted
and wired to ESP32 pins. The plant is drawn once and exported to the Pi as one `.sdnproj` file.

**SDN Connect** (Raspberry Pi 5) — the panel at the dryer: live plant map from real sensors, alarms, calibration centre
(multi-point curves, moisture per crop, flow weighing test, tower geometry), reports, three roles with a permissions
editor, nightly backups and safe updates with automatic rollback. Opens in any browser on the local network —
Windows or Mac computer, phone, tablet, office TV — with nothing to install. Monitoring only — it never switches machines.

Full description with screenshots: **[docs/SOFTWARE.md](docs/SOFTWARE.md)**

## Screenshots

![SDN Connect panel — Raspberry Pi 5 with Touch Display 2 in an IP65 enclosure](docs/images/panel_ip65.jpg)

*The SDN Connect panel: Raspberry Pi 5 + 10.1" Touch Display 2 in an IP65 enclosure, showing the live plant map.*

| Live plant map | Today view on the panel |
|---|---|
| ![Live plant map](docs/images/hmi_live.jpg) | ![Today view](docs/images/panel_today.jpg) |

| Calibration | Dryer and shift report |
|---|---|
| ![Calibration](docs/images/calibration.jpg) | ![Dryer report](docs/images/dryer_report.jpg) |

| Pi and node diagnostics | Office TV view with a critical alarm |
|---|---|
| ![Diagnostics](docs/images/diagnostics.jpg) | ![TV view](docs/images/tv_view.jpg) |

| SDN Dev — editor | SDN Dev — simulation |
|---|---|
| ![Editor](docs/images/dev_editor.jpg) | ![Simulation](docs/images/dev_simulation.jpg) |

## Hardware

### Prototypes

| First ESP32 node | Early 7" display | Critical alarm | Elevator RPM board |
|---|---|---|---|
| ![Node in box](docs/images/proto_enclosure.jpg) | ![7 inch](docs/images/proto_7inch.jpg) | ![Alarm](docs/images/proto_alarm.jpg) | ![RPM board](docs/images/proto_noria_board.jpg) |

### Elevator RPM board — working (November 2026)

![Elevator RPM board and live rpm on the plant map](docs/images/noria_rpm_working.jpg)

Three LJ12A3 12 V inductive sensors → PC817 optocouplers → ESP32 (GPIO 25/26/27) → MQTT → SDN Connect.
A metal target passing the sensor shows up as live elevator speed (rpm) on the plant map.
▶ [Short video](docs/images/noria_rpm_demo.mp4)

### Custom PCBs — V2 (designed, not yet manufactured)

A family of boards sharing the same building blocks: 12–24 V power with protection, ESP32 DevKit in sockets
with every pin broken out, RS485 / Modbus, and a status LED for every section.

![SDN Sensor Hub V2 — 3D preview](docs/images/pcb_hub_v2_3d.jpg)

| Manufacturer order preview | Board drawing |
|---|---|
| ![Green board preview](docs/images/pcb_hub_v2_green.jpg) | ![Hub drawing](docs/images/pcb_hub_v2_noesp.jpg) |

| Board | Size | Purpose |
|---|---|---|
| SDN Sensor Hub V2 | 210 × 160 mm | 3× elevator RPM, 3× motor current, 4× 4–20 mA, I²C air / dryer sensors, 1-Wire, load cell, moisture, 2× ultrasonic, flame |
| Elevator Node 3 / 5 | 176 × 120 mm | Speed (PNP/NPN, opto-isolated) + run status for 3 or 5 elevators |
| Tower Node | 176 × 120 mm | 3 towers: JSN-SR04T, 0–10 V or 4–20 mA level |
| Petkus Node | 176 × 168 mm | Grain moisture, vibration, flow load cell, RPM, run status, DS18B20 |
| Flow Node | 176 × 168 mm | 2× load cell, RPM, 2× analog inputs |
| Tower Node 20 | 230 × 184 mm | 20 towers, 4–20 mA / 0–10 V, 5× ADS1115 |
| Tower Node 20 JSN | 230 × 184 mm | 20 ultrasonic towers via buffers and multiplexers |

More renders: [docs/HARDWARE.md](docs/HARDWARE.md)

## Status

**Working now**
- SDN Connect V10 on Raspberry Pi 5 + 10.1" Touch Display 2 in an IP65 enclosure
- 4 ESP32 nodes online (dryer, elevators, towers, Petkus cleaner) with their own SDN-ESP32 firmware
- Plant designer and simulator (SDN Dev)
- Real sensors on the dryer node (air temperature and humidity)
- Elevator RPM board: opto-isolated inductive sensors, live rpm on the panel
- Remaining channels still run in test mode until their sensors are installed — always labelled as test data

**In progress**
- Mounting the elevator RPM sensors on the real elevators
- Replacing test channels with real sensors, node by node
- SDN Sensor Hub V2.0: routing in KiCad, then the first manufacturing order
- Status lights (green / yellow / red) on the dryer node

**Next**
- Field pilot on a working grain dryer for a full drying season
- LoRa test for long, obstructed links between buildings
- Industrial 4G router with remote access
- RS485 / Modbus devices (read-only)

See [docs/ROADMAP.md](docs/ROADMAP.md).

## Tech stack

ESP32 (Arduino, MQTT, OTA) · Raspberry Pi 5 · Python · Mosquitto MQTT · HTML / CSS / JavaScript touch UI ·
KiCad · sensors: LJ12A3 inductive, AM2302 / SHT31, DS18B20, HX711, ADS1115, JSN-SR04T, SCT-013

## About this repository

This repository holds the public project documentation: overview, screenshots, photos and hardware renders.
The source code and board files are not public at the moment.

## Support the project

Smart DryerNet is built by one person, in the evenings, with his own money — and I am still learning electronics as I go.
The hardest part right now is hardware: PCBs, ESP32 boards, sensors, a spare Raspberry Pi and test equipment.

If your company makes electronics, sensors, PCBs or tools and would like to support a real farm automation project,
I would be glad to test your products on a working grain plant and share honest results, photos and videos here and on Instagram.

## Contact

Āris · Latvia
- E-mail: [smartdrayernet@gmail.com](mailto:smartdrayernet@gmail.com)
- Instagram: [@kombainiera_dzive](https://www.instagram.com/kombainiera_dzive/)
