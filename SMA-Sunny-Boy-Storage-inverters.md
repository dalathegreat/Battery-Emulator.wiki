> [!CAUTION]
> Working with high voltage is dangerous. Always follow local laws and regulations regarding high voltage work. If you are unsure about the rules in your country, consult a licensed electrician for more information.

## Compatible SMA inverters
* Sunny Boy Storage 2.5
* Sunny Boy Storage 3.7
* Sunny Boy Storage 5.0
* Sunny Boy Storage 6.0

## Inverter setup
You'll need the installer password (or buy PUK from SMA) for the web interface of the inverter.

Set to "BYD Battery Box H" (and not "Premium HVS").

## Communication wiring
The Sunny Boy Storage inverter works via CAN. The LilyGo board can have both a CAN battery and a CAN inverter connected on the same pins. When the board is used with two CAN devices at the same time, the terminating resistor needs to be removed from the board.[See this picture for location](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/blob/main/Images/RemoveThisWhenUsingCANinverter.png)

## Compiling the software for SMA Sunny Boy Storage inverters
Make sure that the settings in the "USER_SETTINGS.h" file are correct. The line:

`#define SMA_CAN	//Enable this line to emulate a "BYD Battery-Box H 8.9kWh, 7 mod" over CAN bus`

Needs to be uncommented for the software to emulate the SMA specific BYD H protocol over CAN. Next step is then to select the battery that you intend to use, for instance if you use LEAF battery, make sure the following line is uncommented:

`#define BATTERY_TYPE_LEAF         // See NISSAN-LEAF-BATTERY.h for more LEAF battery settings`

After setting this up, flash the board!

## Installation examples
Please feel free to add!

