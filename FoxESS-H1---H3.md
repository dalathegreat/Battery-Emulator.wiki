⚠️ This inverter does not handle a CAN connected EV battery on the same channel.
If the inverter which likes to see only extended CAN frames sees standard automotive CAN frames, the inverter will enter a fault state.

This can be solved in two ways:

* You can use Double Lilygo's (Explained here: https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Double-LilyGo )
* You can add an isolated CAN channel (Explained here: https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Dual-Can-(MCP2515-add%E2%80%90on) )


