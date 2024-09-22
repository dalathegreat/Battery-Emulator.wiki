> [!CAUTION]
> Working with high voltage is dangerous. Always follow local laws and regulations regarding high voltage work. If you are unsure about the rules in your country, consult a licensed electrician for more information.

# FAQ: Renault Zoe Battery Gen1
Gen1 Zoe batteries are marked Stable in the software. However, not all values are available via CAN, there are still improvements that can be made. Some values are estimated based on others, help wanted on reverse engineering the last values. See the TODO in the Gen1.cpp file for more info

## Variants of the Zoe
There are 3x batteries available for the Zoe, this page focuses on the Gen1 22/41kWh batteries
* 22kWh 2012-2019, Gen1
* 41kWh 2016-2019, Gen1
* [52kWh 2019-, Gen2](https://github.com/dalathegreat/Battery-Emulator/wiki/Renault-Zoe-Battery-Gen2)

## Zoe 41kWh pictures and pinout
![bild](https://github.com/dalathegreat/Battery-Emulator/assets/26695010/2adec7c4-ba11-47b0-94ea-6e67b016a88d)
![bild](https://github.com/dalathegreat/Battery-Emulator/assets/26695010/8aa74f15-a482-4ec6-a750-12e4df960503)
![bild](https://github.com/dalathegreat/Battery-Emulator/assets/147211335/cb0c3375-f061-43fd-b77b-60f97cf37417)

## Compiling the software for Gen1 Zoe
When using the 22/41kWh Gen1 battery, be sure to enable the line `#define RENAULT_ZOE_GEN1_BATTERY` in the `USER_SETTINGS.h` file. You can also enable [Automated Contactor Control via GPIO pins](https://github.com/dalathegreat/Battery-Emulator/wiki/Contactor-Control-via-GPIO-pins) to automatically turn on the conactors when the emulator turns on, skipping the need for manually supplying power to the pins.

## Wiring diagrams
Feel free to attach wiring diagrams of a completed build!

### Automatic contactor control wiring

