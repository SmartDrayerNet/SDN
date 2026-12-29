# Roadmap

## Done
- [x] SDN Dev plant designer with part library and simulator
- [x] SDN Connect on Raspberry Pi 5 + Touch Display 2 (live map, alarms, calibration, reports, roles, backups)
- [x] Panel built into an IP65 enclosure
- [x] Read-only office TV view
- [x] ESP32 node firmware with MQTT and OTA updates; 4 nodes online
- [x] First real sensors on the dryer node (air temperature and humidity)
- [x] V2 PCB family designed (Hub + node boards)
- [x] Elevator RPM board (opto-isolated inductive sensors) — working, live rpm in SDN Connect
- [x] SDN Connect V10: Industrial PRO diagnostics (Pi health, ESP32 signal and firmware, stale / unbound sensors)
- [x] Safe one-command updates from the Mac with automatic backup and rollback
- [x] First manufactured SDN boards (AISLER USB-THT family, 6 types)
- [x] One firmware (SDN-NODE 2.0) for all boards, set up from a phone, finds the Pi automatically
- [x] SDN Connect V12: rebuilt Boards section and board Health view
- [x] Green / yellow / red status lights on the dryer node
- [x] User Guide and Installer Guide (English and Latvian)
- [x] SDN Connect V13: cleaned-up menu, alarm limits for every tower, elevator, moisture, temperature, overload and flow
- [x] Phone notifications (Telegram / ntfy) and secure remote access
- [x] Multi-site overview: each client sees their own dryer, the integrator sees all
- [x] Project website
- [x] Phone app (iPhone / Android): plant diagram, charts, alarms with acknowledgement, limits, route indications
- [x] New Smart DryerNet logo
- [x] SDN Connect V15: Industrial SCADA view (ISA-101) in light and dark, switchable with the classic look
- [x] Key values with target band and live arrow; targets set on the touch panel with an on-screen number pad
- [x] Editable site name on the panel and in the phone app
- [x] SDN Connect V17: redrawn SCADA schematic, section map, long pages split into tabs, larger touch targets
- [x] SDN Connect V18: licence and link to License Center
- [x] SDN License Center online: all dryers, clients, history and website requests
- [x] Own domain and a new website: [smartdrayernet.lv](https://smartdrayernet.lv/)
- [x] User manual inside SDN Connect (English and Latvian) and a new printable User Manual

## In progress
- [ ] Long-run test of SDN Connect V18 with real boards and sensors
- [ ] Mounting the RPM sensors on the real elevators
- [ ] Replacing test channels with real sensors, node by node
- [ ] Soldering the Elevator and Flow nodes
- [ ] ADS1115 modules for moisture, vibration and 4–20 mA inputs
- [ ] English interface for License Center

## Next
- [ ] Industrial 4–20 mA level sensors on the towers
- [ ] Field pilot on a working grain dryer for a full drying season
- [ ] LoRa test for long links (100–200 m between steel silos and buildings) with Heltec and RAKwireless modules
- [ ] Industrial 4G router with remote access
- [ ] RS485 / Modbus devices (energy meters, drives — read-only)
- [ ] Motor current monitoring with clamp-on sensors
- [ ] Regular build-log updates on Instagram and here
