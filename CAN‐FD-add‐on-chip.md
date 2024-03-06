### CAN-FD Add-on
The LilyGo hardware does not support CAN-FD protocol, used by some 800V batteries like Kia EV6. This can be added with an extra MCP2518FD chip, via the GPIO pins, similar to the Dual-CAN setup.

### Hardware
The hardware used is an inexpensive chip, can be purchased [HERE](https://www.aliexpress.com/item/1005006433378885.html)

### Connecting it

![bild](https://github.com/dalathegreat/Battery-Emulator/assets/26695010/c79fb40d-c865-47fc-b7b2-2c13094d0ef3)

    SCK -> Pin 12 (SCK input of MCP2515)
    MOSI -> Pin 5 (SDI input of MCP2515)
    MISO -> Pin 34 (SDO output of MCP2515 | Pin 34 is input only, without pullup/down resistors)
    CS -> Pin 18 (CS input of MCP2515)
    INT -> Pin 35 (INT output of MCP2515 | | Pin 35 is input only, without pullup/down resistors)
    GND (next to 3V3) -> Any GND pin on LilyGo
    3V3 -> VDD on LilyGo
    GND (next to 5V) -> Any GND pin on LilyGo (+ to GND on external 5V source)
    5V -> 5V source
