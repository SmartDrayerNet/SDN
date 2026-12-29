# Progress in detail

Everything built so far with photos and screenshots, newest first. The short version is on the [front page](../README.md), the timeline in the [build log](BUILD_LOG.md).

## SCADA schematic and built-in manual (SDN Connect V17)

SDN Connect V17 has a completely redrawn plant schematic, simpler navigation and a user manual inside the program.
Nothing was removed: all functions, roles and data are the same, and the classic SDN look is still available.

![SDN Connect V17 — SCADA schematic](images/v17_schematic_light.jpg)

**The schematic moves only when something really moves.** Equipment is drawn in calm grey. Colour has a meaning:

- **Blue pipe with moving yellow marks** — grain is flowing
- **Blue pipe with white marks** — flowing along the route the operator marked, not confirmed by a sensor
- **Grey pipe** — no flow · **red pipe** — a fault on this section
- **Green light** — the machine is running · **orange ▲** — warning (P2) · **red ■** — alarm (P1) · **dashed** — no data

| Dark mode | Blue bar hidden with one tap on ☰ |
|---|---|
| ![Dark mode](images/v17_schematic_dark.jpg) | ![Schematic with the side bar hidden](images/v17_schematic_wide.jpg) |

**Easier to find your way**
- **The SDN logo always leads home** — one tap closes everything and returns to the schematic
- **☰** hides or shows the side bar, and the schematic uses the free space
- **All** opens a map of every section with its live status: flow, alarms, dryer, elevators, fullest silo and boards
- Long pages are split into large tabs, and **Show all** still opens the whole page
- Buttons and check boxes are larger, for work with a finger on the touch panel

| Map of all sections | Alarm limits, split into tabs |
|---|---|
| ![Section map](images/v17_section_map.jpg) | ![Alarm limits](images/v17_limits_tabs.jpg) |

**The manual is inside SDN Connect.** 28 chapters in English and Latvian that work without internet.
*? How to use* on a section opens the right chapter, the search finds a word anywhere, and each role sees only the chapters
it can use. The same content is a printable booklet for the farm, with a one-page *Alarm? Do this* sheet to put up
next to the screen: **[download the User Manual](MANUALS.md)**.

![The manual inside SDN Connect](images/v17_manual.jpg)

**Key values with targets.** The most important sensors are shown as bars: the grey band is the **target**, the arrow is
the **value right now**, and the orange and red zones are the warning and alarm limits. Targets are set by tapping a value,
with a large on-screen number pad, because the Pi panel has no keyboard. The dryer outlet moisture target comes from the drying advisor.

![Setting a target with the on-screen number pad](images/scada_targets_keypad.jpg)

*Screens use the built-in demo mode with simulated data.*

## Phone app — your dryer in your pocket

Every farm owner, operator and service engineer can open their own dryer on the phone —
at the dryer or from anywhere — with an SDN icon on the home screen. No App Store needed: it is a web app served by
the Raspberry Pi itself, so it always matches the panel and updates together with SDN Connect.

![SDN phone app — home, live plant diagram, alarms, alarm limits and control](images/app_overview.jpg)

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
| ![Plant diagram in landscape](images/app_schema_landscape.jpg) | ![Home, charts and PIN](images/app_home_charts_pin.jpg) |

*Install: open `http://<pi-address>:8765/m` → iPhone: Safari → Share → Add to Home Screen · Android: Chrome ⋮ → Add to Home screen.
Screens use the built-in demo mode with simulated data.*

**New logo.** Smart DryerNet has a new logo, used from now on on the panel, the phone app, the website and here.

## December 2026 — SDN Connect V13

**SDN Connect V13 "Final"** — a cleaned-up, simpler panel for daily work. One clear menu without duplicates,
no version names or technical text for operators (technical details only for the developer role),
clean vector icons that render on the Pi, and the plant schematic as large as possible.

![SDN Connect V13 — live plant schematic](images/v13_shema.jpg)

