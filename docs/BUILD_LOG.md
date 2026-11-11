# Build log

A short timeline of how Smart DryerNet is being built. Newest first.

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
