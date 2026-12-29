# Build log

A short timeline of how Smart DryerNet is being built. Newest first.

## Late December 2026

**Own domain and a new website**
Smart DryerNet moved to its own address: [smartdrayernet.lv](https://smartdrayernet.lv/). The site was then rewritten to be short
and clear: a demo of real situations on the SDN schematic, the main screens, questions and a request form, in Latvian and English.

![Website](images/website_home.jpg)

**SDN License Center is online**
All dryers, clients and website requests in one place. Each client sees only their own dryers, and every website request also arrives by e-mail.

![SDN License Center](images/license_center.jpg)

**SDN Connect V18**
Installed on the panel. It links to License Center with a one-time code and passes 303 automatic checks. The schematic, sensors
and on-screen alarms do not depend on the internet or a licence and keep working on site.

**SDN Connect V17 — a real SCADA schematic**
The plant schematic was redrawn from scratch: pipes, silos, elevators and the dryer now look and behave like an industrial
SCADA screen, and only things that really move are moving. The SDN logo always returns to the schematic, the side bar hides with
one tap, a section map shows where everything is with live status, and long pages are split into tabs. No function was removed.

![SDN Connect V17](images/v17_schematic_light.jpg)

**The manual moved into the program**
SDN Connect now explains itself: 28 chapters in English and Latvian, opened from the section you are in. A new printable
[User Manual](MANUALS.md) comes with it, including a one-page alarm sheet for the wall.

![User Manual](images/v17_user_manual.jpg)

**Industrial SCADA view**
SDN Connect V15 adds a second look next to the classic one: an Industrial SCADA view in light and dark,
following the ISA-101 high-performance HMI idea. Equipment in grey, colour only for confirmed grain flow, warnings and
alarms, movement only for what is really turning. Key values show a target band and a live arrow, and targets
can be set right on the touch panel with an on-screen number pad. Tested on the real panel and fixed
after the first day: the layout now works the same in every panel mode.

![SCADA view](images/scada_light.jpg)

**Phone app and a new logo**
SDN Connect V13.1 adds a phone app for owners, operators and service: the live plant diagram, charts, alarms with
acknowledgement, alarm limits and route indications — all by role. Smart DryerNet also got its new logo.

![Phone app](images/app_overview.jpg)

**SDN Connect V13**
A cleaned-up panel: one menu without duplicates, simple wording for operators, vector icons that render on the Pi,
and a new *Limits* page — warning and alarm levels for towers, elevators, moisture, temperatures, overloads and flow,
plus combined checks such as *PETKUS running but the elevator after it stopped*.

![Alarm limits](images/v13_robezas.jpg)

**Many sites and a website**
Secure remote access per client, a *My clients* overview of all dryers, and the project website:
[smartdrayernet.lv](https://smartdrayernet.lv/).
LoRa modules from [Heltec Automation](https://heltec.org/) and [RAKwireless](https://www.rakwireless.com/) are ready for the long-range tests.

## December 2026

**The AISLER boards arrived**
Six board types of the new USB-THT family were manufactured by [AISLER](https://aisler.net/?ref=github) as a sponsorship:
Sensor Hub, Dryer, Tower, Petkus, Elevator (3 / 5) and Flow. Support from [TME](https://www.tme.eu/) and component samples from
[Würth Elektronik](https://www.we-online.com/). Four boards are soldered by hand and online.

![Four boards online](images/aisler_four_boards_running_2.jpg)

**One firmware for all boards**
SDN-NODE 2.0 replaces the separate ESP32 programs. Plug in the ESP32, choose the board type on a phone, enter the Wi-Fi —
the board finds the Raspberry Pi by itself (by name, router or a network scan) and learns which project to report to.
The status lamps on the Dryer Node now light steadily: green, green + yellow for a warning, red for an alarm.

**SDN Connect V12**
The boards section was rebuilt from scratch: each board brings its own inputs, one button links them to the plant map,
offline boards can be removed, and a new *Health* view shows Wi-Fi signal history, uptime, restarts and data for every board.
Dark mode was reworked and the panel now stays signed in until *Log out* is pressed.

| Board health on the panel | Dryer Node at the dryer |
|---|---|
| ![Health](images/v12_health_on_panel.jpg) | ![Dryer Node](images/aisler_dryer_node_at_dryer.jpg) |

**Manuals**
A User Guide and an Installer Guide, in English and Latvian: [MANUALS.md](MANUALS.md).


## November 2026

**SDN Connect V10 and a cleaner daily view**
The panel software reached V10. A new *Industrial PRO* diagnostics centre shows Raspberry Pi temperature, memory and disk,
every ESP32 node's Wi-Fi signal, firmware and data age, and points out stale or unbound sensors. The everyday screens were
cleaned up: shorter texts, no developer labels, and a nightly self-refresh so the kiosk screen can run for weeks.
Updates are installed from the Mac with one command, with an automatic backup and rollback.

![Process view on the panel](images/panel_process_view.jpg)

**Four ESP32 nodes online**
Dryer, elevators, towers and Petkus cleaner nodes report to the Pi over Wi-Fi + MQTT. The node health page shows signal,
uptime, restarts, firmware and how many sensors deliver fresh data.

![ESP32 node health](images/panel_esp32_health_photo.jpg)

**Elevator RPM board — from 3 to 5 channels**
The first perfboard used a small boost converter (5 V → 12 V) and three PC817 optocouplers. The new board carries the ESP32
directly and has five opto-isolated channels. Tested with three LJ12A3 inductive sensors: a metal target passing the sensor
appears as live elevator speed on the plant map.

| First board | New board | Testing on the panel |
|---|---|---|
| ![First](images/proto_rpm_perfboard_first.jpg) | ![New](images/proto_rpm_board_sensors.jpg) | ![Test](images/proto_rpm_board_on_panel.jpg) |

![Wiring the ESP32](images/proto_esp32_wiring.jpg)

**SDN Sensor Hub V2.0 in KiCad**
The universal sensor board got its final layout with labelled sections for every input group. Routing is in progress.

![KiCad layout](images/pcb_hub_v2_kicad.jpg)

**Calibration on the touch screen**
Sensor curves are now calibrated directly on the panel, with a live graph of the old curve, new curve and current RAW value.

![Calibration on the panel](images/panel_calibration_photo.jpg)

## Earlier

- Plant designer and simulator (SDN Dev) with a large equipment library
- First ESP32 node on a breadboard, then in an IP65 box
- Early 7" display, then Raspberry Pi 5 with the 10.1" Touch Display 2
- First real sensors on the dryer node (air temperature and humidity)
- V2 PCB family designed: Sensor Hub, elevator, tower, Petkus and flow nodes

Follow the progress on Instagram: [@kombainiera_dzive](https://www.instagram.com/kombainiera_dzive/)
