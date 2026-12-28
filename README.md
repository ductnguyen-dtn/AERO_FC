## AERO Flight Controller

STM32H743 flight controller for a 12S aircraft, designed in Altium Designer.
4 layers, 45 x 45 mm, with a BMI270 IMU, barometer, microSD and USB-C.

Status: design complete, not yet fab-ed or tested.

## Warning: fire risk

- Power the board with 5 V at J1 only. Never go above 6 V.
- Never connect the battery (up to 50.4 V) to this board.
- Do not fit J8, R4, R5, R6 or C19. They are an unused battery-sensing circuit.

## Opening the project

Open `AERO_FC.PrjPcb` in Altium Designer. The barometer in the schematic
(DPS310) is obsolete. Use the DPS368XTSA1, which has the same pins.
