# Why add CAN-FD
Some batteries use CAN-FD insteaf of just CAN. Batteries like Kia EV6 are moving towards the faster and more flexible CAN-FD. The LilyGo hardware does not support CAN-FD protocol, but this can be added with an extra MCP2518FD chip via the GPIO pins, similar to the Dual-CAN setup.

### Hardware
The hardware used is an inexpensive chip, can be purchased [HERE](https://www.aliexpress.com/item/1005006433378885.html)

### Connecting it

![bild](https://github.com/dalathegreat/Battery-Emulator/assets/26695010/c79fb40d-c865-47fc-b7b2-2c13094d0ef3)

    SCK -> Pin 12
    MOSI -> Pin 5
    MISO -> Pin 34
    CS -> Pin 18
    INT -> Pin 35
    GND (next to 3V3) -> Any GND pin on LilyGo
    3V3 -> VDD on LilyGo
    GND (next to 5V) -> Any GND pin on LilyGo (+ to GND on external 5V source)
    5V -> One pad on the LilyGo has 5V available, it is this one: ...(add pic)


![image](https://github.com/dalathegreat/Battery-Emulator/assets/22599331/7501e98b-f049-47a6-a5f7-d6c66c12f165)

