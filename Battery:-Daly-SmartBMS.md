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
- [Aliexpress](https://de.aliexpress.com/item/1005002897035148.html)

### Where do I get technical support?
- [Daly Webpage](https://www.dalybms.com/technical-support-2/)

## Setting up the BMS
tbd

## Setting up the Battery-Emulator integration

> [!IMPORTANT]
> The Daly SmartBMS operated on the RS485 port. Due to this it cannot be connected used at the same time as a Modbus inverter, only CAN inverters are supported.
> If you want to use a Modbus based inverter consider implementing the Daly CAN protocol, which is nearly identical to the RS485 protocol.

## Example integrations
Feel free to add your own pictures here!

