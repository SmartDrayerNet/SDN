# Manuals

Two manuals, each in English and Latvian. They are written for the people who will use and install Smart DryerNet
on a real grain dryer.

| Manual | For | English | Latviski |
|---|---|---|---|
| **User Guide** | Operators and supervisors: screen, alarms, phone notifications, calibration, daily work scenarios, troubleshooting | [PDF, 46 pages](manuals/SDN_Connect_User_Guide_EN.pdf) | [Lietotāja rokasgrāmata, 45 lpp.](manuals/SDN_Connect_Lietotaja_rokasgramata_LV.pdf) |
| **Installer Guide** | Electricians and installers: system planning, Raspberry Pi set-up, firmware, board set-up, every board's terminals and jumpers, sensor catalogue, commissioning checklist | [PDF, 31 pages](manuals/SDN_Connect_Installer_Guide_EN.pdf) | [Uzstādītāja rokasgrāmata, 31 lpp.](manuals/SDN_Connect_Uzstaditaja_rokasgramata_LV.pdf) |

Covers SDN Connect 12.2, SDN-NODE 2.0 firmware and the SDN USB-THT v1.0 boards made by [AISLER](https://aisler.net/?ref=github).

## What is inside

**User Guide**
- Safety: SDN monitors, it never replaces machine safety systems
- Screen layout, colours, dark mode, sign-in and the three roles
- Plant map, Today view, Control centre
- Alarms, rules, phone notifications (ntfy) and the black box
- Dryer, towers and batches, grain routes, flow monitoring
- Calibration: towers, temperatures, moisture against a hand meter, scales and flow
- Boards and board health with Wi-Fi signal history
- Work scenarios: start of season, a drying day, filling a tower, when an alarm sounds, a board goes offline, end of season

**Installer Guide**
- Planning: which board where, Wi-Fi coverage, power, bill of materials
- Raspberry Pi first start-up, PINs and roles, network
- Common board blocks and jumpers, signal types and wiring
- Loading the firmware and setting up a board from a phone
- One chapter per board: Sensor Hub, Dryer, Tower, Petkus, Elevator, Flow — terminals, jumpers and notes
- Sensor catalogue (incl. 4–20 mA radar level sensors) and mounting tips
- MQTT topics, commissioning checklist and handover record, troubleshooting, ESP32 pin maps

| From the User Guide | From the Installer Guide |
|---|---|
| ![Plant map](images/v12_plant_map.jpg) | ![Board set-up](images/v12_board_setup_phone.jpg) |
