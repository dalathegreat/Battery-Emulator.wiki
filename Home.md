Welcome to the Battery-Emulator wiki!

## Where do I get the LilyGo ESP32 hardware?
|  Product |  Product Link |
| :--------: | :---------: |
| T-CAN485 |  [AliExpress](https://pt.aliexpress.com/item/1005003624034092.html)   |

## Supported inverters list
The following inverters have support:
* [Fronius](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Fronius-inverters) Primo Gen24 Plus ✅
* [Fronius](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Fronius-inverters) Symo Gen24 Plus ✅
* [Fronius](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Fronius-inverters) Symo Hybrid 3.0/4.0/5.0-3-S ✅
* [Sungrow](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Sungrow-inverters) SH5.0/6.0/8.0/10RT ✅
* [Sungrow](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Sungrow-inverters) SH3.0/3.6/4.0/5.0/6.0RS ✅
* GoodWe ET/BT & EH/BH & EHB ✅
* SolaX X1 Hybrid ⚠️ (Experimental CAN* support)
* SolaX X3 Hybrid ⚠️ (Experimental CAN* support)
* Solis RHI-3P(5-10)K-HVES-5G ⚠️ (Experimental CAN* support)
* SMA Sunny Boy Storage 3.7 / 5.0 / 6.0 ⚠️ (Untested, works with HVS)
* SMA Sunny Tripower Smart 5.0-10.0 SE ⚠️ (Untested, works with HVS / HVM)
* VIESSMANN Hybrid Inverter 5.0/6.5/8.0/10.0 A-3 ⚠️ (Untested, works with HVS / HVM)
* Ingecon 3TL M / 4.5TL M / 6TL M ⚠️ (Untested, works with HVS / HVM)
* Deye SUN-(5-20)K-SG01HP3-EU-AM2 ⚠️ (Untested, works with HVS / HVM)
* KACO Blueplanet hybrid 6.0- 10.0 TL3 ⚠️ (Untested, works with HVS / HVM)
* GE GEH5.0/8.6/10-1U-10 ⚠️ (Untested, works with HVS / HVM)
* Canadian Solar CSI-TE & CSI-HE & CSI-BHE Series ⚠️ (Untested, works with HVS / HVM)
* [FoxESS H1/H3](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/FoxESS-H1---H3) ⚠️⁉️ Not compatible with single CAN board. Needs double CAN to avoid having EV pack on same CAN channel.
* [Huawei Sun2000](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Huawei-SUN2000-inverters) ⚠️ (Integration started 08/23)


*When using CAN inverter, remove the terminating resistor from the LilyGo board.[ See this image for instructions:](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/blob/main/Images/RemoveThisWhenUsingCANinverter.png)

## Supported batteries list
The following batteries have support:
* [Nissan LEAF 24kWh](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Nissan-LEAF-battery) ✅
* [Nissan LEAF 30kWh](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Nissan-LEAF-battery) ✅
* [Nissan LEAF 40kWh](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Nissan-LEAF-battery) ✅
* [Nissan LEAF 62kWh](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Nissan-LEAF-battery) ✅
* [Nissan e-NV200 24kWH](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Nissan-LEAF-battery) ⚠️ (not tested yet but should work)
* [Nissan e-NV200 40kWH](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Nissan-LEAF-battery) ⚠️ (not tested yet but should work)
* [Tesla Model 3 (all sizes)](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Tesla-Model-3-battery) ⚠️ (Almost stable)
* [BMW i3 (all sizes)](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/BMW-i3-battery) ⚠️ (Should work as soon as pinout for plugs is added to wiki)
* [Renault Zoe 22kWh](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Renault-Zoe-Kangoo-battery) ⚠️ (Experimental support) 
* [Renault Zoe 41kWh](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Renault-Zoe-Kangoo-battery) ⚠️ (Experimental support)
* [Renault Kangoo 22kWh](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Renault-Zoe-Kangoo-battery) ⚠️ (Experimental support)
* [Renault Kangoo 33kWh](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Renault-Zoe-Kangoo-battery) ⚠️ (Experimental support)
* [Mitsubishi i-Miev / Citroen C-Zero / Peugeot Ion](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/i%E2%80%90Miev-CZero-Ion-battery) ⚠️ (Experimental support for BMU equipped packs)
* [Hyundai Kona 64kWh](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Kia-Niro---Hyundai-Kona-64kWh-battery) ⚠️ (Requires significant effort)
* [Kia e-Niro 64kWh](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Kia-Niro---Hyundai-Kona-64kWh-battery) ⚠️ (Requires significant effort)
* [CHAdeMO vehicles](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Chademo-vehicle) ⚠️ (Experimental support for emergencies)

## How do I configure the software for my inverter?
All the changes to the software are done in the `Software.ino` file, located in the Software folder. At the top of this file, you can select which battery and which inverter protocol should be in use. If you are unsure which protocol you need, check the specific page for the inverter you are using linked here in the Wiki.

## Status LED
The board has a built in LED that is used to signal current status. With this feature, it is easy to at a glance catch what info the board is getting. It will show the current colors:
* Pulses 🟢 if all is well and BMS is active
* Pulses 🔵 if CAN wires are disconnected, wrong polarity, or incorrect terminating resistor setup. Check wiring!
* Pulses 🟡 if battery has entered a warning state
* Solid 🔴 if battery goes into a fault state

## Alternative hardware
There is also an excellent Raspberry Pi integration available here: https://gitlab.com/pelle8/gen24 This version focues more on powerusers, that want to experiment more than the LilyGo "Set and forget" solution does. Say you want to integrate charging only during certain hours, spotpricing etc., then the Raspberry Pi solution made by Per Carlen is the way to go! You can also use both hardware at the same time, use LilyGo for the control, and use Raspberry for additional statistic-gathering!