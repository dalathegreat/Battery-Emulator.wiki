## Communication wiring
The Sungrow inverter works via CAN. The LilyGo board can have both a CAN battery and a CAN inverter connected on the same pins. When the board is used with two CAN devices at the same time, the terminating resistor needs to be removed from the board.[See this picture for location](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/blob/main/Images/RemoveThisWhenUsingCANinverter.png)

## Compiling the software for Sungrow inverters
Make sure that the settings in the "Software.ino" file are correct. The line:

`#define CAN_BYD       //Enable this line to emulate a "BYD Battery-Box Premium HVS" over CAN Bus`

Needs to be uncommented for the software to emulate the BYD protocol over CAN. Next step is then to select the battery that you intend to use, for instance if you use LEAF battery, make sure the following line is uncommented:

`#define BATTERY_TYPE_LEAF         // See NISSAN-LEAF-BATTERY.h for more LEAF battery settings`

After setting this up, flash the board!

## Starting and stopping the system
When turning the system on, follow this startup procedure. Work quick, to avoid the inverter getting stuck in battery not detected mode.
### Startup
1. First start the Sungrow inverter via AC switch
2. Turn on the Solar DC switch
3. Turn on the Battery DC switch
4. Start the LEAF battery BMS with 12V
5. Start the LilyGo hardware with 5V
6. Then either handle precharge/contactor closing manually or let the LilyGo hardware handle it automatically

### Shutdown
1. Turn off the LEAF BMS, cut the 12V supply to it. Wait 60seconds
2. LilyGo status LED will turn red. The Fronius inverter will within 30seconds stop using the battery.
3. After 30s has passed, turn off the contactors incase the LilyGo isn't setup to automatically handle them
5. Turn off the Fronius inverter via AC switch
4. Turn off the Battery DC switch
2. Turn off the Solar DC switch