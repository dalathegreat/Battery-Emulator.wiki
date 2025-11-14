## Hardware basics
The LilyGo T-2CAN is a dual CAN board, excellent for integrations that require separate CAN controllers. It is very easy to use this board on multi-CAN systems compared to the LilyGo T‐CAN485. The CAN interfaces are both galvanically isolated, making it safe to use with inverters such as Solax.

> [!NOTE]
> This board does not support Modbus/RS485 or CAN FD natively, although both can be [added on](#add-ons).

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

## Over the air (OTA) software updates
When updating this board [OTA](https://github.com/dalathegreat/Battery-Emulator/wiki/OTA-Update), be sure to select the software marked for this board. The files will be marked like this, signaling that this is **T-2CAN** hardware

`BE_vX.Y.Z_LilygoT-2CAN.ota.bin`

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

## <a name="add-ons"></a>Add-ons

The T-2CAN has two SH-1.0mm connectors with two GPIOs each, and unpopulated solder pads for power and 21 more GPIOs. This allows you to add some modules without soldering, and even more by making connections to the solder pads underneath.

> [!NOTE]
> The onboard 3.3V regulator (RT9080) is only rated for 600mA output, which does not leave much spare for add-ons (the ESP32S3 requires 500mA minimum). The 5V rail has much more capacity (3A), so if you need significant amounts of current at 3.3V you will need an additional regulator or external power.

### Modbus/RS485 (solderless)

You can connect a 4-pin auto-direction 3.3V-supply TTL-RS485 module to the T-2CAN via the first SH-1.0mm connector. LilyGo sell a [pre-made SH-1.0mm to Dupont cable](https://lilygo.cc/products/dupont-cable). The modules are readily available on Aliexpress:

<img width="300" alt="image" src="https://github.com/user-attachments/assets/acc52eea-165e-44f4-a88c-bf2dc9f02262" /> 
<img width="300" alt="image" src="https://github.com/user-attachments/assets/079effb4-5350-4c1c-b9c3-ba6c6e7f9472" />

The connections should be made like this (the colours match the LilyGo cable):

<img width="400" alt="image" src="https://github.com/user-attachments/assets/ca1f9619-5ea8-40ca-811f-482ca10adf04" />

RS485 needs a 120 ohm termination resistor at each end of the bus, for best performance. This may need manually enabling on your RS485 module. For example, the blue modules have empty 'R13' pads which need a solder blob bridging them to enable the 120 ohm termination:

<img width="400" alt="image" src="https://github.com/user-attachments/assets/844864f9-7cad-4d89-866b-1a3914c19304" />

The TX/RX pins are also used by the bootloader when the ESP32 starts up, which sends a brief chunk of debugging information onto the bus at 115200. This will hopefully be ignored by attached RS485 devices - if there are problems, it may be possible to burn an efuse on the ESP32S3 to disable this.

### Expansion header

The underside of the board has pads for a 26-pin 2.54mm-pitch pin header.

<img width="700" alt="image" src="https://github.com/user-attachments/assets/e87858f4-35e8-49cf-a5b9-e9caa77a90aa" />

You can either solder directly to the pads, or attach a 2x13P header and use Duponts.

<img width="273" height="273" alt="image" src="https://github.com/user-attachments/assets/408438e3-619c-4f66-a81d-7837b74e491a" /> <img width="272" height="273" alt="image" src="https://github.com/user-attachments/assets/c4980eea-2914-458e-8fb6-0e3ef3fc1c68" /> <img width="300" alt="image" src="https://github.com/user-attachments/assets/ed94ef69-827d-44ac-adfb-21ad8d0c3d2f" />

#### MCP2518 CAN FD module

<img width="500" alt="MCP2518 module" src="https://github.com/user-attachments/assets/cf47b052-fde3-4c14-85a5-cc3d532e9ccb" />

A MCP2518 CAN FD module can be connected to the green pins on the diagram above. This can be attached with a 2x5 Dupont connector to the top section of the pin headers (you can make up your own cable with a 2x6 Dupont at the other end for the module). This provides a third non-isolated interface capable of CAN FD (required by some batteries), in addition to the existing two isolated ones.

#### LED

You can attach a WS2812B LED to the board, connecting to IO35, 5V and GND. It may be easiest to solder this directly to the board using thin jumper wires. It is preferable to use the 5V rather than 3.3V supply as it has more spare capacity.

#### Contactors

The contactor outputs provide a 3.3V logic signal, which is insufficient to drive a contactor directly. You can drive relays via a transistor or optoisolator buffer, or use solid state relays (SSRs) which turn on fully at 3V (the voltage may sag below 3.3V).
