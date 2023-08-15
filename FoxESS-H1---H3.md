⚠️ This inverter does not handle a CAN connected EV battery on the same channel. If the inverter which likes to see only extended CAN frames sees standard automotive CAN frames, the inverter will enter a fault state.
This software version of the code can be found in this branch: [Dual MCP2515 CAN](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/tree/dual-can)
The solution is to add a separate CAN channel, via an additional MCP2515:
![bild](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/26695010/6ab4de34-5f87-454e-afb9-7a515b2b5ff5)

The MCP2515 modules widely available have a 5V only CAN transceiver (TJA1050).
The Lilygo has a 3.3V CAN transceiver (SN65HVD231) but also has a level shifter circuit already provisioned on board to use 5V transceivers.
So, it is viable to simply swap the can transceiver IC between the Lilygo board and the MCP2515 module to avoid having an intermediary level shifter board and having to pick up 5V from a component pad in the Lilygo of from an external supply. This requires basic SMD reworking skills.

Detailed steps of the chip swap between LilyGo and MCP2515 module:
1- Move resistor from RF to RD, since its a Zero Ohm resistor you can just remove the RF resistor and put a blob of solder or wire in RD. This will power the chip in the lilygo with 5V. Do not power up the board before swapping the chip for the 5V one.
2- With a hot air soldering gun remove the chip from the lilygo and swap it with the one from the MCP2515 module.
3- Connect the boards with jumper wires.
![lilygo-schematic](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/5718629/483451a0-827f-46b6-9deb-1360956be7dd)
![lilygo](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/5718629/4b91b1f3-b13c-49f9-b67e-cbf3ff60e732)

