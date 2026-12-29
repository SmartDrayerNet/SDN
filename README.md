<p align="center"><img src="docs/images/sdn_logo.png" alt="Smart DryerNet" width="640"></p>

<h3 align="center">Your whole grain dryer on one screen</h3>

<p align="center">Affordable monitoring for grain dryers, elevators and silos.<br>Built on a farm in Latvia with ESP32 and Raspberry Pi 5.</p>

<p align="center"><a href="https://smartdrayernet.lv/"><b>Website</b></a> · <a href="docs/SOFTWARE.md">Software</a> · <a href="docs/HARDWARE.md">Hardware</a> · <a href="docs/MANUALS.md">Manuals</a> · <a href="docs/BUILD_LOG.md">Build log</a> · <a href="docs/ROADMAP.md">Roadmap</a> · <a href="https://www.instagram.com/kombainiera_dzive/">Instagram</a></p>

![SDN Connect V18, the live plant schematic](docs/images/v18_schematic.jpg)

## Why

On most small and mid-size farms the dryer, elevators and silos each have their own relay panel. Nobody sees the whole
grain flow at once. A stopped elevator or an overfilled silo at night is noticed too late, and tonnes, moisture and
drying costs are written on paper, if at all.

Smart DryerNet puts all of it on one touch screen at the dryer and on the phone.

> **Monitoring only.** SDN reads sensors, warns and advises. It never switches machines, and the existing control stays in charge.

## What it does

| | |
|---|---|
| **Live plant map** | Grain routes, tower levels, dryer mode, temperatures, elevator speed and flow in t/h |
| **Alarms** | Overheating, stopped elevator, full bin, lost sensor — on the panel, office TV and phone |
| **Alarm limits** | Warning and alarm levels for every tower, elevator, moisture, temperature, overload and flow — set on the panel |
| **Phone notifications** | Telegram / ntfy messages with quiet hours; most important first |
| **Phone app** | The live plant diagram, values, charts, alarms with acknowledgement, alarm limits and route indications on iPhone and Android — from anywhere |
| **Many sites** | Each farm sees only its own dryer; the integrator sees all of them on one overview |
| **Flow check** | Every grain connection is confirmed by sensors, or marked as stopped / operator-only / unknown |
| **Drying advisor** | Compares outlet moisture with the target and suggests the discharge-speed correction to the operator |
| **Incident replay** | Root cause and full chain of every incident (ESP32 → sensor → machine), replayed on the map |
| **On-site calibration** | Multi-point calibration of every sensor from the touch screen |
| **Built-in manual** | 28 chapters in English and Latvian, opened from the section you are in, plus a printable booklet |
| **Reports** | Water removed, tonnes per day, shift notes, 14-day history, CSV / PDF export |
| **Roles** | User (no PIN), Master and Developer — with a permissions editor down to each sensor |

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

![SDN Connect on the Raspberry Pi 5 panel](docs/images/panel_cover.jpg)

*The real panel: Raspberry Pi 5 with a 10.1" touch screen in an IP65 enclosure.*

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

## SCADA schematic and built-in manual

SDN Connect V17 has a completely redrawn plant schematic, simpler navigation and a user manual inside the program.
Nothing was removed: all functions, roles and data are the same, and the classic SDN look is still available.

![SDN Connect V17 — SCADA schematic](docs/images/v17_schematic_light.jpg)

**The schematic moves only when something really moves.** Equipment is drawn in calm grey. Colour has a meaning:

- **Blue pipe with moving yellow marks** — grain is flowing
- **Blue pipe with white marks** — flowing along the route the operator marked, not confirmed by a sensor
- **Grey pipe** — no flow · **red pipe** — a fault on this section
- **Green light** — the machine is running · **orange ▲** — warning (P2) · **red ■** — alarm (P1) · **dashed** — no data

| Dark mode | Blue bar hidden with one tap on ☰ |
|---|---|
| ![Dark mode](docs/images/v17_schematic_dark.jpg) | ![Schematic with the side bar hidden](docs/images/v17_schematic_wide.jpg) |

