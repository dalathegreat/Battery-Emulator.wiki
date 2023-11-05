## Compatible Sofar inverters
* HYD 5KTL
* HYD 6KTL
* HYD 8KTL
* HYD 10KTL
* HYD 15KTL
* HYD 20KTL

## Communication wiring
The Sofar inverter works via CAN. The LilyGo board can have both a CAN battery and a CAN inverter connected on the same pins. When the board is used with two CAN devices at the same time, the terminating resistor needs to be removed from the board.[See this picture for location](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/blob/main/Images/RemoveThisWhenUsingCANinverter.png)

## Compiling the software for Sofar inverters
Make sure that the settings in the "USER_SETTINGS.h" file are correct. The line:

`#define PYLON_CAN		 //Enable this line to emulate a "Pylontech battery" over CAN bus`

Needs to be uncommented for the software to emulate the Pylon protocol over CAN. Note also that some Sofar inverters need to have the CAN IDs ending with 1. This can be achieved by uncommenting the line SEND_1 in the PYLON-CAN.cpp file:
![bild](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/26695010/8bcb5503-9579-458f-a5b7-b03b6b4f3141)

Next step is then to select the battery that you intend to use, for instance if you use LEAF battery, make sure the following line is uncommented:

`#define BATTERY_TYPE_LEAF         // See NISSAN-LEAF-BATTERY.h for more LEAF battery settings`

After setting this up, flash the board!

## Installation examples
Please add examples if you have one :)

## Sofar CAN
Sofar CAN is under development. See the attached .zip file for more info on this protocol
[SofarDocuments.zip](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/files/13260240/SofarDocuments.zip)
