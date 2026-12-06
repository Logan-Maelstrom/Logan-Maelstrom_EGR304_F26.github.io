# Microcontroller Code - IMU Subsystem

The IMU subsystem is controlled by a Microchip PIC18F57Q43 Curiosity Nano programmed using MPLAB X IDE and MPLAB Code Configurator (MCC).

The intended firmware sequence begins when the subsystem receives a 0–5 V digital enable signal from Hannah's subsystem through RA0. Once enabled, the firmware is designed to communicate with the BMI270 accelerometer/gyroscope through I²C and evaluate the programmed motion-detection criteria. When a valid motion event is detected, the microcontroller is intended to assert 0–5 V digital output signals to Matthew's and Yazmin's subsystems.

During final hardware verification, the team-interface GPIO logic was successfully demonstrated using the debug pushbutton to simulate the intended IMU detection event. Valid live acceleration and gyroscopic measurements from the BMI270 to the PIC18F57Q43 were not conclusively verified. The debug functionality therefore provided a method of testing the subsystem's control logic and downstream team outputs independently of the unverified sensor-data path.


## Pin Configuration

The following PIC18F57Q43 pins are used by the IMU subsystem:

| Signal | PIC Pin | Direction | Purpose |
| --- | --- | --- | --- |
| BMI270 SDA | RB2 | I/O | I²C data connection to BMI270 |
| BMI270 SCL | RB1 | Output / I²C Clock | I²C clock connection to BMI270 |
| HAN_INPUT | RA0 | Input | Digital enable signal from Hannah's subsystem |
| MAT_OUTPUT | RD2 | Output | Digital output to Matthew's subsystem |
| TEAM_EXTRA_OUTPUT | RF1 | Output | Digital output to Yazmin's subsystem through redundancy-header pin 4 |
| DEBUG_LED | RD0 | Output | Firmware/debug indication |
| DEBUG_BUTTON | RD1 | Input | Active-low debug input used to simulate the intended IMU detection event during verification |

## Firmware Verification

The subsystem control logic and team-interface GPIO behavior were verified using the PIC18F57Q43 Curiosity Nano and the assembled PCB. The intended operating sequence requires an enable signal from Hannah's subsystem before a valid IMU motion-detection event causes the downstream team outputs to assert HIGH.

Because valid live BMI270 motion measurements were not conclusively verified during final hardware testing, the active-low `DEBUG_BUTTON` was used to simulate the intended IMU detection event. This allowed the control logic and downstream digital outputs to be tested independently of the BMI270 sensor-data path.

The resulting control behavior is summarized below:

| HAN_INPUT | Simulated IMU Event | Team Outputs |
| --- | --- | --- |
| LOW | LOW | LOW |
| HIGH | LOW | LOW |
| LOW | HIGH | LOW |
| HIGH | HIGH | HIGH |

Under the normal verification configuration, both the upstream enable condition and simulated motion-detection event were required before the downstream outputs asserted HIGH. With both conditions active and the Curiosity Nano operating from the 5 V rail, `MAT_OUTPUT` and `TEAM_EXTRA_OUTPUT` each measured approximately **5 V** with a digital multimeter.

`MAT_OUTPUT` was provided through RD2 to Matthew's subsystem, while `TEAM_EXTRA_OUTPUT` was provided through RF1 and redundancy-header pin 4 to Yazmin's subsystem. When either required condition was inactive, the team outputs remained LOW.


## BMI270 Communication

The BMI270 accelerometer/gyroscope was designed to communicate with the PIC18F57Q43 through the I²C1 peripheral using RB2 for SDA and RB1 for SCL. The firmware includes support for the intended BMI270 communication and sensor-reading functions, including:

- BMI270 register reads and writes
- BMI270 chip-ID verification
- Multi-byte I²C reads
- Functions for reading raw X/Y/Z accelerometer data
- Functions for reading raw X/Y/Z gyroscope data
- I²C communication error and timeout handling

The BMI270 uses the 7-bit I²C address `0x68` in the implemented configuration.

Although the firmware infrastructure for BMI270 communication and six-axis sensor acquisition was implemented, valid live acceleration and gyroscopic measurements from the BMI270 to the PIC18F57Q43 were not conclusively demonstrated during final hardware verification. Therefore, BMI270 sensor acquisition is documented as an intended firmware capability rather than a successfully verified subsystem function.

The successfully verified firmware behavior consisted of the subsystem enable logic, debug-event simulation, and downstream digital team-interface outputs described above.


## Microcontroller Code

The MPLAB X project used for the final subsystem hardware verification is provided as a packaged ZIP archive below:

[Download IMU Subsystem Verification Code](IMU_Subsystem_Verification_Code.zip)


