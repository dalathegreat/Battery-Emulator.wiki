## Compatible Goodwe inverters
* ET/BT
* EH/BH
* EHB

## Communication wiring
The GoodWe inverter works via CAN. The LilyGo board can have both a CAN battery and a CAN inverter connected on the same pins.
If communication is not working, you might have to temporarily uncomment "//InitialDataSent = 1" in function send_can_byd().
Start the LilyGo communication with the Inverter first, then battery BMS.

## Installation instructions (Updated 13/10-2023)
1. Follow the GoodWe inverter installation manual up to the point when you plug the comms and battery connector terminals in
1. Unsolder the canbus terminating resistor on the Lilygo board (as per above)
1. Connect both the inverter canbus and battery canbus to the board
1. Double check your code to make sure the contactors will isolate under the required fault conditions
1. Plug in the battery connector (make sure the terminals are not live)
1. Double double check all your wiring. Especially pay attention to CAN termination (System should have 60Ohm between High-Low when OFF)
1. Switch your battery breaker on
1. Enable the contactors and the inverter will configure and connect if all has gone well.
1. Configure the inverter with the battery connected (this is where the GoodWe software can be a little glitchy)

![afbeelding_2023-11-25_153042647](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/26695010/556314b2-6b31-4b6b-b32f-239547f1fc48)

## Starting and stopping the system
When turning the system on, follow this startup procedure. Work quick, to avoid the inverter getting stuck in battery not detected mode.
### Startup
1. First start the GoodWe inverter via AC switch
2. Turn ON the Solar DC safety disconnect switch
3. Turn ON the Battery DC safety disconnect switch
5. Start the LilyGo hardware
4. Start the Battery BMS
6. Then either handle precharge/contactor closing manually or let the LilyGo hardware handle it automatically

### Shutdown
1. Turn off the Battery BMS, cut the 12V supply to it. Wait 60seconds
2. LilyGo status LED will turn red when no battery detected. The inverter will stop using the battery.
3. After 30s has passed, turn off the power to battery contactors incase the LilyGo isn't setup to automatically open them
4. Turn off the LilyGo board
5. Turn off the Goodwe inverter via AC disconnect switch
4. Turn off the Battery DC safety disconnect switch
2. Turn off the Solar DC safety disconnect switch


## Compiling the software for GoodWe inverters
Make sure that the settings in the "USER_SETTINGS.h" file are correct. The line:

`#define CAN_BYD       //Enable this line to emulate a "BYD Battery-Box Premium HVS" over CAN Bus`

Needs to be uncommented for the software to emulate the BYD protocol over CAN. Next step is then to select the battery that you intend to use, for instance if you use LEAF battery, make sure the following line is uncommented:

`#define BATTERY_TYPE_LEAF         // See NISSAN-LEAF-BATTERY.h for more LEAF battery settings`

After setting this up, flash the board!

## Installation examples
(PICTURES AND DETAILS WILL COME HERE WINTER 2023)