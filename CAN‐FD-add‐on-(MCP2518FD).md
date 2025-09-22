# Why add CAN-FD
Some batteries use CAN-FD insteaf of just CAN. Batteries like Kia EV6 are moving towards the faster and more flexible CAN-FD. The LilyGo hardware does not support CAN-FD protocol, but this can be added with an extra MCP2518FD chip via the GPIO pins, similar to the CAN add-on setup.

> [!TIP]
> The CAN-FD chip can also be used for normal CAN. Just enable the USE_CANFD_INTERFACE_AS_CLASSIC_CAN , and you can use the add-on chip with classic CAN batteries.

### Hardware
The hardware used is an inexpensive chip, "MCP2518FD Pro", which can be purchased [HERE](https://www.aliexpress.com/item/1005006433378885.html)

> [!NOTE]
> While the code techincally works with MCP2517FD chips, these chips have nasty hardware bugs and should be avoided. Please source MCP2518FD chips instead to ensure proper CAN-FD operation.

### Connecting it

![lilygo-and-canfd](https://github.com/dalathegreat/Battery-Emulator/assets/26695010/26c54d4e-2558-4dbf-b2ab-3f1112f54264)

    MCP2518FD -> Lilygo
    ___________________
    SCK  -> IO 12
    MOSI -> IO 5
    MISO -> IO 34
    CS   -> IO 18
    INT  -> IO 35
    GND (next to 3V3) -> Any GND pin on LilyGo
    3V3  -> VDD on LilyGo
    GND (next to 5V) -> Any GND pin on LilyGo (+ to GND on external 5V source)
    5V   -> 5V source, can be same as feeds LilyGo via the input pins

#### Alternative 5V source
The Lilygo also has a 3V3 to 5V boost switch-mode power supply (it is used for the RS485 chip on the Lilygo). It does not have an overly convenient location for connecting, but it can be soldered to one side of C62 (side closest to C64). The Lilygo can then be powered with 12V, which can be more convenient than powering the Lilygo with 5V. See the red wire in the image below. Of course the 5V supply on the Lilygo must be enabled for this to work.

![image](https://github.com/user-attachments/assets/e06fe2c0-33be-4e59-8320-165280c24f28)


#### Alternative hardware
[Another board](https://www.aliexpress.com/item/1005007349452566.html) built around the same "MCP2518FD Pro" chip has been shown to work once the oscillator is configured to `OSC_20MHz` - see details below

![CAN_FD_Lilygo](https://github.com/user-attachments/assets/6a917a9d-e0cf-4429-b9b0-a4551e21c674)

The labelling on this board is slightly different:

    MCP2518FD -> Lilygo
    ___________________
    SCK -> IO 12
    SDI -> IO 5
    SDO -> IO 34
    nCS -> IO 18
    INT -> IO 35
    GND (next to 3V3) -> Any GND pin on LilyGo
    3V3 -> VDD on LilyGo
    GND (next to 5V) -> Any GND pin on LilyGo (+ to GND on external 5V source)
    5V -> 5V source, can be same as feeds LilyGo via the input pins

NB: Only one GND connector is technically required if the same ground is being used for the LilyGo

### Software setup
Start by enabling the `CANFD_ADDON` flag in the `USER_SETTINGS.h` file. Then configure the battery to use this CAN interface in the `USER_SETTINGS.cpp` file. Select `CAN_ADDON_FD_MCP2518` on the component that you intend to connect to the chip.


> [!NOTE]
> Remember to configure crystal according to your PCB!

Depending on your add-on board, there may be different oscillator crystals. On the "MCP2518FD Pro" board, it is 40MHz, while on some others, it is 20MHz. If you don’t have a 40MHz oscillator, you need to update `CANFD_ADDON_CRYSTAL_FREQUENCY_MHZ` from `OSC_40MHz` to `OSC_20MHz` in the `USER_SETTINGS.h` file.

Example picture, board with 40.0Mhz crystal:

![image](https://github.com/user-attachments/assets/2eb7e828-4838-4b95-b8d4-83862c618f44)


The default settings are 500kbit/s arbitration bit rate, and 2 Mbit/s data bit rate. Incase you have a battery that needs some other bit rate settings, this can be changed in the Software.ino file.

## Testing that the interface works
If you are unsure if the newly added add-on chip works, you can perform the following loopback test. Connect CAN-H and CAN-L to the native CAN channel with two wires, and set up the code to transmit messages via for instance the SCHNEIDER_CAN protocol. Remember to enable USE_CANFD_INTERFACE_AS_CLASSIC_CAN , and also to configure the .inverter CAN channel to CANFD_ADDON_MCP2518. Once it is all set up, use the [CAN logging page](https://github.com/dalathegreat/Battery-Emulator/wiki/CAN-logging) to verify that you get incoming RX messages that match the TX.

Test settings, for looping back CAN with SCHNEIDER_CAN

![image](https://github.com/user-attachments/assets/02e479d0-bc47-4829-a798-8dde0a09ff4c)

![image](https://github.com/user-attachments/assets/2abc7c09-4b01-4343-a64a-5d1525dd3379)

![image](https://github.com/user-attachments/assets/13e9ba7d-bb55-4de4-9b9e-893050c3b6bf)

Example where wires not connected: (Only TX, no RX messages)

![image](https://github.com/user-attachments/assets/343bb195-806e-47b0-b450-3c0d342f9551)

Example where wires connected (Everything works, TX and RX incoming on native)

![image](https://github.com/user-attachments/assets/b079c6ba-6cd1-4ffd-9b7c-dcedd4064abc)


## Logging CAN-FD messages
It is possible to log CAN messages via USB serial or Webserver, see the [CAN logging page](https://github.com/dalathegreat/Battery-Emulator/wiki/CAN-logging) for more info