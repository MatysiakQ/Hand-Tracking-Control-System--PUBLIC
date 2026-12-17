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

| | Version 1.0 | Version 2.0 |
|---|---|---|
| Control path | Python vision → LabVIEW integration/middleware → Raspberry Pi | Python vision and controller directly on Raspberry Pi |
| Finger mechanism | Servo-driven movement for opening and closing | Servo pulls to close; spring return opens |
| Project state | Earlier prototype and integration | Updated print, per-axis calibration, demo sequence, runtime safeguards, and daily logs |


## Version 2.0 Highlights

- Camera-based tracking with MediaPipe landmarks and rotation-aware finger/wrist measurements
- Filtering, deadband handling, and per-axis calibration before servo commands are sent
- Five tendon-driven fingers that close under servo pull and reopen under spring force, plus an independently controlled wrist
- A staged presentation sequence and an idle return to open fingers and wrist park
- Startup checks, runtime supervision, emergency PWM shutdown, and daily logs
- Development mode that can run without physical servo output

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
| Earlier V1.0 Integration | LabVIEW and Raspberry Pi middleware |

---

## How the System Works

### Version 1.0 — Vision and Middleware

The original signal path joined Python-based hand tracking to the hardware controller through the LabVIEW integration and Raspberry Pi middleware. This is a logical system map; it does not specify the historical communication protocol or pin-level wiring.

```mermaid
flowchart LR
    operator["Operator hand"] --> camera["USB camera"]
    camera --> vision["OpenCV capture"]
    vision --> landmarks["MediaPipe landmarks"]
    landmarks --> python["Python: angles, filtering, servo targets"]
    python --> bridge["LabVIEW integration / middleware"]
    bridge --> pi["Raspberry Pi control"]
    pi --> pca["PCA9685 servo driver"]
    pca --> servos["Servo motors"]
    servos --> hand["Version 1.0 printed hand"]
```

In this version, the servos actively drove the tendon mechanism in both directions. The original software also included a fallback mode for working without physical servo output.

### Version 2.0 — Direct Python Control

Version 2.0 removes the V1.0 middleware path. The Raspberry Pi runs the camera, vision processing, calibration, control state, and PCA9685 output locally.

```mermaid
flowchart LR
    operator["Operator hand"] --> camera["USB camera"]
    camera --> vision["OpenCV + MediaPipe"]
    vision --> landmarks["Hand landmarks"]
    landmarks --> kinematics["Finger angles + wrist roll"]
    kinematics --> filters["Filtering + per-axis calibration"]
    filters --> control["Python controller on Raspberry Pi"]
    control -->|"I2C commands"| pca["PCA9685"]
    pca --> servos["5 finger servos + wrist servo"]
    servos --> hand["Version 2.0 robotic hand"]
```

The five finger servos pull tendons to close the fingers; springs reopen them when the tendons are released. A separate servo controls wrist rotation. Per-axis calibration, a staged presentation sequence, startup checks, runtime supervision, and an emergency PWM-off path are part of the current software.

### Version 2.0 — High-Level Connection Map

```mermaid
flowchart LR
    camera["USB camera"] --> pi["Raspberry Pi"]
    pi -->|"I2C control"| pca["PCA9685"]
    logic["Logic supply"] -->|"VCC"| pca
    servoPower["Separate servo supply"] -->|"V+"| pca
    pi -->|"GND"| ground["Common ground"]
    pca -->|"GND"| ground
    servoPower -->|"GND"| ground
    pca --> fingers["5 finger servo outputs"]
    pca --> wrist["1 wrist servo output"]
```

This is a conceptual map, not a wiring guide. The servo supply must match the specific servo and controller; detailed pinouts, channels, and calibration values are not published here.

### Version 2.0 — Tracking, Idle, and Safety

```mermaid
flowchart LR
    start["Start"] --> checks["Startup checks"]
    checks --> ready["Ready"]
    ready -->|"valid hand"| tracking["Tracking / presentation sequence"]
    tracking -->|"hand lost past timeout"| idle["Idle"]
    idle --> return["Fingers open + wrist parks"]
    return -->|"idle delay"| off["PWM off"]
    tracking -. "watchdog / hardware fault" .-> emergency["Emergency PWM off"]
```

The controller records daily logs, including on days with no log events. In production, the log level is configurable. Software safeguards reduce risk but cannot guarantee that hardware will not be damaged and do not replace a physical power disconnect.

---

## Project Gallery

### Version 2.0 — Current Hand

The close-up shows the spring-return fingers and the updated print. The display enclosure is pictured at the top of this page.

![Version 2.0 robotic hand](photos/version-2.0/robot-hand.jpg)

---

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

## Demonstrations

### Previously Published Demonstrations

![Robotic Hand Demo](video/Hand_Tracking.gif)

---

### Previously Published Python Hand-Tracking Demonstration

![Hand Tracking Demo](video/Hand_Tracking_Py.gif)

---

## Public Repository Scope

This repository is a visual project showcase. It does not include the operational source code, hardware-specific settings, calibration values, or automated test suite. No performance measurements are claimed here.

Copyright © Adam Jastrzębski and Łukasz Koszołko. All rights reserved.

---

## Repository Contents

- Project photos and demonstration GIFs
- Photographs from the Version 1.0 and Version 2.0 prototypes

---

## Authors

### Adam Jastrzębski

[![GitHub](https://img.shields.io/badge/GitHub-MatysiakQ-181717?style=for-the-badge&logo=github)](https://github.com/MatysiakQ)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Adam_Jastrzębski-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/adamjastrzebski/)

[![Portfolio](https://img.shields.io/badge/Portfolio-adamjastrzebski.bio-4CAF50?style=for-the-badge&logo=googlechrome)](https://adamjastrzebski.bio/)

### Łukasz Koszołko

[![GitHub](https://img.shields.io/badge/GitHub-lKoszolko-181717?style=for-the-badge&logo=github)](https://github.com/lKoszolko)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Łukasz_Koszołko-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/%C5%82ukasz-koszo%C5%82ko-069828355/)
