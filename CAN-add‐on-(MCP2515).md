# Why add another CAN channel?
Some Inverters do not like to see automotive CAN frames on the CAN channel meant for stationary storage. When they see these messages, they enter a fault state. To get around this, we can add an additional MCP2515 chip to the LilyGo, to get an isolated secondary CAN bus.

- Another options is to use [add on CAN-FD MCP2518](https://github.com/dalathegreat/Battery-Emulator/wiki/CAN%E2%80%90FD-add%E2%80%90on-(MCP2518FD)) board 
- Another option is to use [Stark CMR board](https://github.com/dalathegreat/Battery-Emulator/wiki/Hardware:-Stark-CMR)

## How to add an MCP2515 chip?

The solution is to add a separate CAN channel, via an additional MCP2515.

The MCP2515 modules widely available have a 5V only CAN transceiver (TJA1050).
The Lilygo has a 3.3V CAN transceiver (SN65HVD231) but also has a level shifter circuit already provisioned on board to use 5V transceivers.
So, it is viable to simply swap the can transceiver IC between the Lilygo board and the MCP2515 module to avoid having an intermediary level shifter board and having to pick up 5V from a component pad in the Lilygo or from an external supply. This requires basic SMD reworking skills.

:information_source: If you want to avoid soldering and just use the MCP2515 module, supply the VCC pin with 5V from the USB cable. This makes it so the following steps are unnecessary! :information_source: 

![image](https://github.com/user-attachments/assets/00c6fdc3-497f-48d8-9e4a-68dd26843d15)


### Optional steps for making the MCP2515 module 3.3V compatible 
Detailed steps of the chip swap between LilyGo and MCP2515 module:
1.  Move resistor from RF to RD, since its a Zero Ohm resistor you can just remove the RF resistor and put a blob of solder or wire in RD. This will power the chip in the lilygo with 5V. Do not power up the board before swapping the chip for the 5V one.
2.  With a hot air soldering gun remove the chip from the lilygo and swap it with the one from the MCP2515 module.

![lilygo-schematic](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/5718629/483451a0-827f-46b6-9deb-1360956be7dd)
![lilygo](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/5718629/4b91b1f3-b13c-49f9-b67e-cbf3ff60e732)

## Wiring diagram

Here are the pins that need to be connected via the LilyGo header and the MCP2515 chip:
* MCP2515_SCK  -> Pin 12 (SCK input of MCP2515)
* MCP2515_MOSI -> Pin 5  (SDI input of MCP2515)
* MCP2515_MISO -> Pin 34 (SDO output of MCP2515 | Pin 34 is input only, without pullup/down resistors)
* MCP2515_CS   -> Pin 18 (CS input of MCP2515)
* MCP2515_INT  -> Pin 35 (INT output of MCP2515 |  | Pin 35 is input only, without pullup/down resistors)
* GND -> Any GND pin on LilyGo
* VCC -> Any VDD pin on LilyGo if you performed chip swap. If no chip swapped, this pin needs 5V

![bild](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/26695010/4742acc7-0f0c-47fe-83c9-e1a520b5a0de)

## ℹ️ Note on crystal
The extra board has either an 8Mhz or 12Mhz crystal. Be sure to set the correct value in USER_SETTINGS.h if needed. This line:
`#define CRYSTAL_FREQUENCY_MHZ 8  //CAN_ADDON option, what is your MCP2515 add-on boards crystal frequency?` can be changed to 12 if there is an 12Mhz crystal on the board

![bild](https://github.com/user-attachments/assets/f22a8532-128c-45ca-a3f4-ece018d06908)

## Software configuration
When using the MCP2515, make sure that the can_config inside USER_SETTINGS.cpp is defined correctly. Be sure to add the CAN_ADDON_MCP2515 to the component that is connected to the add-on-CAN 

![image](https://github.com/user-attachments/assets/3f0c588f-b5d8-485e-a50b-90ad33a13d1e)

Also make sure the option #define CAN_ADDON is enabled in the USER_SETTINGS.h

![image](https://github.com/user-attachments/assets/23849e84-004c-48b8-a1d5-5546b8050d0d)

## Troubleshooting steps
If you are having problems with the MCP2515 add-on chip not detecting/sending any CAN messages, check the following:

- Check that you have #define CAN_ADDON enabled, and the interface configured
- Check that you have the correct crystal setting!
- Check that board is fed with 5V
- CAN termination OK? 
   - With everything off, do you have 60 Ohm between CAN-H and CAN-L? If not, add 120 Ohm termination resistors to the ends of the CAN network
   - The MCP2515 board has a jumper (J1) which you can enable to get a 120Ohm termination resistor
- Verify cabling is correct
   - Take a multimeter, and flip the both boards upside down. Then with everything OFF, measure continuity for each pin pad on the bottom between MCP-LilyGo. All pins should have good continuity. If you have high resistance, you might have a corroded pin somewhere.

## End result
End result, extra CAN channel added:

![bild](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/26695010/ba7ab43f-1db0-42d0-a2f6-20d82601652e)
