# Volvo XC40 / Polestar 2 battery wiki

## Battery specifications / Serial numbers
The following batteries are supported:
* 78kWh Volvo XC40 - Recharge, 2021-
* 78kWh Polestar 2 - Long range, 2020- 

![bild](https://github.com/dalathegreat/Battery-Emulator/assets/26695010/4ff233b6-1e9a-4492-a166-45a6d78af3f1)

## Wiring diagram, high voltage

## Wiring diagram, low voltage
Attached below are pictures of the BMS pinouts. Connect the pins to the LilyGo and 12V supply like this:

* Pin X to LilyGo CAN - H
* Pin X to LilyGo CAN - L
* Pin X to 12V
* Pin X GND

## Part numbers
Incase your battery is missing some wires/disconnect switches, here are the OEM part numbers and purchase links. Do note that it might be cheaper to source from your local scrapyard!
|  Product |  Purchase Link |
| :--------: | :---------: |
| Service disconnect switch XXXXXX |  XXXXXX   |

## How to compile the software for this battery type
Make sure that the settings in the `USER_SETTINGS.h` file are correct. The line:

`#define VOLVO_SPA_BATTERY`

Needs to be uncommented for the software to interface correctly with the battery.

Next step is then to select the inverter protocol that you intend to use. After setting this up, press compile and upload to the board!