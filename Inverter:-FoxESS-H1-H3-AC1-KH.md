> [!CAUTION]
> Working with high voltage is dangerous. Always follow local laws and regulations regarding high voltage work. If you are unsure about the rules in your country, consult a licensed electrician for more information.

# ⚠️ Word of caution, CAN overvoltage ⚠️
FoxESS inverters can burn up CAN chips if there are differences in protective earth. Make sure the inverter and battery have a solid connection to protective earth (PE) on their casings. Also recommended to ground the communication shield wire in one end. Failure to do this will lead to the VP231 CAN transceiver chip burning up! 🔥 See [this diagram for more info how to connect PE](https://github.com/dalathegreat/Battery-Emulator/wiki#can-wiring-troubleshooting)

# Word of caution, isolated CAN

> [!IMPORTANT]  
> This inverter does not handle a CAN connected EV battery on the same channel.
If the inverter which likes to see only extended CAN frames sees standard automotive CAN frames, the inverter will enter a fault state.

This can be solved in a few ways:

   - One option is to use [add on MCP2515](https://github.com/dalathegreat/Battery-Emulator/wiki/CAN-add%E2%80%90on-(MCP2515)) board
   - Another options is to use [add on CAN-FD MCP2518](https://github.com/dalathegreat/Battery-Emulator/wiki/CAN%E2%80%90FD-add%E2%80%90on-(MCP2518FD)) board 
   - Third option is to use [Stark CMR hardware](https://github.com/dalathegreat/Battery-Emulator/wiki/Hardware:-Stark-CMR)
   - Fourth option is to use a [CAN filter](https://github.com/dalathegreat/Battery-Emulator/wiki/CAN-filter-hardware) between inverter and the rest of the system 

## Compatible FoxESS inverters
* FoxESS H1
   * Use `FOXESS_CAN` primarily.
   * Can also use `SOLAX_CAN` protocol, but some values will be wrong
* FoxESS H3
   * Uses `FOXESS_CAN` protocol
* FoxESS AC1
   * Uses `SOLAX_CAN` protocol
* FoxESS KH
   * Works with both `SOLAX_CAN` and `FOXESS_CAN` protocols
## Communication wiring
The FoxESS inverter works via CAN. Connect the Inverter side Pin 4 & 5 to the Battery-Emulator

![image](https://github.com/user-attachments/assets/60c3b180-035d-4ebe-820c-83edeae1625e)


## Compiling the software for FoxESS inverters
Make sure that the settings in the "USER_SETTINGS.h" file are correct. Depending on which inverter model you use, select either the Solax or the Foxess protocol.

`#define SOLAX_CAN        //Enable this line to emulate a "SolaX Triple Power LFP" over CAN bus`

`#define FOXESS_CAN       //Enable this line to emulate a "HV2600/ECS4100 battery" over CAN bus`

Next step is then to select the battery that you intend to use, for instance if you use LEAF battery, make sure the following line is uncommented:

`#define BATTERY_TYPE_LEAF         // See NISSAN-LEAF-BATTERY.h for more LEAF battery settings`

After setting this up, flash the board.

## Troubleshooting


|  Problem |  Possible fix |
| :--------: | :---------: |
| Inverter stuck in "Waiting..." | Check that high voltage is present on inverter terminals, and that polarity is right way |
| Event CAN_INVERTER_MISSING active | Check that can_config is set properly for .inverter . It also might be a good idea to restart the inverter itself. It sometimes does not recover the startup routine if you have disconnected wires on the fly |
| Inverter switched off | ‘long press to activate’ on the inverter screen |

## Installation examples
Feel free to add your own images here!