**Easier to find your way**
- **The SDN logo always leads home** — one tap closes everything and returns to the schematic
- **☰** hides or shows the side bar, and the schematic uses the free space
- **All** opens a map of every section with its live status: flow, alarms, dryer, elevators, fullest silo and boards
- Long pages are split into large tabs, and **Show all** still opens the whole page
- Buttons and check boxes are larger, for work with a finger on the touch panel

| Map of all sections | Alarm limits, split into tabs |
|---|---|
| ![Section map](docs/images/v17_section_map.jpg) | ![Alarm limits](docs/images/v17_limits_tabs.jpg) |

**The manual is inside SDN Connect.** 28 chapters in English and Latvian that work without internet.
*? How to use* on a section opens the right chapter, the search finds a word anywhere, and each role sees only the chapters
it can use. The same content is a printable booklet for the farm, with a one-page *Alarm? Do this* sheet to put up
next to the screen: **[download the User Manual](docs/MANUALS.md)**.

![The manual inside SDN Connect](docs/images/v17_manual.jpg)

**Key values with targets.** The most important sensors are shown as bars: the grey band is the **target**, the arrow is
the **value right now**, and the orange and red zones are the warning and alarm limits. Targets are set by tapping a value,
with a large on-screen number pad, because the Pi panel has no keyboard. The dryer outlet moisture target comes from the drying advisor.

![Setting a target with the on-screen number pad](docs/images/scada_targets_keypad.jpg)

*Screens use the built-in demo mode with simulated data.*

## Phone app — your dryer in your pocket

Every farm owner, operator and service engineer can open their own dryer on the phone —
at the dryer or from anywhere — with an SDN icon on the home screen. No App Store needed: it is a web app served by
the Raspberry Pi itself, so it always matches the panel and updates together with SDN Connect.

![SDN phone app — home, live plant diagram, alarms, alarm limits and control](docs/images/app_overview.jpg)

| Tab | What you get |
|---|---|
| **Home** | All good / warnings at a glance, dryer moisture in → out, temperatures, today's values, **water removed**, silo levels and drying advice |
| **Plant** | The same live plant diagram as on the panel — drag with one finger, pinch to zoom, turn the phone for the full view |
| **Charts** | Moisture, temperatures, grain flow and silo levels over 30 min, 1 h or 3 h, plus the last 14 days (grain t, water t) |
| **Alarms** | Active alarms with **Acknowledge**, alarm limits that can be changed on the phone, and the event history |
| **Control** | Diverter direction (which silo fills), dryer mode, unloading and silo outlet — indications only, machines are never switched |

**Same roles, same rules.** The app uses exactly the SDN Connect roles (User, Master, Developer) and every request is
checked on the Pi. Without a PIN a remote viewer can change nothing; a Master PIN allows acknowledging alarms and
indicating routes. Each client reaches only their own dryer over a private, encrypted network (Tailscale), while the
integrator sees all dryers in one overview.

| Full plant view with the phone turned | Home, charts and PIN login |
|---|---|
| ![Plant diagram in landscape](docs/images/app_schema_landscape.jpg) | ![Home, charts and PIN](docs/images/app_home_charts_pin.jpg) |

*Install: open `http://<pi-address>:8765/m` → iPhone: Safari → Share → Add to Home Screen · Android: Chrome ⋮ → Add to Home screen.
Screens use the built-in demo mode with simulated data.*

## Website

