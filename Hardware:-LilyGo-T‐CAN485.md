## Hardware basics
The LilyGo T-CAN485 is what the Battery-Emulator originally started development with. It is a very inexpensive microcontroller, that runs the entire project with a breeze.

## Purchase link
The hardware can be bought via sites like [AliExpress](https://www.aliexpress.com/item/1005003624034092.html)

## Hardware info
The hardware has more details on LilyGo's Github page
https://github.com/Xinyuan-LilyGO/T-CAN485

## Expanding the board
The board comes with 1x CAN channel, and 1x RS485 channel. Some integrations need more than 1 channel, in these cases the LilyGo can be extended with add-on CAN channels:

- [CAN add‐on](https://github.com/dalathegreat/Battery-Emulator/wiki/CAN-add%E2%80%90on-(MCP2515))
- [CAN-FD add on](https://github.com/dalathegreat/Battery-Emulator/wiki/CAN%E2%80%90FD-add%E2%80%90on-(MCP2518FD))

## Enhancements notes, things to know
The chip has the tendacy to run quite hot. Some people book good results by adding a RAM or Raspberry Pi heatsinks on the chip, reducint the heat.
Above 80 degrees the BE screen turns yellow as a warning, and above 95 degrees damage is possible.
Take this into consideration when building enclosures for it.
If the situation is crifical (hot and direct sun), you can use a [Peltier element with fan](https://vi.aliexpress.com/item/1005006997029775.html).

There are several enclosure designs that can be 3D printed, so it can be mounted on a DIN rail.
https://www.thingiverse.com/thing:6788996

https://www.thingiverse.com/thing:7029497

The lilygo has an internal voltage regulator, and input is rated at 5-12 volts. 
Not all lillygos actually work on 5V. A higher input is needed often. 
Some report issues above 12 volts, other run boards fine at 14.4 volts. It is not yet determined what causes these variations.

It is recommended to use a PSU like [DC1036P](https://www.aliexpress.com/w/wholesale-DC1036P.html) or Well DC-HALE36-WL (36W)
