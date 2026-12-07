---
title: Schematic
---

## Overview

The final IMU subsystem schematic implements the power regulation, sensing, debugging, and team-interface circuitry used for the Drowsy Driver Alarm project. A 9 V input supply is regulated to 5 V using an L7805 regulator to power the PIC18F57Q43 Curiosity Nano, while a second regulator produces the 3.3 V rail required by the BMI270 inertial measurement unit.

The BMI270 was designed to communicate three-axis acceleration and three-axis gyroscopic measurements to the microcontroller through an I²C interface. During final hardware testing, the power-regulation circuitry and digital team-interface connections were successfully demonstrated; however, complete communication of valid BMI270 sensor measurements to the microcontroller was not conclusively verified.

The subsystem receives an enable signal from the preceding team subsystem and, after the intended motion-detection condition, provides digital outputs to the subsequent team subsystems. A debug LED and pushbutton are also included to support independent hardware and firmware verification during system integration.


<img width="1942" height="1376" alt="IMU_SybsystemSchematicPNG_12-6" src="https://github.com/user-attachments/assets/ab6a93dd-30ca-48a5-843c-caf509fa6239" />

**Figure 1:** Subsystem Design Schematic for IMU.


## Resouces

### Schematic PDF

- [Schematic PDF](LoganMaelstrom_SubsystemSchematic_12_6.pdf)

### ECAD Project Files

- [Final KiCad Project ZIP](EGR304_IMU_Subsystem_LoganMaelstrom.zip)
