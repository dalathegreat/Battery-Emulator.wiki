> [!CAUTION]
> Working with high voltage is dangerous. Always follow local laws and regulations regarding high voltage work. If you are unsure about the rules in your country, consult a licensed electrician for more information.

## Compatible SMA inverters
* Sunny Boy Storage 2.5
* Sunny Boy Storage 3.7
* Sunny Boy Storage 5.0
* Sunny Boy Storage 6.0

## Inverter setup
You'll need the installer password (or buy PUK from SMA) for the web interface of the inverter.

Set battery type to "BYD Battery Box HVS"

Connect the Enable line and CAN communication to the Battery-Emulator.

# Word of caution, isolated CAN
⚠️ This inverter does not handle a CAN connected EV battery on the same channel.
If the inverter which likes to see only BYD CAN frames sees standard automotive CAN frames, the inverter will enter a fault state.

This can be solved in three ways:

* You can use [Double Lilygo's](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Double-LilyGo)
* You can [add an isolated MCP2515 CAN channel](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Dual-Can-(MCP2515-add%E2%80%90on))
* You can use the [Stark CMR](https://github.com/dalathegreat/Battery-Emulator/wiki/Stark-CMR) board

ℹ️ The inverter contains a 120 Ohm terminating resistor on CAN-H/L pins

ℹ️ Grounding is extremely important for all inverters. Make sure the battery case is connected to protective earth, and the shield part of the twisted pair CAN is connected to PE also! Failing to do this will result in CAN errors.

## Compiling the software for SMA Sunny Boy Storage inverters
Make sure that the settings in the "USER_SETTINGS.h" file are correct. The line:

`#define BYD_SMA   //Enable this line to emulate a SMA compatible "BYD Battery-Box HVS 10.2KW battery" over CAN bus`

Needs to be uncommented for the software to emulate the SMA specific BYD H protocol over CAN. Next step is then to select the battery that you intend to use, for instance if you use LEAF battery, make sure the following line is uncommented:

`#define BATTERY_TYPE_LEAF         // See NISSAN-LEAF-BATTERY.h for more LEAF battery settings`

Also, Contactor control is required to let the Battery-Emulator decide when to turn on/off the battery

`#define CONTACTOR_CONTROL     //Enable this line to have pins 25,32,33 handle automatic precharge/contactor+/contactor- closing sequence`

The 

After setting this up, flash the board!

## Installation examples
Please feel free to add!