**Alarm limits for everything.** One page — *Alarms → Limits* — sets a warning and an alarm level for every tower,
elevator, grain moisture, temperature, motor overload and grain flow, with a delay and who gets notified. Combined checks
watch whole chains too, for example *PETKUS is running but the elevator after it has stopped*. Limits use calibrated values.

| Alarm limits | Today at a glance |
|---|---|
| ![Alarm limits](images/v13_robezas.jpg) | ![Today](images/v13_sodiena.jpg) |

| Dryer overview | Drying advisor | Calibration |
|---|---|---|
| ![Dryer](images/v13_kalte.jpg) | ![Advisor](images/v13_padomdevejs.jpg) | ![Calibration](images/v13_kalibracija.jpg) |

**Many dryers, one overview.** Every client farm gets access only to its own dryer. For the integrator, a small
*My clients* tool shows all connected dryers on one screen — status, towers and alarms — over a secure private network.

![All client dryers on one screen](images/v13_klienti.jpg)

**Status lamps on the panel.** The green / yellow / red lamps in the dryer node enclosure can now be tested and
checked from *Boards → Health*.

*Screens above use the built-in demo mode with simulated data.*

## December 2026 — the first SDN boards

**The first real SDN boards are here — made by [AISLER](https://aisler.net/?ref=github).**
Six board types of the new *USB-THT* family arrived from AISLER: Sensor Hub, Dryer Node, Tower Node, Petkus Node,
Elevator Node (3 and 5) and Flow Node. They are small, all through-hole and hand-solderable, and powered from the ESP32's
USB or from 12–24 V. Four boards are already soldered and running: Sensor Hub, Dryer, Tower and Petkus.
Support from [TME](https://www.tme.eu/) and component samples from [Würth Elektronik](https://www.we-online.com/).

![Four SDN boards running: Sensor Hub, Tower, Petkus and Dryer Node](images/aisler_four_boards_running_2.jpg)

| Boards as delivered by AISLER | Petkus and Dryer Node soldered | AISLER logo on every sponsored board |
|---|---|---|
| ![Bare boards](images/aisler_boards_delivered.jpg) | ![Soldered](images/aisler_petkus_dryer_soldered.jpg) | ![AISLER logo](images/aisler_logo_sensor_hub.jpg) |

| Dryer Node at the real dryer | Back side — "PCB powered by AISLER" | Board health on the panel |
|---|---|---|
| ![Dryer Node at the dryer](images/aisler_dryer_node_at_dryer.jpg) | ![Dryer Node back](images/aisler_logo_dryer_back.jpg) | ![Health on panel](images/v12_health_on_panel.jpg) |

**One firmware for every board — plug in, set up, go.**
All boards now run the same ESP32 firmware, *SDN-NODE 2.0*. You plug in the ESP32, choose the board type on your
phone, enter the Wi-Fi, and the board finds the Raspberry Pi by itself and appears in SDN Connect with all its inputs.

| Board setup on a phone | New boards found in SDN Connect | Board health with Wi-Fi signal history |
|---|---|---|
| ![Board setup](images/v12_board_setup_phone.jpg) | ![Boards](images/v12_boards.jpg) | ![Board health](images/v12_board_health.jpg) |

**SDN Connect V12.** A rebuilt *Boards* section: each board brings its sensors with it, one button arranges them
on the plant map, and a new *Health* view shows signal, uptime, restarts and data for every board. Plus a proper
dark mode, staying signed in until you log out, and steady (non-flashing) status lamps.

| Plant map | Dark mode |
|---|---|
| ![Plant map](images/v12_plant_map.jpg) | ![Dark mode](images/v12_plant_map_dark.jpg) |

**Manuals.** A *User Manual* for owners and operators and an *Installer Guide* with every board's terminals, jumpers,
sensor catalogue and commissioning checklist — in English and Latvian. → **[Manuals](MANUALS.md)**

**On site.** The SDN Connect panel is mounted under the control cabinet of a working MEPU grain dryer.
Development and testing happen right there — panel, laptop and iPad hotspot.

| Panel on the MEPU dryer | Working at the dryer |
|---|---|
| ![Panel at the dryer](images/panel_mepu_installed.jpg) | ![Field work](images/field_work_setup.jpg) |


## Earlier — November 2026

**SDN Connect V10 on the panel.** The Pi 5 with Touch Display 2 runs in an IP65 box with four ESP32 nodes online
(dryer, elevators, towers, Petkus cleaner). V10 adds an *Industrial PRO* diagnostics centre (Pi temperature, RAM, disk,
ESP32 Wi-Fi signal, firmware, stale or unbound sensors) and a cleaner everyday view for operators.

| Process view on the panel | Today view |
|---|---|
| ![Process view](images/panel_process_view.jpg) | ![Today view](images/panel_today_photo.jpg) |

| ESP32 node health | PIN access | Sensor calibration curve |
|---|---|---|
| ![ESP32 health](images/panel_esp32_health_photo.jpg) | ![PIN keypad](images/panel_pin_photo.jpg) | ![Calibration](images/panel_calibration_photo.jpg) |

**Elevator RPM board, version 2.** Five opto-isolated channels on one ESP32, tested with three LJ12A3 inductive sensors —
the speed shows up live on the plant map.

| First perfboard (3 channels) | ESP32 on the new board | 5-channel board with sensors | Live test on the panel |
|---|---|---|---|
| ![First RPM board](images/proto_rpm_perfboard_first.jpg) | ![ESP32 assembly](images/proto_esp32_assembly.jpg) | ![RPM board with sensors](images/proto_rpm_board_sensors.jpg) | ![RPM test on panel](images/proto_rpm_board_on_panel.jpg) |

**SDN Sensor Hub V2.0 — routing in KiCad.** All input groups (power, elevators, motors, towers 4–20 mA, air/dryer, load cell,
grain moisture, ultrasonic level, flame + RS485) are placed and labelled; track routing is in progress before the first order.

![Sensor Hub V2.0 in KiCad](images/pcb_hub_v2_kicad.jpg)

Full timeline: [Build log](BUILD_LOG.md)

## Earlier screenshots

![SDN Connect panel — Raspberry Pi 5 with Touch Display 2 in an IP65 enclosure](images/panel_ip65.jpg)

*The SDN Connect panel: Raspberry Pi 5 + 10.1" Touch Display 2 in an IP65 enclosure, showing the live plant map.*

| Live plant map | Today view on the panel |
|---|---|
| ![Live plant map](images/hmi_live.jpg) | ![Today view](images/panel_today.jpg) |

| Calibration | Dryer and shift report |
|---|---|
| ![Calibration](images/calibration.jpg) | ![Dryer report](images/dryer_report.jpg) |

| Pi and node diagnostics | Office TV view with a critical alarm |
|---|---|
| ![Diagnostics](images/diagnostics.jpg) | ![TV view](images/tv_view.jpg) |

| SDN Dev — editor | SDN Dev — simulation |
|---|---|
| ![Editor](images/dev_editor.jpg) | ![Simulation](images/dev_simulation.jpg) |

### Prototypes

| First ESP32 node | Early 7" display | Critical alarm | Elevator RPM board |
|---|---|---|---|
| ![Node in box](images/proto_enclosure.jpg) | ![7 inch](images/proto_7inch.jpg) | ![Alarm](images/proto_alarm.jpg) | ![RPM board](images/proto_noria_board.jpg) |

### Elevator RPM board — working (November 2026)

![Elevator RPM board and live rpm on the plant map](images/noria_rpm_working.jpg)

Three LJ12A3 12 V inductive sensors → PC817 optocouplers → ESP32 (GPIO 25/26/27) → MQTT → SDN Connect.
A metal target passing the sensor shows up as live elevator speed (rpm) on the plant map.
▶ [Short video](images/noria_rpm_demo.mp4)
