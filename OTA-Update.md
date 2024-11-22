### What is OTA?
Over-the-Air (OTA) update is a mechanism that allows firmware updates to be deployed to ESP32 devices wirelessly, eliminating the need for physical connections. Elegant OTA is the library that facilitates this process on ESP32 microcontrollers.

### Prerequisites
Before being able to use OTA, ensure you have the following prerequisites:
* `#define WEBSERVER` enabled in the `USER_SETTINGS.h` file on the already flashed software
* A Wifi connection established to the board
   * Either a direct connection to the board
   * OR a connection via a router (see `USER_SETTINGS.cpp` for Wifi settings)

> [!TIP]
> Starting from version 7.0.0 , many settings are stored to persistent memory. This means that all the things you configure in Webserver (Wifi settings, max charge/discharge rate, SOC scaling settings, Battery capacity) dont have to be configured again. The system will use the previously set settings automatically!

### Generating the .bin File via Arduino IDE
To use the OTA feature, you need to generate a firmware binary (.bin) file from your Arduino IDE project. Follow these steps:
* Open your Arduino IDE and load the new Battery-Emulator release you want to update to the board.
* Configure your project settings, **ensuring the correct battery/inverter settings** is selected in the `USER_SETTINGS.h` file
* Also ensure that your CAN mappings are correct in the `USER_SETTINGS.cpp` file
* Verify and compile your sketch.
* Inform the IDE that you want to generate a file, via "Sketch", "Export Compiled Binary"

![bild](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/26695010/c5083ec7-e10f-422d-9f3c-386da669775c)
* This will create a folder called Build where you opened the Software.ino file

![bild](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/26695010/92eb920b-e808-4029-a163-02452c34bb3d)
* Inside the Build folder, locate the "software.ino.bin" file. This is the file to be uploaded to the board.

### Performing the OTA update
* Start by navigating to the web address (Note that IP will be different compared to direct / router connection)
* At the bottom of the page, click the "Perform OTA update"

![bild](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/26695010/ea45ba9e-3607-4f40-a9da-dd1a2b759088)
* On the ElegantOTA page, select the "Select file" option

![bild](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/26695010/6307eda9-b558-4b87-8ba2-f4f65b6b6165)

* Select the `Software.ino.bin` file found in the '...\Battery-Emulator\Software\build\esp32.esp32.esp32\' folder, that you generated previously

* Flashing will commence, once completed you will see this message:
![bild](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/26695010/15be4272-7666-45dc-88a2-1881f17436f1)

* Congratulations, you have now updated the firmware remotely over the air! 🥳 
