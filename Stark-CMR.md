### Stark CMR hardware for Battery-Emulator
This page contains information about the Stark CMR

### Specifications

Main features of the "Stark CMR Module"
(Communication MOSFET Relay)

Power:
External supply (~12VDC, max 20VDC) with reverse polarity protection
Simultaneous USB (power+data) and external supply supported
All 3V3 logic with resetable fuse protection.

Contactor and/or system power outputs, outputs the external DC supply voltage:
1 relay channel - 10A continous, 15A max. Fuse protection 15A.
3 mosfet channels - 0,75A continous, 1,4A max. Resetable fuse protection.

Communication:
1 RS485 channel
1 CAN channel (esp32)
1 CAN/CAN-FD channel (MCP2518FD)
All protected using GDT/ESD/TVS
DIP switch for termination on all three lines

Flash / PSRAM
8MB Flash / 2MB PSRAM

Status LEDs:
Logic power, 4x outputs, status (RGB). On board as well as on
secondary plug-in pcb for better LED visibility.

Extra headers
6 available GPIO (5 freely usable, 1 bootstrapped)
JTAG header (or used as part of the 6 GPIOs)

Compact all-in-one solution for most setups makes for a very clean install. 
No external hardware needed in most cases, just the ~12VDC supply.
Mounted in DIN rail enclosure, 3 modules wide. Pluggable screw terminals.
All crucial components are original "brand name" ones, all RoHS
Freshly released (2024) CAN-FD transceiver with additional internal protection
Test points for GND, VCC, Regulator input, 3V3 and VBUS

### Pictures

### Contact
For more information on this board visit the project discord or contact [johan@redispose.se](mailto:johan@redispose.se)