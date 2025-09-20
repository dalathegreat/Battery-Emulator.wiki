### Stark CMR hardware compatible with Battery-Emulator

<img src="https://redispose.se/image/catalog/SCMR02.jpg" width="400px" alt="SCMR02"><img src="https://redispose.se/image/catalog/scmr01_5.jpg" width="400px" alt="SCMR01"><br>
## Overview of features
### Power
Supply voltage (+5VDC - +16VDC) protected with reverse polarity circuitry<br/>
Operating current < 300mA @ 3,3VDC when all outputs are activated<br/>
Simultaneous USB connection and external power supply supported<br/>
All 3V3 logic with resettable over-current protection<br/>
Four individually controllable power outputs, equal to the DC input voltage consisting of:<br/>
* 1 relay channel, 7A continuous, 12A maximum. Located on the main output 1 connector.
* 3 MOSFET channels, 0,65A continuous, 1,4A maximum with resettable over-current protection.<br/><br/>
The MOSFET channels are located on the secondary output connector.<br/>
Current specifications are valid at a surrounding temperature of 25°C or below.<br/>
### Communication
* 1 x RS485 channel using Texas Instruments transceiver
* 1 x CAN channel using Texas Instruments transceiver
* 1 x CAN/CAN-FD channel using Microchip technology MCP2518FD controller and Texas Instruments transceiver<br/><br/>
All of the above protected using GDT/ESD/TVS discrete components<br/>
Easily accessible DIP switches for termination on all three lines<br/>
### SoC
ESP32-WROOM-32E using ESP32-D0WDR2-V3<br/>
Xtensa® dual-core 32-bit LX6 microprocessor, up to 240 MHz<br/>
448 KB ROM, 520 KB SRAM, 16 KB SRAM in RTC<br/>
Equipped with 8MB Flash and 2MB PSRAM<br/>
### Status LEDs
* 1 x logic power indicator (Blue)<br/>
* 4 x outputs status indicators (Green: GPIO 25, Yellow: GPIO 33, Orange: GPIO 32, Red: GPIO 23)<br/>
* 1 x programmable REG WS2812B (GPIO 4)<br/><br/>
All except power indicator available on board as well as on perpendicular plug-in PCB for better visibility<br/>
### Extra headers
7 available GPIOs (5 freely usable, 1 bootstrapped, 1 conditioned)<br/>
SPI/JTAG header (or used as part of the 6 GPIOs)<br/>
Maximum current per GPIO must not exceed 20mA<br/>
### Physical control / Interaction
* 1 x USB-C power and data connector<br/>
* 3 x DIP-switches toggling individual termination resistors for RS585, CAN and CAN/CAN-FD<br/>
* 2 x Momentary switches for SoC manual reset and flash (GPIO-0 to GND) functions<br/>
* 1 x JTAG header<br/>

### Flashing settings

Start by watching this [quickstart guide](https://www.youtube.com/watch?v=hcl2GdHc0Y0)

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/hcl2GdHc0Y0/0.jpg)](https://www.youtube.com/watch?v=hcl2GdHc0Y0)

Set the following options in the top of the Arduino IDE, Tools section (same as other hardwares)

<img width="393" height="364" alt="image" src="https://github.com/user-attachments/assets/cbdf090b-62de-4be1-985b-7f50f96ce455" />

Make sure that `HW_STARK` is set in the USER_SETTINGS.h file

![image](https://github.com/user-attachments/assets/2137eab6-118f-4948-ae34-5f5a67d99b44)

### Where can I get one?
Additional information on the Stark CMR and upcoming related products is available at [redispose.se](https://redispose.se) where you also have the option to buy the unit<br/>
On the [project discord](https://www.patreon.com/c/dala) you'll find a thread called "Stark Hardware" where you can chat to Stark CMR users.<br/>
You're also welcome to contact [Johan](mailto:info@redispose.se) directly if you have any questions regarding the hardware.

### Documents
[Latest instruction manual SCMR01](https://redispose.se/documents/latest.php?type=SCMR01)

[Latest instruction manual SCMR02](https://redispose.se/documents/latest.php?type=SCMR02)

### Example connection diagram
This is an example wiring diagram for connecting the Stark CRM, a Nissan Leaf battery pack, a Fronius inverter and an E-stop button (NC). This diagram shows _high side_ switching contactors which is found in most battery packs. I.e. +12V is "fed into" the battery on the dedicated pins to close the contactors.
![SCMR Leaf Fronius wiring diagram](https://redispose.se/image/catalog/scmr_wiring_leaf_fro.png)
_Notes: All connections marked GND on the SCMR are joined via the GND plane of the PCB. 5V is the suggested voltage level for the E-stop in this case but it will also work using 12V or 3.3V._

The next wiring diagram shows an example for wiring a Renault Zoe battery. This differs from the previous example as the contactors use _low side_ switching, i.e. the contactors will be closed when the dedicated pins from the contactors on the battery are "shorted to ground". 
![image](https://github.com/user-attachments/assets/51b37e32-053a-4db3-bb11-d250ebb60649)

## Over the air (OTA) software updates
When updating this board [OTA](https://github.com/dalathegreat/Battery-Emulator/wiki/OTA-Update), be sure to select the software marked for this board. The files will be marked like this, signaling that this is **Stark** hardware

`BE_vX.Y.Z_StarkCMR.ota.bin`