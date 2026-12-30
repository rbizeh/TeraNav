# TeraNave

**A Modular Four-Wheel Mobile Robot Development Project**

TeraNave is an engineering project focused on the design, development, and control of a four-wheel mobile robot. The project combines embedded systems, electronics, sensor integration, motion control, and robotics software.

## Project Status

**Current stage:** Hardware documentation and experimental data archiving.

The firmware architecture and control algorithms are under development.

## Hardware

| Component | Description |
|---|---|
| Main Controller | ESP32 DevKit V1 (ESP32-WROOM-32) |
| Motor Driver | TB6612FNG |
| Motors | Four DC geared motors |
| IMU | MPU6050 (GY-521) |
| Wheel Encoders | Optical encoder modules |
| Distance Sensor | HC-SR04 ultrasonic sensor |
| Power Supply | 2S Li-ion battery with LM2596 buck converter |

## Repository Structure

```text
TeraNave/
├── data/
│   └── raw/
│       ├── IMU/
│       └── encoder/
├── docs/
│   └── experiments/
│       ├── IMU/
│       └── encoder/
├── hardware/
│   └── V1.02/
│       ├── KiCad/
│       ├── PCB/
│       └── images/
├── include/
├── lib/
├── src/
├── test/
├── platformio.ini
└── README.md
```

## Development Environment

- PlatformIO
- Arduino Framework
- ESP32
- KiCad

## Planned Development

1. Modular embedded firmware architecture.
2. Motor driver implementation and testing.
3. Encoder signal acquisition and wheel speed estimation.
4. IMU data acquisition and sensor calibration.
5. Ultrasonic distance measurement.
6. Closed-loop motor speed control.
7. Robot motion control and odometry.
8. Navigation and mapping.

## Experimental Data

Raw sensor measurements, calibration datasets, test results, and experimental reports are preserved in the `data/` and `docs/experiments/` directories.

## Hardware Documentation

Hardware configuration and PCB design files for revision V1.02 are available under `hardware/V1.02/`.

##

RezaBizeh
