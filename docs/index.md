---
title: Welcome
tags:
- tag1
- tag2
---
<center>
<font size= "6">Logan Maelstrom Datasheet</font><br>
as part of<br>
<font size= "8"> Drowsy Driver Alarm</font><br>
for<br>
<font size= "5"> Team 104 </font><br>

**Submission: Dec. 6 2026**
</center>

## Introduction

This datasheet documents my subsystem for a team drowsy-driver detection and alert system. The subsystem was designed around a BMI270 6-DoF accelerometer/gyroscope and PIC18F57Q43 Curiosity Nano to provide motion sensing, subsystem control, and communication with the team's other subsystems.

### Project Summary

The Drowsy Driver Alarm project combines multiple subsystems to detect signs of driver fatigue and provide appropriate alerts. My subsystem was designed to use the BMI270 accelerometer and gyroscope for head-movement sensing while the PIC18F57Q43 Curiosity Nano provides subsystem control and communication with the team's other subsystems through the digital team interfaces. 

Additional information about the complete system can be found in the [team report.](https://asu-egr304-2026-f-104.github.io/)


### My Contribution

My primary contribution to the project is the design and documentation of the IMU subsystem. This includes integrating the BMI270 with the PIC18F57Q43 Curiosity Nano, designing a 5 V and 3.3 V power regulation circuitry, implementing the I²C interface, providing team-interface connections, and including debugging and expansion features. I also developed a subsystem schematic for the IMU and selected the supporting components required for reliable operation.

* [Block Diagram](https://logan-maelstrom.github.io/Logan-Maelstrom_EGR304_F26.github.io/01-Block-Diagram/Block-Diagram/): Provides an overview of the subsystem and its connections.
* [Component Selection](https://logan-maelstrom.github.io/Logan-Maelstrom_EGR304_F26.github.io/02-Component-Selection/Component-Selection/): Documents the major components and the reasoning behind their use.
* [BOM](https://logan-maelstrom.github.io/Logan-Maelstrom_EGR304_F26.github.io/03-BOM/BOM/): Lists the components required to construct the subsystem.
* [Schematic](https://logan-maelstrom.github.io/Logan-Maelstrom_EGR304_F26.github.io/04-Schematic/schematic/): Provides the complete electrical design and downloadable design files.
* [Power Budget](https://logan-maelstrom.github.io/Logan-Maelstrom_EGR304_F26.github.io/05-Power-Budget/Power-Budget/): Documents the subsystem's expected power requirements.
* [PCB Design](https://logan-maelstrom.github.io/Logan-Maelstrom_EGR304_F26.github.io/06-PCB-Design/): Documents the PCB layout, fabricated bare PCB, final assembled hardware, manufacturing files, and final KiCad project.
* [Microcontroller Code](https://logan-maelstrom.github.io/Logan-Maelstrom_EGR304_F26.github.io/07-Microcontroller-Code/): Documents the firmware implementation, pin configuration, hardware-verification results, BMI270 communication support, and final MPLAB X project.
* [Hardware V2.0](https://logan-maelstrom.github.io/Logan-Maelstrom_EGR304_F26.github.io/08-Hardware-V2.0/Hardware-V2.0/): Documents lessons learned during fabrication and system integration and the proposed improvements for a future hardware revision.

Together, these sections provide the information needed to understand, review, and continue development of my portion of the overall team system.
