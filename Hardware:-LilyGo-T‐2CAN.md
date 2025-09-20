## Hardware basics
The LilyGo T-2CAN is a double CAN board, excellent for integrations that require separate CAN controllers. It is very easy to use this board on multi-CAN systems compared to the LilyGo T‐CAN485

> [!NOTE]
> This board does NOT support Modbus inverters, or RS484 batteries!

<img width="525" height="228" alt="image" src="https://github.com/user-attachments/assets/5237ad57-bf97-4e99-8645-f658b34a1813" />

## Purchase link
The hardware can be bought via sites like AliExpress, or the official [LilyGo store](https://lilygo.cc/products/t-2can)

## Hardware info
The hardware has more details on LilyGo's Github page
https://github.com/Xinyuan-LilyGO/T-2Can

> [!NOTE]
> This has an included Antenna that needs to be mounted for good Wifi performance. Failure to install this will lead to connectivity issues

<img width="292" height="312" alt="image" src="https://github.com/user-attachments/assets/078b4c52-9de2-4290-9cba-8106e7984277" />

## Installing the software
Follow the [quickstart guide](https://github.com/dalathegreat/Battery-Emulator?tab=readme-ov-file#how-to-install-the-software-) to install the Battery-Emulator software onto the board for the initial setup

## Interfaces
The board comes with 2 CAN channels. One is labelled CAN-A , and the other one is CAN-B

<img width="193" height="249" alt="image" src="https://github.com/user-attachments/assets/00c63c75-1a98-475b-9464-976c271ffacc" />

The interfaces correspond to the following options in the Battery-Emulator software

- CAN-A -> **CAN MCP 2515 Add-on**
   - CANLA (CAN-LOW)
   - CANHA (CAN-HIGH)
- CAN-B -> **Native CAN**
   - CANLB (CAN-LOW)
   - CANHB (CAN-HIGH)

Example configuration, Nissan LEAF battery connected to CAN-B , and a Deye inverter connected to CAN-A

<img width="499" height="352" alt="image" src="https://github.com/user-attachments/assets/9158a529-4cc7-480c-bcbd-2570feb9b425" />

## Over the air (OTA) software updates
When updating this board [OTA](https://github.com/dalathegreat/Battery-Emulator/wiki/OTA-Update), be sure to select the software marked for this board. The files will be marked like this, signaling that this is **T-2CAN** hardware

`BE_vX.Y.Z_LilygoT-2CAN.ota.bin`

