### What is OTA?
Over-the-Air (OTA) update is a mechanism that allows firmware updates to be deployed to ESP32 devices wirelessly, eliminating the need for physical connections. Elegant OTA is a tool or library that facilitates this process on ESP32 microcontrollers.

### Prerequisites
Before being able to use OTA, ensure you have the following prerequisites:
* `#define WEBSERVER` enabled in the `USER_SETTINGS.h` file on the already flashed software
* A Wifi connection established to the board 
   * Either a direct connection to the board
   * OR a connection via a router (see `USER_SETTINGS.cpp` for Wifi settings)

### Generating the .bin File via Arduino IDE
To use the OTA feature, you need to generate a firmware binary (.bin) file from your Arduino IDE project. Follow these steps:
* Open your Arduino IDE and load the project you want to update.
* Configure your project settings, ensuring the correct battery/inverter settings is selected in the `USER_SETTINGS.h` file
* Verify and compile your sketch.
* Locate the generated .bin file in the Arduino IDE's temporary directory.