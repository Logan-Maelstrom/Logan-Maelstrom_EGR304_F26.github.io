---
title: Hardware V2.0
---

# Hardware V2.0

## Overview

The first version of the IMU subsystem PCB successfully demonstrated several major portions of the Drowsy Driver Alarm hardware, including the 9 V input power system, 5 V and 3.3 V regulation, operation of the PIC18F57Q43 Curiosity Nano, debug hardware, and downstream digital team-interface outputs. However, fabrication, assembly, firmware development, and final team integration also revealed several areas that could be improved in a second hardware revision.

Hardware V2.0 would retain the overall architecture and major component selections of the original subsystem while incorporating corrections and improvements identified during physical testing. The primary improvements would address the debug pushbutton ground connection, barrel-jack orientation, BMI270 testability, and final team-interface configuration.


## V1 Hardware Verification Results

Several major portions of the fabricated V1 PCB operated as intended. The external 9 V supply successfully powered the subsystem, the L7805ACV-DG generated the required 5 V rail, and the RT9080-33GJ5 generated the 3.3 V rail required by the low-voltage sensing circuitry. The PIC18F57Q43 Curiosity Nano operated on the assembled PCB, and the downstream digital outputs to Matthew's and Yazmin's subsystems were successfully demonstrated during hardware verification.

The intended system sequence required an enable signal from Hannah's subsystem before a valid motion-detection event would cause the downstream team outputs to assert HIGH. Valid live acceleration and gyroscopic measurements from the BMI270 were not conclusively verified during final hardware testing. Therefore, the debug pushbutton was used to simulate the intended IMU detection event so that the subsystem control logic and downstream team-interface outputs could still be verified independently.


## Improvements for Hardware V2.0

### Debug Pushbutton Ground Connection

During assembly and testing, the debug pushbutton required a physical jumper connection to the PCB ground plane for the active-low debug input to operate correctly. This allowed the pushbutton to successfully simulate the intended IMU detection event during hardware verification, but the jumper represented a physical rework that should not be necessary in a finalized PCB.

The updated schematic corrects this issue by providing SW1 with a direct ground connection while retaining the pull-up resistor and filtering capacitor associated with the debug input. A Hardware V2.0 PCB would implement this corrected circuit directly in the PCB routing.

This improvement would eliminate the manual jumper, simplify assembly, improve reliability, and ensure that the fabricated PCB matches the intended debug-button circuit.


### Barrel Jack Orientation

During physical assembly, the orientation of the DC barrel-jack footprint was found to be incorrect for the intended installation of the selected connector. The V1 board could still be made functional through modified soldering and physical assembly, but the orientation unnecessarily complicated the build process.

For Hardware V2.0, the barrel-jack footprint would be corrected by rotating or otherwise adjusting the footprint orientation by 180 degrees so that the physical connector aligns properly with the PCB and intended power-entry direction.

The electrical function of the 9 V input and voltage-regulation system would remain unchanged because the V1 power system operated successfully. This modification is primarily a mechanical and assembly improvement.


### BMI270 Communication and Testability

The BMI270 would remain the selected inertial measurement unit in Hardware V2.0. It provides the required three-axis accelerometer and three-axis gyroscope capabilities and remains consistent with the existing schematic, component selection, PCB architecture, and firmware.

Firmware support was developed for BMI270 I²C register access, chip-ID verification, multi-byte communication, and raw accelerometer and gyroscope acquisition. However, valid live six-axis sensor measurements from the BMI270 to the PIC18F57Q43 were not conclusively demonstrated during final hardware verification.

Rather than replacing the sensor, Hardware V2.0 would improve the ability to test and diagnose the BMI270 interface. Clearly labeled and easily accessible test points for SDA, SCL, 3.3 V, and ground would make it easier to verify I²C communication with an oscilloscope or logic analyzer. Improved test access would also make it easier to determine whether a future communication issue originates from firmware configuration, PCB connectivity, sensor power, or the BMI270 itself.

This change would preserve the original sensing architecture while making sensor verification and troubleshooting significantly easier.


### Final Team-Interface Configuration

Team integration established the final digital routing used by the IMU subsystem. Hannah's upstream enable signal enters the PIC18F57Q43 through RA0. Matthew's downstream signal is provided through RD2, while Yazmin's downstream signal is provided through RF1 using pin 4 of the redundancy header.

The updated schematic documents this final team-interface configuration. Hardware V2.0 would preserve these final signal assignments so that the schematic, firmware, PCB connectivity, and physical team wiring remain consistent.

Maintaining the final interface configuration would reduce ambiguity during future system integration and make troubleshooting between individual subsystem boards easier.


## Proposed Hardware V2.0 Changes

| V1 Observation | Hardware V2.0 Change | Expected Improvement |
| --- | --- | --- |
| Debug pushbutton required a ground jumper | Implement the corrected SW1 ground connection directly in the PCB | Eliminates manual rework and improves reliability |
| Barrel-jack orientation complicated physical assembly | Correct or rotate the barrel-jack footprint by 180 degrees | Simplifies connector installation and assembly |
| Valid BMI270 six-axis measurements were not conclusively verified | Retain the BMI270 while improving access to SDA, SCL, 3.3 V, and ground for testing | Makes sensor communication easier to diagnose and verify |
| Final Yazmin connection moved to the redundancy-header interface | Preserve RF1 through redundancy-header pin 4 as the final Yazmin output | Keeps the physical team connection consistent with the final system |
| Team integration requires a defined upstream enable and downstream outputs | Preserve RA0 for Hannah, RD2 for Matthew, and RF1 for Yazmin | Keeps schematic, firmware, and team wiring consistent |


## Updated Schematic

The final updated schematic incorporates the corrected debug-button circuit and documents the final team-interface configuration established during integration. These changes represent the intended electrical configuration that would be implemented directly in a Hardware V2.0 PCB.

<img width="1942" height="1376" alt="IMU_SybsystemSchematicPNG_12-6" src="https://github.com/user-attachments/assets/ab6a93dd-30ca-48a5-843c-caf509fa6239" />

**Figure 1:** Updated IMU subsystem schematic showing the corrected hardware configuration and final team-interface routing.


## Conclusion

Hardware V2.0 would be an evolutionary revision of the existing IMU subsystem rather than a complete redesign. The V1 PCB successfully demonstrated the subsystem power architecture, operation of the PIC18F57Q43 Curiosity Nano, debug functionality after hardware rework, and downstream digital team-interface outputs.

The most important V2.0 improvements would correct the debug-button ground connection and barrel-jack orientation directly in the fabricated PCB while improving access to the BMI270 communication signals for troubleshooting. The final team-interface configuration would also be preserved so that future hardware matches the signal assignments established during team integration.

These changes would reduce assembly rework, improve hardware reliability, simplify debugging, and make the subsystem easier to verify while preserving the major architecture and component selections developed during the project.
