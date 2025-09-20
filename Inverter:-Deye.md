> [!CAUTION]
> Working with high voltage is dangerous. Always follow local laws and regulations regarding high voltage work. If you are unsure about the rules in your country, consult a licensed electrician for more information.

## Compatible Deye inverters
* Deye SUN 5-25K-SG01HP3-EU-AM2 ✅ 
* Deye SUN 29.9-50K SG01HP3-EU-BM3 ✅
* Deye SUN 8/10/12/15K-SG01HP2-US-AM2 ✅️ 

> [!WARNING]
> Sol-Ark manufacturer has turned on location validation in recent firmwares. This in turn disabled the inverters if they are used in the UK, US, Canada and Pakistan. Be careful with connecting your Deye inverter to the internet!

Picture of remotely disabled unit in the US:

![image](https://github.com/user-attachments/assets/8f350790-5f0e-4a90-bc0f-7f1fc40a01b8)

## Communication wiring
The Deye inverter works via CAN. The LilyGo board can have both a CAN battery and a CAN inverter connected on the same pins. When the board is used with two CAN devices at the same time that have termination resistors in all ends, the terminating resistor needs to be removed from the board. Please measure CAN termination if you have issues. This is explained in [CAN-troubleshooting](https://github.com/dalathegreat/Battery-Emulator/wiki#can-wiring-troubleshooting)

ℹ️ Always check the termination resistance of the system! That way you know if resistor needs to be removed or not.

ℹ️ Grounding is extremely important. Make sure the battery case is connected to protective earth, and the shield part of the twisted pair CAN is connected to PE also! Failing to do this will result in CAN errors.

## Compiling the software for Deye inverters
Make sure that the settings in the "USER_SETTINGS.h" file are correct. The line:

`#define BYD_CAN_DEYE       //Enable this line to emulate a "BYD Battery-Box Premium HVS" over CAN Bus, with Deye specific fixes`

Needs to be uncommented for the software to emulate the BYD protocol over CAN. Next step is then to select the battery that you intend to use, for instance if you use LEAF battery, make sure the following line is uncommented:

`#define BATTERY_TYPE_LEAF         // See NISSAN-LEAF-BATTERY.h for more LEAF battery settings`

After setting this up, flash the board!

## Connecting the low voltage wiring

* Use the BMS1 (or BMS2) port on the Deye
    * Pin 4 CAN-H , and Pin 5 CAN-L (See Deye manual for RJ45 pinout)

![bild](https://github.com/dalathegreat/Battery-Emulator/assets/26695010/25502f2c-4df9-4b06-b011-456dd22a63bc)

Set the Deye to Lithium Mode, 01

![bild](https://github.com/dalathegreat/Battery-Emulator/assets/26695010/99f0c18d-4c8b-4e25-9c3a-b7958bf6d3c8)

If you connected everything correctly, you will see data on the display:

![bild](https://github.com/dalathegreat/Battery-Emulator/assets/26695010/a1f7d4a4-dd8d-4107-8e03-bfd86afd8d68)



## Installation examples
![bild](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/26695010/8db4bdcc-679a-4cc8-94b7-669189b3a414)

## Special notes on usage with BMW i3

> [!NOTE]  
> If you intend on using BYD-CAN with the BMW i3, the battery needs to be on a separate CAN bus. The BMW i3 is using the same CAN IDs as BYD do, so if you try to run them both on the same bus the IDs will collide and values get interpreted wrong. There are a few ways to solve this:

* You can [add an isolated MCP2515 CAN channel](https://github.com/dalathegreat/Battery-Emulator/wiki/CAN-add%E2%80%90on-(MCP2515))
* You can [add an isolated MCP2518 CANFD channel, and run it in classic CAN mode](https://github.com/dalathegreat/Battery-Emulator/wiki/CAN%E2%80%90FD-add%E2%80%90on-(MCP2518FD))
* You can use the [Stark CMR](https://github.com/dalathegreat/Battery-Emulator/wiki/Hardware:-Stark-CMR) board

## Troubleshooting

- If you see F58 BMS_COMMUNICATION_FAULT, make sure the Max Discharge Speed is not set too high, this will make the Deye fault (For instance having it set to 150.0A will crash it)
- If you see F52 DC_VoltHigh_Fault, make sure that both power switches on the inverters are ON. One switch which apparently is only for PV panels - the one that you turn 90 degrees AND another one which is a push button that is ONLY for battery side

