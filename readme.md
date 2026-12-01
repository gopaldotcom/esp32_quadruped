# RoboDog

An 8-servo quadruped robot built by **Gopal Tomar**. The project brings together a 3D-designed frame, eight leg actuators, electronics design, and embedded control experiments.

## Physical build

The robot uses 3D-printed structural parts and eight servo-driven joints. These are real build and electronics photos from the project.

![Assembled quadruped side view](image/assembled-side.png)

![Assembled quadruped top view](image/assembled-top.png)

![PCA9685 servo driver wiring](image/pca9685-servo-driver.png)

![Prototype wiring bench](image/wiring-bench.png)

## Electronics design

The project includes an Arduino/PCA9685 design iteration for distributing servo PWM channels. The schematic and PCB editor captures below document that hardware work; they are development screenshots, not a claim that this exact PCB was manufactured.

![Servo-control schematic design](image/schematic-design.png)

![Servo-control PCB design](image/pcb-design.png)

## CAD files

The repository keeps the editable Fusion assembly, a portable STEP export, and an STL for fabrication.

- [Fusion 360 assembly](cad/robodog.f3z)
- [STEP model](cad/robodog.step)
- [STL model](cad/robodog.stl)

## Hardware

| Part | Quantity | Role |
| --- | ---: | --- |
| High-torque servo motors | 8 | Hip and leg movement |
| ESP32 | 1 | Current Wi-Fi control-sketch target |
| PCA9685 servo driver | 1 | Servo-control hardware used in the Arduino/PCA9685 design iteration |
| 7.4 V LiPo battery | 1 | Main power source |
| 5 V UBEC | 1 | Regulated electronics/servo supply |
| 3D-printed frame | 1 | Chassis and leg structure |

The complete original parts list and sourcing notes are in [Robo Dog-bom.csv](Robo%20Dog-bom.csv).

## ESP32 control sketch

`main.cpp` drives eight servo outputs at 50 Hz and starts a small Wi-Fi web server. Opening the ESP32's local address shows one slider per servo; each slider sends a request to update its target angle.

The physical Arduino/PCA9685 setup and the direct-PWM ESP32 sketch are separate project iterations. Before flashing or powering either version, validate the power wiring, common ground, servo travel limits, and mechanical clearance before connecting the actuators.

## Project files

```text
cad/                  Fusion 360, STEP, and STL exports
image/                Physical-build, electronics, schematic, and PCB photos
main.cpp              ESP32 Wi-Fi servo-control sketch
Robo Dog-bom.csv      Original bill of materials and sourcing notes
```

## Status

CAD, the 8-servo layout, BOM, and ESP32 control sketch are included. Calibration values, final wiring verification, and walking-gait logic are intentionally left for the next iteration.
