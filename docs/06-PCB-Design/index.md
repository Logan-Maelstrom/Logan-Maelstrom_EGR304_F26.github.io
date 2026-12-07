---
title: PCB Design
---

## Overview

This PCB implements my individual subsystem for the Team 104 Drowsy Driver Alarm. The design interfaces a PIC18F57Q43 Curiosity Nano with a BMI270 6-axis inertial measurement unit (IMU). The board includes 9V input power regulation to 5V and 3.3V, team and expansion GPIO interfaces, debugging hardware, test points, and supporting circuitry. The PCB is being designed as a two-layer board in KiCad for fabrication using JLCPCB's outsourced manufacturing process.


## PCB Layout

| Front | Back |
| ---------------- | ---------------- |
| ![Front PCB Layout](IMU_Subsystem_PCB_Front.png) | ![Back PCB Layout](IMU_Subsystem_PCB_Back.png) |

**Figure 1:** Front and back ECAD views of the final IMU subsystem PCB layout.


## Fabricated PCB

The unpopulated IMU subsystem PCB is shown below as received after fabrication and before component assembly and soldering.

| Front | Back |
| :---: | :---: |
| <img src="IMU_PCBblank_FRONT.jpeg" alt="Front Unpopulated PCB" width="600"> | <img src="IMU_PCBblank_BACK.jpeg" alt="Back Unpopulated PCB" width="600"> |

**Figure 2:** Front and back views of the fabricated IMU subsystem PCB before component population and soldering.


## Final Assembled PCB

The completed IMU subsystem PCB is shown below after component assembly, soldering, and hardware testing. The assembled board was used to verify the power-regulation circuitry, debug hardware, and digital team-interface connections.

| Front | Back |
| ---------------- | ---------------- |
| <img src="IMU_Subsystem_Assembled_PCB.jpeg" alt="Front Assembled PCB" width="600"> | <img src="IMU_v2_AssembledPCB_BACK.jpeg" alt="Back Assembled PCB" width="600"> |

**Figure 3:** Front and back views of the final assembled IMU subsystem PCB after soldering and hardware testing.

## Design Files

### PCB Layout PDFs

- [Front PCB Layout PDF](IMU_Subsystem_PCB_Front.pdf)
- [Back PCB Layout PDF](IMU_Subsystem_PCB_Back.pdf)

### ECAD Project Files

- [Final KiCad Project ZIP](EGR304_IMU_Subsystem_LoganMaelstrom.zip)

### Manufacturing Files

- [Gerber and Drill Files ZIP](IMU_Subsystem_Gerbers_and_Drill.zip)
