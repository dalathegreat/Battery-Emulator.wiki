## Compatible Deye inverters
* Deye SUN 5-20K-SG01HP3-EU-AM2 ✅ 
* Deye SUN 29.9-50K SG01HP3-EU-BM3 (should work, feel free to test!)

## Communication wiring
The Deye inverter works via CAN. The LilyGo board can have both a CAN battery and a CAN inverter connected on the same pins. When the board is used with two CAN devices at the same time, the terminating resistor needs to be removed from the board.[See this picture for location](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/blob/main/Images/RemoveThisWhenUsingCANinverter.png)

## Compiling the software for Deye inverters
Make sure that the settings in the "USER_SETTINGS.h" file are correct. The line:

`#define CAN_BYD       //Enable this line to emulate a "BYD Battery-Box Premium HVS" over CAN Bus`

Needs to be uncommented for the software to emulate the BYD protocol over CAN. Next step is then to select the battery that you intend to use, for instance if you use LEAF battery, make sure the following line is uncommented:

`#define BATTERY_TYPE_LEAF         // See NISSAN-LEAF-BATTERY.h for more LEAF battery settings`

After setting this up, flash the board!

## Installation examples
![bild](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/26695010/8db4bdcc-679a-4cc8-94b7-669189b3a414)
