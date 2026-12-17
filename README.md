# Robotic Hand Tracking Controller

[![Python](https://img.shields.io/badge/Python-project-blue?style=for-the-badge&logo=python)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-red?style=for-the-badge&logo=opencv)](https://opencv.org/)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-Hand%20Tracking-orange?style=for-the-badge)](https://developers.google.com/mediapipe)
[![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-controller-C51A4A?style=for-the-badge&logo=raspberrypi)](https://www.raspberrypi.com/)

Developed by **Adam Jastrzębski** & **Łukasz Koszołko**

A computer-vision project that tracks a hand with a camera and mirrors its movement on a 3D-printed robotic hand. The current prototype, Version 2.0, combines a Raspberry Pi, OpenCV, MediaPipe, a PCA9685 servo controller, and six servo axes: five fingers and a rotating wrist.

---

## Overview

The camera image is processed by OpenCV and MediaPipe. Hand landmarks are converted into finger and wrist measurements, filtered, and translated into servo commands by the Python controller.

![Version 2.0 robotic hand in its display enclosure](photos/version-2.0/display-enclosure.jpg)

The public repository is a project showcase: it contains photos and demonstration GIFs, not the operational control software, device-specific settings, calibration values, or test suite.


## Features

### Version 2.0 — Current Prototype

- Real-time hand tracking
- Hand landmark detection
- Finger angle calculation
- Rotation-aware landmark processing
- Servo PWM mapping
- PCA9685 servo control
- Motion smoothing using EMA filtering
- Deadband filtering
- Idle and Tracking operating modes
- Spring-assisted finger opening: each finger servo pulls a tendon to close the finger; a spring returns it to the open position
- Independently controlled rotating wrist
- Per-axis calibration and a staged demonstration sequence
- Startup checks, runtime supervision, and an emergency PWM-off path
- Idle return toward open fingers and a wrist park position
- Daily logs, including creation of a dated log file on days with no log events
- 3D-printed hand and forearm prototypes, documented across two design generations

### Version 1.0 — Earlier System

The first system used a LabVIEW integration and a custom Raspberry Pi middleware layer, with a hardware fallback mode for development. It established the original hand-tracking and servo-control workflow; Version 2.0 is a substantial mechanical and software update, not a continuation of that same middleware architecture.

---

## Tech Stack

| Category | Technology |
|----------|------------|
| Language | Python |
| Computer Vision | OpenCV |
| Hand Tracking | MediaPipe |
| Numerical Computing | NumPy |
| Servo Driver | Adafruit CircuitPython PCA9685 |
| Embedded Platform | Raspberry Pi |
| Mechanical Design | 3D-printed hand and forearm |

LabVIEW and the Raspberry Pi middleware belong to the historical Version 1.0 architecture; they are not components of the current Version 2.0 controller.

---

## Architecture

```text
Camera
↓
OpenCV + MediaPipe
↓
Hand landmarks and motion measurements
↓
Filtering and per-axis calibration
↓
Python controller on Raspberry Pi
↓
PCA9685 → six servos
↓
3D-printed hand
```

---

## Application Flow

1. Capture frames from a USB camera.
2. Detect and track a hand with MediaPipe.
3. Calculate and filter finger and wrist measurements.
4. Map measurements through per-axis calibration.
5. Send servo commands through the PCA9685 controller.
6. Mirror the movement on the robotic hand.

---

## Project Gallery

### Version 1.0 — Early Prototype

The original public photos document the first mechanical and software iterations.

![Internal Mechanism](photos/Hand_Inside.jpg)

---

### Version 1.0 Development Photos

These images document the original prototype as it evolved.

![Hardware Progress](photos/Work_in_Progres4.jpg)

![Hardware Progress 2](photos/Work_in_Progres3.jpg)

![Hardware Progress 3](photos/Work_in_Progres2.jpg)

![Hardware Progress 4](photos/Work_in_Progres1.jpg)

---

### Hand-Tracking Development

![Python Tracking](photos/Work_in_Progres_py1.jpg)

![Python Tracking 2](photos/Work_in_Progres_py2.jpg)

---

### Version 2.0 — Spring-Return Hand

The updated print and tendon mechanism use servo pull to close each finger and spring return to open it. The close-up below shows the current hand; the enclosure build is pictured above.

![Version 2.0 robotic hand](photos/version-2.0/robot-hand.jpg)

---

### Version 1.0 Software Architecture (Historical)

The original software flow included the LabVIEW integration and Raspberry Pi middleware shown below. This diagram documents Version 1.0, not the current Version 2.0 architecture.

```text
Camera → OpenCV → MediaPipe hand tracking
       → Finger-angle calculation and filtering
       → Python control layer
       → LabVIEW integration / Raspberry Pi middleware
       → PCA9685 → servo motors → robotic hand
```

---

## Demonstrations

### Previously Published Demonstrations

![Robotic Hand Demo](video/Hand_Tracking.gif)

---

### Python Hand Tracking Demonstration

![Hand Tracking Demo](video/Hand_Tracking_Py.gif)

---

## Development Journey

### Version 1.0

- Initial printed hand and forearm prototype
- Early tendon-driven finger mechanism and tracking demos

### Version 2.0

- Updated 3D-printed hand and forearm
- Spring-assisted return: servos pull the tendons to close the fingers; springs reopen them
- Expanded calibration, a presentation sequence, runtime checks, and fault handling
- Daily logging for troubleshooting, including quiet days

Software safeguards reduce operational risk but cannot guarantee that a servo or mechanism will not be damaged. They do not replace a physical way to disconnect power.

---

## Public Repository Scope

The public repository is intended to present the project and its prototypes. It does not provide installation instructions because the runtime, hardware configuration, calibration data, and automated tests are maintained separately and are not published here.

Copyright © Adam Jastrzębski and Łukasz Koszołko. All rights reserved.

---

## Technical Highlights

### Rotation-Aware Landmark Processing

Hand landmarks are normalized relative to hand orientation before angle calculations.

### Motion Smoothing

Servo commands are smoothed using Exponential Moving Average (EMA).

### Deadband Filtering

Small movements are ignored to reduce servo jitter.

### Per-Finger Calibration

Each finger uses independent PWM ranges.

### State Machine

The application operates using IDLE and TRACKING states.

### Development Mode

A development mode allows software work without sending servo commands to physical hardware.

---

## Repository Contents

- Project photos and demonstration GIFs
- Photographs from the Version 1.0 and Version 2.0 prototypes

---

## Testing

The automated test suite is not included in this public showcase. No test results or performance measurements are claimed here.

---

## Source Code Availability

The operational source code and hardware-specific calibration/configuration are not included in this public showcase.

---

## Authors

### Adam Jastrzębski

[![GitHub](https://img.shields.io/badge/GitHub-MatysiakQ-181717?style=for-the-badge&logo=github)](https://github.com/MatysiakQ)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Adam_Jastrzębski-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/adamjastrzebski/)

[![Portfolio](https://img.shields.io/badge/Portfolio-adamjastrzebski.bio-4CAF50?style=for-the-badge&logo=googlechrome)](https://adamjastrzebski.bio/)

### Łukasz Koszołko

[![GitHub](https://img.shields.io/badge/GitHub-lKoszolko-181717?style=for-the-badge&logo=github)](https://github.com/lKoszolko)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Łukasz_Koszołko-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/%C5%82ukasz-koszo%C5%82ko-069828355/)

---

## Acknowledgements

This project was developed collaboratively by Adam Jastrzębski and Łukasz Koszołko as a robotics and computer-vision system using Python, MediaPipe, Raspberry Pi, and custom 3D-printed mechanical components.
