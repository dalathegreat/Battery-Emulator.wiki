> [!CAUTION]
> Working with high voltage is dangerous. Always follow local laws and regulations regarding high voltage work. If you are unsure about the rules in your country, consult a licensed electrician for more information.

## Compatible Sofar inverters
* HYD 5KTL
* HYD 6KTL
* HYD 8KTL
* HYD 10KTL
* HYD 15KTL
* HYD 20KTL

The inverters normally use PYLON_CAN, but you can also use the new [SOFAR_CAN](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-Sofar#sofar-can) if you have multiple batteries

## Communication wiring
The Sofar inverter works via CAN. The LilyGo board can have both a CAN battery and a CAN inverter connected on the same pins. When the board is used with two CAN devices at the same time that have termination resistors in all ends, the terminating resistor needs to be removed from the board. Please measure CAN termination if you have issues. This is explained in [CAN-troubleshooting](https://github.com/dalathegreat/Battery-Emulator/wiki#can-wiring-troubleshooting)

ℹ️ Always check the termination resistance of the system! That way you know if resistor needs to be removed or not.

ℹ️ Grounding is extremely important. Make sure the battery case is connected to protective earth, and the shield part of the twisted pair CAN is connected to PE also! Failing to do this will result in CAN errors.

## Compiling the software for Sofar inverters
* Set the basics parameters of your battery in USER_SETTINGS.cpp
* In USER_SETTINGS.h uncomment battery type which you’re going to use

* Make sure that the settings in the "USER_SETTINGS.h" file are correct. The line:

`#define PYLON_CAN		 //Enable this line to emulate a "Pylontech battery" over CAN bus`

Needs to be uncommented for the software to emulate the Pylon protocol over CAN. 

> [!IMPORTANT]  
> The Pylon protocol is very versatile. By default we emulate a 4x96V Force H2 battery. Not all inverters like this setup, so please adjust the configuration if needed. Pylon options are located in the file `/Battery-Emulator/Software/src/inverter/PYLON-CAN.cpp`

Note also that Sofar inverters need to have some special flags set in the PYLON-CAN.cpp file. Uncomment both #define SEND_1 and #define INVERT_LOW_HIGH_BYTES and #define SET_30K_OFFSET

![image](https://github.com/dalathegreat/Battery-Emulator/assets/26695010/d62e2b82-de76-44dc-805d-167e61d4f6ae)


Next step is then to select the battery that you intend to use, for instance if you use LEAF battery, make sure the following line is uncommented:

`#define BATTERY_TYPE_LEAF         // See NISSAN-LEAF-BATTERY.h for more LEAF battery settings`

After setting this up, flash the board!

## Inverter Wiring
Connect HV cables to battery terminals using OEM connectors. Highly advised to add ~32A DC fuse between.
![bild](https://github.com/dalathegreat/Battery-Emulator/assets/26695010/b61a8d96-45d5-4652-8091-a850a6b734d4)

Connect CAN H and CAN L from Lilygo to socket no.8.
CAN-H  -  PIN 7
CAN-L  -  PIN 8
![bild](https://github.com/dalathegreat/Battery-Emulator/assets/26695010/b66669e6-5180-49df-ae7c-eb27ab23d479)

## Inverter Configuration
In "Advanced Settings/Battery Parameters" choose `Pylontech` as battery type and set `01` as battery address (00 is default), save your settings. Check all fuses and everything else twice, then turn on Lilygo, and voila!

## Sofar CAN
This inverter can also use the dedicated SOFAR_CAN protocol. The bonus of this protocol, is that it supports multiple batteries, using separate IDs for each battery. 

## Inverter Configuration
In "Advanced Settings/Battery Parameters" choose `Sofar` as battery type and set address accordingly to address set in Battery Emulator.
To run two separate batteries on two different DC terminals first you have to enable BAT 1 and BAT 2 in Input channel setting. Then, when setting parameters for each batteries use two different address for BAT 1 and BAT 2. 

<img width="545" height="81" alt="image" src="https://github.com/user-attachments/assets/c57936a5-1d89-43b0-a9a9-58acdb10ebb2" />

<img width="496" height="449" alt="image" src="https://github.com/user-attachments/assets/76cb7876-13ec-4c03-8c3b-c48c338f7a1c" />

See the attached .zip file for more info on this protocol
[SofarDocuments.zip](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/files/13260240/SofarDocuments.zip)
