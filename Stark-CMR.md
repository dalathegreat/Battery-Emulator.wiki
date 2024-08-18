### Stark CMR hardware compatible with Battery-Emulator

<img src="https://redispose.se/images/scmr01_1.png" width="400px" alt="SCMR01"><img src="https://redispose.se/images/scmr01_5.png" width="400px" alt="SCMR01"><br>
## Overview of features
### Power
* Supply voltage (+5VDC - +16VDC) protected with reverse polarity circuitry
* Operating current < 300mA @ 3,3VDC when all outputs are activated
* Simultaneous USB connection and external power supply supported
* All 3V3 logic with resettable over-current protection
* Four individually controllable power outputs, equal to the DC input voltage consisting of:
* 1 relay channel, 10A maximum
* 3 MOSFET channels, 0,65A continuous, 1,4A maximum with resettable over-current protection
### Communication
* 1 x RS485 channel
* 1 x CAN channel (ESP32)
* 1 x CAN/CAN-FD channel (MCP2518FD)
* All of the above protected using GDT/ESD/TVS discrete components
* Easily accessible DIP switches for termination on all three lines
### SoC
ESP32-WROOM-32E equipped with 8MB Flash and 2MB PSRAM
### Status LEDs
* 1 x logic power indicator (blue)
* 4 x outputs status indicators (green, yellow, orange, red)
* 1 x programmable WS2812b (RGB)
* All except power indicator available on board as well as on secondary plug-in PCB for better visibility
### Extra headers
* 7 available GPIOs (5 freely usable, 1 bootstrapped, 1 conditioned)
* SPI/JTAG header (or used as part of the 6 GPIOs)
* Maximum current per GPIO must not exceed 20mA
### Control / Interaction
* 1 x USB-C power and data connector
* 3 x DIP-switches toggling individual termination resistors for RS585, CAN and CAN/CAN-FD
* 2 x Momentary switches for SoC manual reset and flash (GPIO-0 to GND) functions

### Contact
For more information on this board visit the project discord or contact [johan@redispose.se](mailto:johan@redispose.se)

### Documents
[Instruction manual SCMR01 v1.3](https://redispose.se/documents/Instruction%20Manual%20SCMR01%20v1.3.pdf)