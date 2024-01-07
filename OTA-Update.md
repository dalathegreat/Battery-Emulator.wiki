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
* Inform the IDE that you want to generate a file, via "Sketch", "Export Compiled Binary"

![bild](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/26695010/c5083ec7-e10f-422d-9f3c-386da669775c)
* This will create a folder called Build where you opened the Software.ino file

![bild](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/26695010/92eb920b-e808-4029-a163-02452c34bb3d)
* Inside the Build folder, locate the "software.ino.bin" file. This is the file to be uploaded to the board.
