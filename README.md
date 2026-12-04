# Baseline Drone

A (WIP) quadcopter with a self-designed frame, custom flight controller PCB and original flight software.

## Flight controller

<p>
  <img src="docs/assets/images/1204-fc-altium-3d.png" alt="Flight controller PCB, 3D view" height="320">
  <img src="docs/assets/images/1204-fc-altium-2d.png" alt="Flight controller PCB, 2D layout" height="320">
</p>

- STM32F415RGT6, BMI270 IMU, BMP581 barometer, 16 MB flash for logs
- 4 layers, 40 x 40 mm, 30.5 x 30.5 mm mounting pattern
- Designed in Altium, made by PCBWay

## Repository

```
hardware/
  bom.csv                   parts bought for the drone equipment
  flight-controller-ecad/   Altium project
```

## Status

- Flight controller 
  - designed & sent to fab (Dec 4)
- Frame
  - TODO
- Firmware
  - TODO
- Ground tool
  - TODO
- First flight
  - soon :)
