Welcome to the BYD-Battery-Emulator-For-Gen24 wiki!

## Where do I get the LilyGo ESP32 hardware?
|  Product |  Product Link |
| :--------: | :---------: |
| T-CAN485 |  [AliExpress](https://pt.aliexpress.com/item/1005003624034092.html)   |

## Supported inverters list
The following inverters have support:
* Fronius Primo Gen24 Plus ✅
* Fronius Symo Gen24 Plus ✅ 
* Sungrow SH5.0/6.0/8.0/10RT ⚠️ (Experimental CAN support in feature branch)
* Sungrow SH3.0/3.6/4.0/5.0/6.0RS ⚠️ (Experimental CAN support in feature branch)

## Supported batteries list
The following batteries have support:
* [Nissan LEAF 24kWh](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Nissan-LEAF-battery) ✅
* [Nissan LEAF 30kWh](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Nissan-LEAF-battery) ✅
* [Nissan LEAF 40kWh](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Nissan-LEAF-battery) ⚠️ (not tested yet but should work)
* [Nissan LEAF 62kWh](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Nissan-LEAF-battery) ⚠️ (not tested yet but should work)
* [Nissan e-NV200 24kWH](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Nissan-LEAF-battery) ⚠️ (not tested yet but should work)
* [Nissan e-NV200 40kWH](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki/Nissan-LEAF-battery) ⚠️ (not tested yet but should work)
* Tesla Model 3 (all sizes) ⚠️ (Experimental support)
* Renault Zoe 22kWh ⚠️ (Experimental support in feature branch) 
* Renault Zoe 41kWh ⚠️ (Experimental support in feature branch)
* Renault Kangoo 22 kWh ⚠️ (Experimental support in feature branch)
* Renault Kangoo 33 kWh ⚠️ (Experimental support in feature branch)

## Status LED
The board has a built in LED that is used to signal current status. With this feature, it is easy to at a glance catch what info the board is getting. It will show the current colors:
* Pulses 🟢 if all is well and BMS is active
* Solid 🟡 if corrupted CAN messages have been detected (you should then look into shielding wires better)
* Solid 🔴 if BMS goes into a fault state

## FAQ: Nissan LEAF battery
Here are some frequently asked questions and good info on the LEAF batteries
* Remember to seat the service disconnect switch. Without this fitted, the battery will not output any voltage when contactors are closed.
* If you are using the 2011-2012 24kWh battery, you can enable INTERLOCK_REQUIRED in the software for extra safety.
* The default %-limits for battery charging (80%) and discharging (20%) is excellent for maximizing battery life. 
* Do not set the battery MAXPERCENTAGE over 93.0% , the LEAF BMS sometimes treats this percentage as an absolute max under some conditions
* On a similar note, it is not recommended to set MINPERCENTAGE under 10.0%, the LEAF BMS sometimes treats the battery as absolutely empty at this percentage level.

## Part numbers for Nissan LEAF batteries
Incase your battery is missing some wires/disconnect switches, here are the OEM part numbers and purchase links. Do note that it might be cheaper to source from your local scrapyard!
|  Product |  Purchase Link |
| :--------: | :---------: |
| Service disconnect switch (2011-2012) 2971C13NA0B |  [Ebay](https://www.ebay.com/sch/i.html?_from=R40&_nkw=2971C13NA0B&_sacat=0)   |
| Service disconnect switch (2013-2023) 297C1-3NF0A |  [Ebay](https://www.ebay.com/sch/i.html?_from=R40&_nkw=297C1-3NF0A&_sacat=0)   |
| 22pin battery connector (2011-2012) Yazaki 7283-8750-30 |  [AliExpress](https://nl.aliexpress.com/item/1005003344398420.html)   |
| 36pin battery connector (2013-2023) Yazaki 7287-1065-30 |  [AliExpress](https://nl.aliexpress.com/item/1005004180391674.html)   |
| High voltage connector 80kW 297A6-5SH1A |  [Ebay](https://www.ebay.com/sch/i.html?_from=R40&_nkw=297A65SH1A&_sacat=0)   |

## Alternative HV connectors 
Original part number for nissan leaf battery is 297A65SH1A but a cheaper alternative for battery HV connector can be found in scrapyards. Renault Zoe or Kangoo Batteries use the same connector as Leaf battery. 297A22581R is the part numbers for both car.

## FAQ: Renault Zoe Battery
Renault Zoe support is still being developed.

## Part numbers for Renault Zoe batteries
|  Product |  Purchase Link |
| :--------: | :---------: |
| Battery communication connector, Yazaki 7282-8854-30 |  [AliExpress](https://de.aliexpress.com/item/4000174903780.html)   |
| High voltage connector 80kW 297A6-5SH1A OR 297A22581R |  [Ebay](https://www.ebay.com/sch/i.html?_from=R40&_nkw=297A65SH1A&_sacat=0)   |
