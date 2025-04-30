> [!CAUTION]
> Working with high voltage is dangerous. Always follow local laws and regulations regarding high voltage work. If you are unsure about the rules in your country, consult a licensed electrician for more information.

# FAQ: Renault Zoe Battery Gen1
Zoe Generation 1 batteries have perfect support in the Battery-Emulator

## Variants of the Zoe
There are 3x batteries available for the Zoe, this page focuses on the Gen1 22/41kWh batteries
* 22kWh 2012-2019, Gen1
* 41kWh 2016-2019, Gen1
* [52kWh 2019-, Gen2](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Renault-Zoe-Gen2)

## Zoe 41kWh pictures and pinout
![bild](https://github.com/dalathegreat/Battery-Emulator/assets/26695010/2adec7c4-ba11-47b0-94ea-6e67b016a88d)
![ZOE_Gen1_battery_dimensions](https://github.com/user-attachments/assets/68e03e70-fed7-4200-a07a-d61d5a927db1)
![image](https://github.com/user-attachments/assets/8fe39b7f-f687-426c-96f4-cd82c6e0dfaa)

## Testing a battery before purchasing
It is possible to connect the Battery-Emulator up to the battery, with a 12V lead acid battery, and read out the battery cellvoltages and statistics before purchasing a battery. To do this, you will need Pin 1 3 4 5 6 7 12 (see the wiring diagram further down)

Example, Zoe battery being tested with a Stark CMR and Lead acid battery before purchase

![image](https://github.com/user-attachments/assets/3a6bce99-7fe3-4a51-bc78-aa33992c478a)

## Compiling the software for Gen1 Zoe
When using the 22/41kWh Gen1 battery, be sure to enable the line `#define RENAULT_ZOE_GEN1_BATTERY` in the `USER_SETTINGS.h` file. You can also enable [Automated Contactor Control via GPIO pins](https://github.com/dalathegreat/Battery-Emulator/wiki/Contactor-Control-via-GPIO-pins) to automatically turn on the conactors when the emulator turns on, skipping the need for manually supplying power to the pins.

## Safety fuse/switch
Note the battery fuse. Do not confuse it with the version from the 52kWh battery. Use OEM fuse, part no: **993B1 5333R** 
(Needs additional confirmation as it has been found that gen1 may be 993B1 0952R and the 5333R may only be for the 52kwh, using the incorrect one could result in blown fuses or worse)
![image](https://github.com/user-attachments/assets/f416b569-c0d5-4b43-8d6c-c813ed43f15e)

Renault ZOE Gen 1 fuse has to have continiuity between two external sides (positive line):
![image](https://github.com/user-attachments/assets/b0671ecf-2bff-496d-8d83-1b80503a7ff2)

There are also two other fuses inside the pack. There is a fuse under the cover for the contactors and a fuse at the join of the two halves of the pack at the opposite end from the connectors. If the fuse in the middle of the pack blows, this shows as a cell imbalance with cell 48 being somewhere around 0v. Replacing the fuse restores operation.

## Part numbers for Renault Zoe 23/41kWh batteries
|  Product |  Purchase Link |
| :--------: | :---------: |
| Battery communication connector, Yazaki 7282-8854-30 |  [AliExpress](https://de.aliexpress.com/item/4000174903780.html)   |
| High voltage connector 80kW 297A6-5SH1A OR 297A22581R |  [Ebay](https://www.ebay.com/sch/i.html?_from=R40&_nkw=297A65SH1A&_sacat=0)   |
| Safety switch/fuse OEM Part no. 993B1 5333R | (please check above info regarding multiple parts)    |

## Wiring diagrams
Example of contactor control via SSR relays:

![image](https://github.com/user-attachments/assets/f664841e-c1fa-44af-af8a-f65001a8f356)

![image](https://github.com/user-attachments/assets/02b71582-b97c-4eca-826c-c5f70c9832a9)

## Troubleshooting
- If the cell number 48 is low, your internal battery fuse most likely has blown. Then you need to open up the battery and replace the fuse.

![image](https://github.com/user-attachments/assets/2490ccd0-aa74-48a3-90f8-d3dd60f7a95f)

