> [!CAUTION]
> Working with high voltage is dangerous. Always follow local laws and regulations regarding high voltage work. If you are unsure about the rules in your country, consult a licensed electrician for more information.

# Word of caution, isolated CAN

> [!IMPORTANT]  
> This inverter does not handle a CAN connected EV battery on the same channel.
If the inverter which likes to see only extended CAN frames sees standard automotive CAN frames, the inverter will enter a fault state.

This can be solved in two ways:

* You can use [Double Lilygo's](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Double-LilyGo)
* You can [add an isolated MCP2515 CAN channel](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Dual-Can-(MCP2515-add%E2%80%90on))

## Compatible FoxESS inverters
* FoxESS H1
* FoxESS H3
* FoxESS AC1

## Communication wiring
The FoxESS inverter works via CAN

## Compiling the software for FoxESS inverters
Make sure that the settings in the "USER_SETTINGS.h" file are correct. The line:

`#define SOLAX_CAN        //Enable this line to emulate a "SolaX Triple Power LFP" over CAN bus`

Needs to be uncommented for the software to emulate the Solax protocol over CAN.

Next step is then to select the battery that you intend to use, for instance if you use LEAF battery, make sure the following line is uncommented:

`#define BATTERY_TYPE_LEAF         // See NISSAN-LEAF-BATTERY.h for more LEAF battery settings`

After setting this up, flash the board.

## Installation examples
Feel free to add your own images here!

