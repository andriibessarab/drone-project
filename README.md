# Drone Project

A (WIP) quadcopter with a self-designed frame, custom flight controller PCB and original flight software.

## Contents

- [Flight controller](#flight-controller)
- [Frame](#frame)
- [Parts](#parts)
- [Firmware](#firmware)
- [Repository](#repository)
- [Status](#status)

## Flight controller

<p>
  <img src="docs/assets/images/1218-fc-assembled.jpg" alt="Assembled flight controller rev A, photo from the fab" height="320">
  <img src="docs/assets/images/1204-fc-altium-2d.png" alt="Flight controller PCB, 2D layout" height="320">
</p>

- STM32F415RGT6, BMI270 IMU, BMP581 barometer, 16 MB flash for logs
- 4 layers, 40 x 40 mm, 30.5 x 30.5 mm mounting pattern
- Designed in Altium, made by PCBWay (photo: curr status from the fab)

## Frame

<p>
  <img src="docs/assets/images/1220-frame-visualize.png" alt="Drone frame with electronics, rendered in SOLIDWORKS Visualize" height="320">
</p>

- Designed in SOLIDWORKS: arms, top and bottom plates, shell, battery tray and cap, radio mount
- WIP: printing in PETG, with TPU for the softer parts

## Parts

| Group | Part | Pick | Qty | Flies |
|---|---|---|---|---|
| propulsion | Motor | XING2 2306 2555KV | 4 | 4 |
| propulsion | Propeller set | Gemfan 51433 | 3 | 1 |
| propulsion | ESC | Skystars KO60 | 1 | 1 |
| power | Battery | GNB 1500 mAh 4S | 2 | 1 |
| power | Battery strap | RVS Kevlar (2 pack) | 1 | 1 |
| power | 5 V regulator | Matek Micro BEC | 1 | 1 |
| power | Capacitor | 1000 µF 35 V | 1 | 1 |
| radio | Receiver | RadioMaster XR2 | 1 | 1 |
| radio | Telemetry kit | MicoAir LR900-P | 1 | 1 |
| flight control | Flight controller | custom | 1 | 1 |
| frame | Printed parts | PETG + TPU | 1 set | 1 set |
| ground | Transmitter | RadioMaster Pocket | 1 | 0 |
| ground | Transmitter cells | Samsung 30Q 18650 | 1 pack | 0 |

Prices, weights and links: [hardware/bom.csv](hardware/bom.csv)

## Firmware

Waiting on the flight controller before starting.

## Repository

```
hardware/
  bom.csv                   parts bought for the drone equipment
  flight-controller-ecad/   Altium project
  frame-cad/                SOLIDWORKS parts and assembly
    cots/                   models of bought parts
```

## Status

- Flight controller 
  - designed & sent to fab (Dec 4)
- Frame
  - first version designed (Dec 20)
- Firmware
  - TODO
- Ground tool
  - TODO
- First flight
  - soon :)
