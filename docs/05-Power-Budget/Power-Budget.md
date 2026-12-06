---
title: Power Budget
---

## Overview

This power budget was created to estimate the maximum power requirements of the final IMU subsystem and verify that the selected power source and voltage regulators provide sufficient capacity. The PIC18F57Q43 Curiosity Nano operates from the 5 V rail, while the BMI270 IMU operates from the 3.3 V rail. Maximum current requirements were evaluated with a 25% safety margin to account for additional operating headroom and ensure that the selected regulators and 9 V external power supply are adequately sized for the subsystem.

The resulting budget was used to compare the estimated current demand of each power rail against the available current from the L7805ACV-DG 5 V regulator, RT9080-33GJ5 3.3 V regulator, and classroom-provided 9 V external power supply.


![budget1](IMU_PowerBudgetFINAL1.png){style width:"350" height:"300;"}


## Conclusions

The completed power budget confirms that the selected power system provides sufficient current for the IMU subsystem. The L7805ACV-DG and RT9080-33GJ5 provide adequate capacity for the 5V and 3.3V rails respectively, including the required 25% safety margin. The classroom-provided 9V 3A external power supply also provides sufficient capacity for the subsystem, confirming that the selected power components meet the design requirements.


## Resources

### Power Budget Files

- [Power Budget PDF](IMU_PowerBudget_LoganMaelstrom.pdf)

- [Editable Power Budget Excel File](IMU_PowerBudget_LoganMaelstrom.xlsx)
