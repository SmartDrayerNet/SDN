# Manuals

Two manuals, each in English and Latvian. They are written for the people who will use and install Smart DryerNet
on a real grain dryer.

| Manual | For | English | Latviski |
|---|---|---|---|
| **User Manual** | Owners and operators: screen, schematic, alarms, dryer and towers, calibration, limits, phone, troubleshooting | [PDF, 24 pages](manuals/SDN_Connect_User_Guide_EN.pdf) | [Lietošanas instrukcija, 24 lpp.](manuals/SDN_Connect_Lietotaja_rokasgramata_LV.pdf) |
| **Installer Guide** | Electricians and installers: system planning, Raspberry Pi set-up, firmware, board set-up, every board's terminals and jumpers, sensor catalogue, commissioning checklist | [PDF, 31 pages](manuals/SDN_Connect_Installer_Guide_EN.pdf) | [Uzstādītāja rokasgrāmata, 31 lpp.](manuals/SDN_Connect_Uzstaditaja_rokasgramata_LV.pdf) |

The User Manual covers SDN Connect 17.3. The Installer Guide covers the SDN USB-THT v1.0 boards made by
[AISLER](https://aisler.net/?ref=github) and the SDN-NODE 2.0 firmware; its screenshots are from SDN Connect 12.2.

![Pages from the User Manual](images/v17_user_manual.jpg)

**The User Manual is also inside SDN Connect** (*View ▾ → User manual*), with search, a *? How to use* button on each section
and chapters matched to the user's role.

## What is inside

**User Manual**
- What SDN does and does not do: it monitors, it never replaces machine safety systems
- The first 5 minutes: the main screen with numbered explanations
- How to read the schematic, and how to mark where the grain goes
- What to do when there is an alarm, with a table of the most common ones
- Dryer and advisor, towers and grain batches, drying costs, reports
- Step-by-step calibration of tower level, grain flow and moisture
- Warning limits, phone messages, maintenance and motor hours
- Troubleshooting table, daily / weekly / pre-season checklists, abbreviations
- A form for the farm's own dryer details, and a one-page *Alarm? Do this* sheet to put up next to the screen

**Installer Guide**
- Planning: which board where, Wi-Fi coverage, power, bill of materials
- Raspberry Pi first start-up, PINs and roles, network
- Common board blocks and jumpers, signal types and wiring
- Loading the firmware and setting up a board from a phone
- One chapter per board: Sensor Hub, Dryer, Tower, Petkus, Elevator, Flow — terminals, jumpers and notes
- Sensor catalogue (incl. 4–20 mA radar level sensors) and mounting tips
- MQTT topics, commissioning checklist and handover record, troubleshooting, ESP32 pin maps

| Board set-up on a phone (Installer Guide) |
|---|
| ![Board set-up](images/v12_board_setup_phone.jpg) |
