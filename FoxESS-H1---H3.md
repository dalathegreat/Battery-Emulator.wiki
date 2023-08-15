⚠️ This inverter does not handle a CAN connected EV battery on the same channel. If the inverter which likes to see only extended CAN frames sees standard automotive CAN frames, the inverter will enter a fault state.

The solution is to add a separate CAN channel, via an additional MCP2515:
![bild](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/26695010/6ab4de34-5f87-454e-afb9-7a515b2b5ff5)
TODO: Add info on HW mod required

This software version of the code can be found in this branch: [Dual MCP2515 CAN](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/tree/dual-can)