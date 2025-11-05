SmartCar - Professional Robot Car (Levels 1-4)
================================================

This repository contains a professional, modular implementation of the Smart Car project.
It includes:
 - Modular source files for Arduino (motor, horn, sensors, ui, bluetooth)
 - A merged sketch (SmartCar.ino) for convenience
 - MIT App Inventor instructions for an Android controller app
 - README and usage notes

How to use
----------
1. Open the "SmartCar" folder.
2. If you want modular approach: open SmartCar.ino in the Arduino IDE (it will include the .h/.cpp files).
   - On some platforms (Windows IDE), place all files in a single folder and open SmartCar.ino.
3. Adjust VBATT_DIVIDER in sensors.cpp to match your voltage divider resistor values.
4. Upload to Arduino UNO.

Telemetry
---------
The Arduino sends telemetry over the HC-05 Bluetooth every ~800ms:
Example line:
<spd=75,dist=30,batt=11.80,mode=AUTO>

MIT App Inventor
---------------
See MIT_App_Inventor_Instructions.txt for step-by-step guide and blocks.

License
-------
Use and modify freely. Provide attribution if used in public projects.