[smartdrayernet.lv](https://smartdrayernet.lv/) in Latvian and English: a demo of real situations on the SDN schematic, the main screens, questions and a request form for a free visit.

[![Smart DryerNet website](docs/images/website_home.jpg)](https://smartdrayernet.lv/)

## December 2026 — SDN Connect V13

**SDN Connect V13 "Final"** — a cleaned-up, simpler panel for daily work. One clear menu without duplicates,
no version names or technical text for operators (technical details only for the developer role),
clean vector icons that render on the Pi, and the plant schematic as large as possible.

![SDN Connect V13 — live plant schematic](docs/images/v13_shema.jpg)

**Alarm limits for everything.** One page — *Alarms → Limits* — sets a warning and an alarm level for every tower,
elevator, grain moisture, temperature, motor overload and grain flow, with a delay and who gets notified. Combined checks
watch whole chains too, for example *PETKUS is running but the elevator after it has stopped*. Limits use calibrated values.

| Alarm limits | Today at a glance |
|---|---|
| ![Alarm limits](docs/images/v13_robezas.jpg) | ![Today](docs/images/v13_sodiena.jpg) |

| Dryer overview | Drying advisor | Calibration |
|---|---|---|
| ![Dryer](docs/images/v13_kalte.jpg) | ![Advisor](docs/images/v13_padomdevejs.jpg) | ![Calibration](docs/images/v13_kalibracija.jpg) |

**Many dryers, one overview.** Every client farm gets access only to its own dryer. For the integrator, a small
*My clients* tool shows all connected dryers on one screen — status, towers and alarms — over a secure private network.

![All client dryers on one screen](docs/images/v13_klienti.jpg)

**Status lamps on the panel.** The green / yellow / red lamps in the dryer node enclosure can now be tested and
checked from *Boards → Health*.

*Screens above use the built-in demo mode with simulated data.*

## December 2026 — the first SDN boards

**The first real SDN boards are here — made by [AISLER](https://aisler.net/?ref=github).**
Six board types of the new *USB-THT* family arrived from AISLER: Sensor Hub, Dryer Node, Tower Node, Petkus Node,
Elevator Node (3 and 5) and Flow Node. They are small, all through-hole and hand-solderable, and powered from the ESP32's
USB or from 12–24 V. Four boards are already soldered and running: Sensor Hub, Dryer, Tower and Petkus.
Support from [TME](https://www.tme.eu/) and component samples from [Würth Elektronik](https://www.we-online.com/).

![Four SDN boards running: Sensor Hub, Tower, Petkus and Dryer Node](docs/images/aisler_four_boards_running_2.jpg)

| Boards as delivered by AISLER | Petkus and Dryer Node soldered | AISLER logo on every sponsored board |
|---|---|---|
| ![Bare boards](docs/images/aisler_boards_delivered.jpg) | ![Soldered](docs/images/aisler_petkus_dryer_soldered.jpg) | ![AISLER logo](docs/images/aisler_logo_sensor_hub.jpg) |

| Dryer Node at the real dryer | Back side — "PCB powered by AISLER" | Board health on the panel |
|---|---|---|
| ![Dryer Node at the dryer](docs/images/aisler_dryer_node_at_dryer.jpg) | ![Dryer Node back](docs/images/aisler_logo_dryer_back.jpg) | ![Health on panel](docs/images/v12_health_on_panel.jpg) |

**One firmware for every board — plug in, set up, go.**
All boards now run the same ESP32 firmware, *SDN-NODE 2.0*. You plug in the ESP32, choose the board type on your
phone, enter the Wi-Fi, and the board finds the Raspberry Pi by itself and appears in SDN Connect with all its inputs.

| Board setup on a phone | New boards found in SDN Connect | Board health with Wi-Fi signal history |
|---|---|---|
| ![Board setup](docs/images/v12_board_setup_phone.jpg) | ![Boards](docs/images/v12_boards.jpg) | ![Board health](docs/images/v12_board_health.jpg) |

**SDN Connect V12.** A rebuilt *Boards* section: each board brings its sensors with it, one button arranges them
on the plant map, and a new *Health* view shows signal, uptime, restarts and data for every board. Plus a proper
dark mode, staying signed in until you log out, and steady (non-flashing) status lamps.

| Plant map | Dark mode |
|---|---|
| ![Plant map](docs/images/v12_plant_map.jpg) | ![Dark mode](docs/images/v12_plant_map_dark.jpg) |

**Manuals.** A *User Manual* for owners and operators and an *Installer Guide* with every board's terminals, jumpers,
sensor catalogue and commissioning checklist — in English and Latvian. → **[docs/MANUALS.md](docs/MANUALS.md)**

**On site.** The SDN Connect panel is mounted under the control cabinet of a working MEPU grain dryer.
Development and testing happen right there — panel, laptop and iPad hotspot.

| Panel on the MEPU dryer | Working at the dryer |
|---|---|
| ![Panel at the dryer](docs/images/panel_mepu_installed.jpg) | ![Field work](docs/images/field_work_setup.jpg) |


## Earlier — November 2026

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

### SDN boards — USB-THT family (manufactured by AISLER, December 2026)

Small, hand-solderable boards that share the same building blocks: ESP32 DevKit in a socket, power from USB or 12–24 V
(with an optional 5 V module), opto-isolated speed and run inputs for NPN or PNP sensors, 0–10 V / 4–20 mA analogue
inputs with an ADS1115, and spare pins. All of them run the same *SDN-NODE* firmware.

| Board | Size | Purpose |
|---|---|---|
| Sensor Hub | 132 × 108 mm | Universal: 3× elevator RPM, 2× ultrasonic level, 4× 4–20 mA towers, moisture, 2× air sensor, thermocouple, flame, 3× motor current, load cell, 1-Wire |
| Dryer Node | 92 × 76 mm | Grain moisture, 2× level, 2× grain temperature, hot-air thermocouple, load cell, green / yellow / red status lamps |
| Tower Node | 100 × 80 mm | 3 towers: JSN-SR04T ultrasonic or 4–20 mA radar |
| Petkus Node | 110 × 86 mm | Cleaner: moisture, vibration, elevator RPM, running signal, load cell, grain temperature |
| Elevator Node 3 / 5 | 104 × 80 / 108 × 88 mm | Speed and running signal for 3 or 5 elevators |
| Flow Node | 110 × 86 mm | 2× load cell (impact plate / scales), 2× analogue, RPM |

Terminals, jumpers and wiring for every board: [Installer Guide](docs/MANUALS.md).

| Four boards online | Sensor Hub before soldering |
|---|---|
| ![Boards online](docs/images/aisler_four_boards_running.jpg) | ![Sensor Hub](docs/images/aisler_sensor_hub_bare.jpg) |

### Earlier designs — V2 (larger boards, not manufactured)

![SDN Sensor Hub V2 — 3D preview](docs/images/pcb_hub_v2_3d.jpg)

More renders: [docs/HARDWARE.md](docs/HARDWARE.md)

## Status

**Working now**
- SDN Connect on Raspberry Pi 5 + 10.1" Touch Display 2 in an IP65 enclosure (current software version: V18.0)
- SCADA schematic, light and dark, next to the classic look; section map; key values with targets; on-screen number pad
- User manual inside the program, in English and Latvian
- Phone app for iPhone and Android: live plant diagram, charts, alarms with acknowledgement, limits and route indications — by role
- Alarm limits for towers, elevators, moisture, temperatures, overloads and flow, with phone notifications
- Secure remote access; each client sees only their own dryer, the integrator sees all
- SDN License Center: all dryers, clients, history and website requests online
- Project website: [smartdrayernet.lv](https://smartdrayernet.lv/)
- Six AISLER board types manufactured; Sensor Hub, Dryer, Tower and Petkus nodes soldered and online
- One firmware (SDN-NODE 2.0) for all boards, set up from a phone, finds the Pi automatically
- Plant designer and simulator (SDN Dev)
- Elevator RPM sensing with opto-isolated inductive sensors, live rpm on the panel
- User Manual and Installer Guide in English and Latvian

**In progress**
- Soldering the Elevator and Flow nodes
- ADS1115 modules for the analogue inputs (moisture, vibration, 4–20 mA)
- Mounting the sensors on the real dryer, elevators and towers
- Long-run test of SDN Connect V18 with real boards and sensors

**Next**
- Industrial 4–20 mA level sensors on the towers
- Field pilot on a working grain dryer for a full drying season
- Industrial 4G router with remote access
- RS485 / Modbus devices (read-only)

See [docs/ROADMAP.md](docs/ROADMAP.md).

## Tech stack

ESP32 (Arduino, MQTT, OTA) · LoRa (Heltec, RAKwireless, in testing) · Raspberry Pi 5 · Python · Mosquitto · HTML, CSS and JavaScript · Cloudflare Workers and D1 · KiCad · sensors: LJ12A3 inductive, SHT31 / AHT20, DS18B20, MCP9600 thermocouple, HX711, ADS1115, JSN-SR04T, SCT-013, 4–20 mA radar

This repository holds the public documentation. The source code and board files are not public.

## Supporters

Smart DryerNet is built by one person, with his own money. These companies help make it real — thank you!

| | |
|---|---|
| [![AISLER](https://img.shields.io/badge/AISLER-PCB_manufacturing-ff8000?style=for-the-badge)](https://aisler.net/?ref=github) | **[AISLER](https://aisler.net/?ref=github)** manufactured all SDN boards of the USB-THT family as a bare-board sponsorship. Every sponsored board carries the AISLER logo. |
| [![TME](https://img.shields.io/badge/TME-Supporter-0068b3?style=for-the-badge)](https://www.tme.eu/) | **[TME — Transfer Multisort Elektronik](https://www.tme.eu/)** supports Smart DryerNet — thank you for believing in the project. Follow them: @tme.eu · @poweredby.tme.eu |
| [![Würth Elektronik](https://img.shields.io/badge/W%C3%BCrth_Elektronik-Component_samples-cc0000?style=for-the-badge)](https://www.we-online.com/) | **[Würth Elektronik](https://www.we-online.com/)** provided free samples: connectors, capacitors and LEDs. |
| [![Heltec](https://img.shields.io/badge/Heltec_Automation-LoRa-00a0e9?style=for-the-badge)](https://heltec.org/) | **[Heltec Automation](https://heltec.org/)** supports Smart DryerNet with LoRa hardware for the long-range tests between silos and buildings. |
| [![RAKwireless](https://img.shields.io/badge/RAKwireless-LoRa-1a1a1a?style=for-the-badge)](https://www.rakwireless.com/) | **[RAKwireless](https://www.rakwireless.com/)** supports Smart DryerNet with LoRa modules for the long-range tests. |
| [![Everlight](https://img.shields.io/badge/Everlight-Supporter-0b1730?style=for-the-badge)](https://everlighteurope.com/) | **[Everlight](https://everlighteurope.com/)** supports Smart DryerNet with hardware for the prototypes. |
| [![WIZnet](https://img.shields.io/badge/WIZnet-Supporter-0b1730?style=for-the-badge)](https://wiznet.io/) | **[WIZnet](https://wiznet.io/)** supports Smart DryerNet with hardware for the prototypes. |
| [![KYOCERA AVX](https://img.shields.io/badge/KYOCERA_AVX-Supporter-0b1730?style=for-the-badge)](https://www.kyocera-avx.com/) | **[KYOCERA AVX](https://www.kyocera-avx.com/)** supports Smart DryerNet with hardware for the prototypes. |
| [![Samtec](https://img.shields.io/badge/Samtec-Supporter-0b1730?style=for-the-badge)](https://www.samtec.com/) | **[Samtec](https://www.samtec.com/)** supports Smart DryerNet with hardware for the prototypes. |
| [![Bourns](https://img.shields.io/badge/Bourns-Supporter-0b1730?style=for-the-badge)](https://www.bourns.com/) | **[Bourns](https://www.bourns.com/)** supports Smart DryerNet with hardware for the prototypes. |

### Support the project

The hardest part is still hardware: sensors, ESP32 boards, a spare Raspberry Pi and test equipment.
If your company makes electronics, sensors, PCBs or tools and would like to support a real farm automation project,
I will test your products on a working grain plant and share honest results, photos and videos here and on Instagram.

## Contact

Āris, Latvia · [smartdrayernet.lv](https://smartdrayernet.lv/) · [info@smartdrayernet.lv](mailto:info@smartdrayernet.lv) · [@kombainiera_dzive](https://www.instagram.com/kombainiera_dzive/)

*Program screens use the built-in demo mode with simulated data.*
