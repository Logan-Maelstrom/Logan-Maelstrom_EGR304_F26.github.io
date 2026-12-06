---
title: Individal Block Diagram
tags:
- tag1
- tag2
---

## Overview
The purpose of this block diagram is to provide a clear overview of the system’s electrical connections and how the major components interact. The system is powered by a 9 V unregulated source, which is stepped down through 5 V and 3.3 V regulators to provide the required power levels for the different components. A PIC18F57Q43 microcontroller serves as the main controller, receiving sensor data from the BMI270 through SDA and SCL communication lines. The BMI270 is an accelerometer and gyro sensor, serving as a useful component that can sense head movements related to drowsiness while driving. The microcontroller also interfaces with components such as the debug LED and button, as well as team connectors that provide the required digital input and output signals. Overall, the diagram helps show the system’s power distribution, sensor connections, control signals, and interfaces between different parts of the project.


## Block Diagram
![](BlockDiagram-11-25-26.png)

**Figure 1:** Final Individual Block Diagram for the IMU subsystem.


## Relationship to Product Requirements

Each major element of the IMU subsystem supports the overall requirements of the Drowsy Driver Alarm system. The 9 V input supply provides the external power required by the subsystem, while the L7805 regulator produces the 5 V rail used by the PIC18F57Q43 Curiosity Nano and supporting circuitry. The RT9080-33GJ5 regulator then produces the 3.3 V rail required by the BMI270 inertial measurement unit. Together, these blocks provide the voltage levels required for subsystem operation.

The BMI270 provides the sensing capability intended for detecting driver head movement. It was selected to provide three-axis acceleration and three-axis gyroscopic measurements to the PIC18F57Q43 through the SDA and SCL I²C connections. The microcontroller serves as the subsystem controller, processing the intended motion information and coordinating the digital signals exchanged with the other team subsystems.

The team-interface connections allow the IMU subsystem to operate as part of the complete Drowsy Driver Alarm rather than as an independent device. Hannah's signal enters the subsystem through RA0 and serves as the upstream enable condition. After the intended motion-detection condition is satisfied, RD2 provides the digital output to Matthew's subsystem and RF1 provides the digital output to Yazmin's subsystem through pin 4 of the redundancy connector. These interfaces implement the required sequence of communication between the team's individual subsystem boards.

The debug LED and pushbutton provide hardware and firmware verification capabilities. The LED provides a visual indication of subsystem activity, while the pushbutton allows the motion-detection event to be simulated during testing. These debugging features were particularly useful during team integration because individual portions of the signal path could be tested independently when complete upstream or sensor operation was unavailable.


## Resources

### Block Diagram Files

- [Final Block Diagram Image](BlockDiagram-11-25-26.png)

- [Editable Block Diagram Source Files](LoganMaelstrom_Final_BlockDiagram_Source.zip)
