# RoboDog

An 8-servo quadruped robot built by **Gopal Tomar** with **Ayush Kumar**. The project brings together a 3D-designed frame, eight leg actuators, and an ESP32 control sketch with a browser-based control page.

## CAD

The chassis and leg assembly were designed in Fusion 360. The repository includes the editable Fusion assembly, a portable STEP export, and an STL for fabrication.

![RoboDog CAD assembly](image/image1.png)

![RoboDog leg and chassis view](image/image2.png)

- [Fusion 360 assembly](cad/robodog.f3z)
- [STEP model](cad/robodog.step)
- [STL model](cad/robodog.stl)

## Hardware

| Part | Quantity | Role |
| --- | ---: | --- |
| High-torque servo motors | 8 | Hip and leg movement |
| ESP32 | 1 | Current firmware target and Wi-Fi control host |
| PCA9685 servo driver | 1 | Servo-control hardware listed in the original build BOM |
| 7.4 V LiPo battery | 1 | Main power source |
| 5 V UBEC | 1 | Regulated electronics/servo supply |
| 3D-printed frame | 1 | Chassis and leg structure |

The complete original parts list and sourcing notes are in [Robo Dog-bom.csv](Robo%20Dog-bom.csv).

## ESP32 control sketch

`main.cpp` drives eight servo outputs at 50 Hz and starts a small Wi-Fi web server. Opening the ESP32's local address shows one slider per servo; each slider sends a request to update its target angle.

Before flashing, set `wifi_ssid` and `wifi_pass` in `main.cpp`. The current sketch is for ESP32 direct PWM pins; validate the power wiring, common ground, servo travel limits, and mechanical clearance before connecting the actuators.

## Project files

```text
cad/                  Fusion 360, STEP, and STL exports
image/                CAD screenshots of the robot assembly
main.cpp              ESP32 Wi-Fi servo-control sketch
Robo Dog-bom.csv      Original bill of materials and sourcing notes
```

## Status

CAD, the 8-servo layout, BOM, and ESP32 control sketch are included. Calibration values, final wiring verification, and walking-gait logic are intentionally left for the next iteration.
