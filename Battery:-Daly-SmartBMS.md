> [!CAUTION]
> Working with high voltage is dangerous. Always follow local laws and regulations regarding high voltage work. If you are unsure about the rules in your country, consult a licensed electrician for more information.

## Read this first

Preface, the entire Battery-Emulator project sets out to achieve safe re-use of EV batteries. By building your own battery, you will be taking larger risks. Cell balancing wire taps, shunts, busbar connections, BMS integration, temperature monitoring, fuses, contactors, interlocks, etc. all will have to be implemented by yourself instead of using a pre-made product. As with all things custom, there are higher risks of human error. Take extra precaution when working on a custom DIY battery, you have been warned.

> [!CAUTION]
> If you are unsure of your technical knowhow, avoid building a battery from scratch

## Custom DIY battery with Daly SmartBMS
The Daly SmartBMS is a series of 4S to 24S battery management systems allowing to build 12V to 100V DIY batteries.
It comes with CAN and RS485 communication. For battery emulator integration the RS485 communication was chosen. This allows to use CAN for emulating the pylon LV protocol and talking to many 48V solar inverters (Victron, Deye, GoodWe, ...)

### Where do I get the hardware?
- [Aliexpress](https://de.aliexpress.com/item/1005002897035148.html), make sure to buy the "smart" version (i.e. it has RS485)

### Where do I get technical support?
- [Daly Webpage](https://www.dalybms.com/technical-support-2/)

## Battery Emulator Configuration
- Configure the battery emulator to use the `#define DALY_BMS` option
- Set the daly bms [custom configuration variables](https://github.com/dalathegreat/Battery-Emulator/blob/main/Software/src/battery/DALY-BMS.h#L5-L9)
- The Daly BMS does not communicate maximum charging voltages or currents. We calculate our own based on SoC and preconfigured maximums. Make sure to [configure the min/max voltage/currents in the user settings](https://github.com/dalathegreat/Battery-Emulator/blob/main/Software/USER_SETTINGS.h#L147-L155)

## Software configuration
For this battery type, use the option called "DALY RS485" under the "Battery Protocol" setting. Also make sure to configure the interface to RS485.

<img width="663" height="269" alt="image" src="https://github.com/user-attachments/assets/fa4a3bea-6420-445b-a0a9-2a1cb55dd81c" />

Lastly, configure the design voltages and max allowed cell voltages to suit the chemistry you are using.

## Hardware Setup
Wire the BMS according to the [official wiring guide](https://www.dalybms.com/16s-bms-wiring-tutorial/):
![image](https://github.com/user-attachments/assets/96b988e8-1b78-499c-b603-c0ad4bd045d1)

Do not forget to check the balance cable voltages before connecting them to the BMS!

You can configure the integrated BMS safety levels (min, max volts, temperatures etc.) using the "Smart BMS" App or the Desktop program:

Connect Battery Emulator to the RS485 connector of the BMS. If your DALY BMS does not have the CAN/RS485 port you probably have a cheaper non-smart BMS. The battery emulator integration currently only works with the "SmartBMS" variant.
![photo_2025-02-14_18-21-28](https://github.com/user-attachments/assets/8dc3d68d-1c81-4e42-9916-37ad2a978014)

Make sure the RS485 connection works by inspecting the values displayed on the battery emulator webinterface
![photo_2025-02-14_18-21-15](https://github.com/user-attachments/assets/4a6f1fd8-f54d-4973-b89b-ee6a67e7fa29)

Next connect your inverter to the CAN side of the LilyGo board. Best not to connect power cables just yet, but first ensure communication works fine.
![signal-2025-02-12-201651_002](https://github.com/user-attachments/assets/17661b2f-026b-47b4-9799-c9d3317667b7)

Lastly you may connect power and test actual charging and discharging.
![photo_2025-02-12_22-53-35](https://github.com/user-attachments/assets/1c46a3c5-5757-4d15-be56-42747d4b4be1)


## Example integrations

#### Used Renault Twizy cells + 60A Daly BMS by @M4GNV5
![photo_2025-03-03_09-42-26](https://github.com/user-attachments/assets/7918c76f-c953-4b05-b20b-021848db2b9c)
![photo_2025-03-03_09-42-25](https://github.com/user-attachments/assets/b60a753e-54a3-4f4b-b36a-a8add1ab1165)





