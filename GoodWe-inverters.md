## Compatible Goodwe inverters
* ET/BT
* EH/BH
* EHB

## Communication wiring
The Goodwe inverter works via CAN. The LilyGo board can have both a CAN battery and a CAN inverter connected on the same pins. When the board is used with two CAN devices at the same time, the terminating resistor needs to be removed from the board.[See this picture for location](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/blob/main/Images/RemoveThisWhenUsingCANinverter.png)

## Installation instructions (Updated 13/10-2023)
1. Follow the GoodWe inverter installation manual up to the point when you plug the comms and battery connector terminals in
1. Unsolder the canbus terminating resistor on the Lilygo board (as per above)
1. Connect both the BMS canbus and inverter canbus to the board
1. Double check your code to make sure the contactors will isolate under the required fault conditions
1. Plug in the battery connector (make sure the terminals are not live)
1. Double double check all your wiring
1. Switch your battery breaker on
1. Enable the contactors and the inverter will configure and connect if all has gone well.
1. Configure the inverter with the battery connected (this is where the goodwe software can be a little glitchy)

## Compiling the software for Goodwe inverters
Make sure that the settings in the "USER_SETTINGS.h" file are correct. The line:

`#define CAN_BYD       //Enable this line to emulate a "BYD Battery-Box Premium HVS" over CAN Bus`

Needs to be uncommented for the software to emulate the BYD protocol over CAN. Next step is then to select the battery that you intend to use, for instance if you use LEAF battery, make sure the following line is uncommented:

`#define BATTERY_TYPE_LEAF         // See NISSAN-LEAF-BATTERY.h for more LEAF battery settings`

After setting this up, flash the board!

## Installation examples
(PICTURES AND DETAILS WILL COME HERE WINTER 2023)