> [!CAUTION]
> Working with high voltage is dangerous. Always follow local laws and regulations regarding high voltage work. If you are unsure about the rules in your country, consult a licensed electrician for more information.

# Welcome to the Battery-Emulator wiki!

## Where do I get the hardware needed?
There are many hardware kits that can run the Battery-Emulator software. The cheapest and most common board is the LilyGo T-CAN485. For those that need more reliable hardware, here are some alternatives:

|  Product |  Product Link | Notes |
| :--------: | :---------: | :---------: |
| LilyGo T-CAN485 |  [AliExpress](https://www.aliexpress.com/item/1005003624034092.html)   | Cheap!
| Stark CMR Module | [Wiki page](https://github.com/dalathegreat/Battery-Emulator/wiki/Hardware:-Stark-CMR) | Professional HW, CE certified, Massive I/O
| ESP32 Devkit V1 | [Wiki page](https://github.com/dalathegreat/Battery-Emulator/wiki/Hardware:-ESP32-DevKit-V1) | For expert tinkerers
| 3LB | Coming soon | Open source triple-CAN

> [!NOTE]  
> There is no way to purchase a pre-programmed device. This is a hobbyist open source project. You will be responsible for loading the software and setting it up correctly for your components. There is however a [support Discord group](https://www.patreon.com/dala) available.

## Supported inverters list
The following solar inverters have support. Remember to double check that the voltage range of your inverter matches the battery you intend to use.

|  Vendor |  Product Name | phases | Supported | Notes | Battery voltage |
| :--------: | :---------: | :---------: | :---------: | :---------: | :---------: |
| [Afore](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-Afore)  | [Afore AF17K-THA 230V](https://www.aforenergy.com/product/three-phase-hybrid-storage-inverter-3-17-kw-delta-voltage-series/) | 3 | ✅ | Testing ongoing :zap: , good option for Norway | 150–800V
| Canadian Solar | CSI-TE & CSI-HE & CSI-BHE Series | | ⚠️ | Untested, works with HVS / HVM
| [Deye](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-Deye) | [SUN-(5-20)K-SG01HP3-EU-AM2](https://www.deyeinverter.com/product/hybrid-inverter-1/sun5-6-8-10-12-15-20ksg01hp3euam2-520kw-three-phase-2-mppt-hybrid-inverter-high-voltage-battery.html) | 3 |✅||
| [Deye](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-Deye) | [SUN-(29.9-50)K-SG01HP3-EU-BM3](https://www.deyeinverter.com/product/hybrid-inverter-1/sun29-9-30-35-40-50ksg01hp3eubm3-4-29-950kw-three-phase-2-3-4-mppt-hybrid-inverter-hv-battery-supported-339.html) | 3 | ✅ |Both BYD_CAN and PYLON_CAN work|
| [Ferroamp](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-Ferroamp) | [EnergyHub](https://ferroamp.com/en/products/energyhub/) | 3 |✅||174-432V
| [FoxESS H1](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-FoxESS-H1-H3) | [FoxESS H1](https://www.fox-ess.com/1-phase/) | 1 | ✅ | Cannot co-exist on EV battery CAN channel. Needs its own CAN channel!
| [FoxESS H3](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-FoxESS-H1-H3) | [FoxESS H3](https://www.fox-ess.com/3-phase/) | 3 | ✅ | Cannot co-exist on EV battery CAN channel. Needs its own CAN channel!
| [Fronius](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-Fronius) | [Primo Gen24 Plus](https://www.fronius.com/en-gb/uk/solar-energy/installers-partners/products-solutions/residential-energy-solutions/gen24plus-inverter-with-flexible-backup-power) | 1 ||✅||150-455V
| [Fronius](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-Fronius) | [Symo Gen24 Plus](https://www.fronius.com/en-gb/uk/solar-energy/installers-partners/products-solutions/residential-energy-solutions/gen24plus-inverter-with-flexible-backup-power) | 3 |✅||150-455V
| [Fronius](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-Fronius) | Symo Hybrid 3.0/4.0/5.0-3-S |  |✅||150-455V
| GE | GEH5.0/8.6/10-1U-10 | | | ⚠️ | Untested, works with HVS / HVM
| [GoodWe](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-Goodwe) | [ET hybrid solar](https://en.goodwe.com/et-plus-series-three-phase-hybrid-solar-inverter) | 3 |✅||
| [GoodWe](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-Goodwe) | [BT AC battery inverter](https://en.goodwe.com/bt-series-three-phase-ac-coupled-retrofit-solar-inverter) | 3 |✅||
| [GoodWe](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-Goodwe) | [EH hybrid solar](https://en.goodwe.com/eh-series-single-phase-hybrid-solar-inverter) | 1 |✅||
| [GoodWe](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-Goodwe) | [BH AC battery inverter](https://en.goodwe.com/bh-series-single-phase-ac-coupled-retrofit-solar-inverter) | 1 |✅||
| [GoodWe](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-Goodwe) | [EHB hybrid inverter, South Africa only)](https://en.goodwe.com/ehb-series-single-phase-hybrid-solar-inverter) | 1 |✅||
| [Growatt HV](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-Growatt-HV) | N/A | | ⚠️ :zap: | Testing ongoing!
| [Growatt LV](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-Growatt-LV) | N/A | | ⚠️ :zap: | Testing ongoing!
| [Huawei](https://github.com/dalathegreat/Battery-Emulator/wiki/Huawei-SUN2000-inverters) | SUN2000 | | ❌ Requires DC/DC converter, NOT supported
| [Ingeteam](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-Ingeteam) | [STORAGE 1Play TL M (3-6 kW)](https://www.ingeteam.com/us/en-us/sectors/energy-storage/p15_57_42/storage-1play-tlm.aspx) | 1 |✅||
| KACO | [Blueplanet hybrid 6.0- 10.0 TL3](https://kaco-newenergy.com/products/blueplanet-hybrid-100-tl3) | 3 | ⚠️ | Untested, works with HVS / HVM
| [Kostal Plenticore](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-Kostal) | N/A | | :zap: | Testing ongoing!| 120-650V
| [Schneider](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-Schneider) | XW PRO | | ⚠️ :zap: | Testing ongoing! | 48V
| [SMA Sunny Boy Storage](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-SMA-Sunny-Boy-Storage) | [2.5 / 3.7 / 5.0 / 6.0](https://www.sma.de/en/products/battery-inverters/sunny-boy-storage-37-50-60) | | ✅
| [SMA Sunny Island](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-SMA-Sunny-Island) | 4.4M / 6.0H / 8.0H | | ⚠️ :zap: | Testing ongoing! | 48V
| [SMA Sunny Tripower](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-SMA-Sunny-Tripower-Smart-Energy) | [Smart 5.0-10.0 SE](https://www.sma.de/en/products/hybrid-inverters/sunny-tripower-smart-energy) | 3  | ✅ | | 150-600V | 
| [Sofar](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-Sofar) | [5K...20KTL-3PH](https://sofarsolar.eu/products/hyd-5k20ktl-3ph/) | 3 | ✅
| [SolaX](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-Solax) |[X1 Hybrid](https://uk.solaxpower.com/x1-hybrid-g4/) | 1 |✅| Cannot co-exist on EV battery CAN channel. Needs its own CAN channel! | 80-480V |
| [SolaX](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-Solax) |[X3 Hybrid](https://uk.solaxpower.com/products/x3-hybrid-g4/) | 3 |✅| Cannot co-exist on EV battery CAN channel. Needs its own CAN channel!
| [Solis](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-Solis) | [RHI-3P(5-10)K-HVES-5G](https://www.solisinverters.com/uk/rhi_3pinverter1/29118.html) | 3 | ✅ / S6-EH1P10K-H-US-APST 
| [Solis](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-Solis) | [RHI-3P(5-10)K-HVES-5G](https://www.solisinverters.com/uk/rhi_3pinverter1/29118.html) | 3 | ✅ / S6-EH3P-(5-10.0K)-H-EU 
| [Sungrow](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-Sungrow) | [SH5.0/6.0/8.0/10RT](https://en.sungrowpower.com/productDetail/905/mv-power-converter-hybrid-inverter-sh5-0-6-0-8-0-10rt) | 3 |✅| Some AU models not supported|150-600V
| [Sungrow](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-Sungrow) | [SH3.0/3.6/4.0/5.0/6.0RS](https://en.sungrowpower.com/productDetail/2444/mv-power-converter-hybrid-inverter-sh3-0-3-6-4-0-5-0-6-0rs) | 1 |✅| Some AU models not supported|80-460V
| VIESSMANN | Hybrid Inverter 5.0/6.5/8.0/10.0 A-3 | | ⚠️ | Untested, works with HVS / HVM

## Supported batteries list

Be sure to checkout the [installation guidelines](https://github.com/dalathegreat/Battery-Emulator/wiki/Installation-guidelines) section for how to install your battery. Amount of stars :star: signal how mature and stable the integration is.

- :star: Works, but many values estimated or functionality missing. Expect manual tweaking to keep battery operational
- :star::star: Integration has minor known issues or missing features. Manual interventions sometimes required.
- :star::star::star: Very well supported battery. Longterm stability confirmed without user interaction. Many success stories from users.

|  (Car) Manufacturer |  Product Name | # kWh | Supported | Voltage range | Notes |
| :--------: | :---------: | :---------: | :---------: |:---------: | :---------: |
| BMW | [BMW i3 (all sizes)](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-BMW-i3) | All | ✅ ( :star::star::star: )  | 270-400V
| BMW |  [iX & i4-7 Platform](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-BMW-iX,-i4%E2%80%90i7-(Gen5-platform)) |68 / 80.7| ✅ ( :star::star: ) | 270-464V | Manual contactor control
| BMW |  [PHEV (330e/530e etc)](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-BMW-PHEV-(Gen-3&4-platform)) |12 / 24| ⚠️ Testing ongoing (CAN logs wanted!) | 270-400V | Manual contactor control
| BYD | [BYD Atto 3 / Yuan Plus](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-BYD-Atto-3-%E2%80%90-Yuan-Plus) | All | ✅ ( :star::star: ) | 380-440V
| Chevrolet | [Bolt](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Ampera%E2%80%90e-64-kWh) | 64 | ⚠️ Testing ongoing | 
| Citroen | [C-Zero](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-i%E2%80%90Miev-CZero-Ion) | ? | ✅ ( :star: ) | 310-370V
| Citroen | [ë-C4 2020+ (Stellantis eCMP)](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Stellantis-eCMP-(Citroen,-DS,-Open,-Peugeot)) | ? | ⚠️ integration started | 320-450V
| Hyundai |  [E‐GMP platform](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Hyundai-E%E2%80%90GMP-platform-(58.2-%E2%80%90-77.4-kWh)) |58.2/72.6/77.4| ⚠️ (Integration ongoing!) | 430-806V | SoC not updating, contactors not closing 
| Hyundai | [Kona 39/64kWh](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Kia-Niro---Hyundai-Kona-64-kWh) | 39/64 | ✅ ( :star::star::star: )  | 230-410V*
| Hyundai | [Kona Hybrid](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Kia-Niro-Hybrid) | 2 | ⚠️ Testing ongoing | 
| Hyundai | [Santa Fe PHEV](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Hyundai-Santa-Fe-PHEV) | 14 | ✅ ( :star::star: )  | 290-400V
| Jaguar | [I-PACE](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Jaguar-I%E2%80%90PACE) | 90 | ⚠️ Testing ongoing | 
| Kia | [e-Niro 39/64kWh](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Kia-Niro---Hyundai-Kona-64-kWh) | 39/64 | ✅ ( :star::star::star: )  | 230-410V*
| Kia | [Niro Hybrid](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Kia-Niro-Hybrid) | 2/9 | ⚠️ Testing ongoing |
| Kia | [EV6](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Kia-EV6) | | ⚠️ Testing ongoing |
| Land Rover | [Land Rover](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Land-Rover) | | ⚠️ Untested base added |
| Mitsubishi | [i-Miev](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-i%E2%80%90Miev-CZero-Ion) | ? | ✅ ( :star: )  | 310-370V
| Nissan | [Ariya](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Nissan-Ariya) | 87/63 | ⚠️ (CAN logs wanted!) | 
| Nissan | [LEAF](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Nissan-LEAF---e%E2%80%90NV200) | 24/30/40/62 | ✅ ( :star::star::star: )  | 300-400V
| Nissan | [e-NV200](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Nissan-LEAF---e%E2%80%90NV200) | 24/40 | ✅ ( :star::star::star: )  | 300-400V
| Opel | [Ampera-e](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Ampera%E2%80%90e-64-kWh) | 64 | ⚠️ Testing ongoing |
| Peugeot | [Ion](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-i%E2%80%90Miev-CZero-Ion) | ? | ✅ ( :star: )  | 310-370V
| Polestar | [2](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Volvo-XC40---Polestar-2) | 78 | ✅ ( :star: )  | 290-450V |
| Renault | [Kangoo](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Renault-Kangoo) | 22 | ⚠️ Testing ongoing | 
| Renault | [Twizy](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Renault-Twizy) | 6.1 | ⚠️ Testing ongoing | 48V
| Renault | [Zoe Gen1](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Renault-Zoe-Gen1) | 22/41 | ✅ ( :star::star::star: )  |  300-400V
| Renault | [Zoe Gen2](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Renault-Zoe-Gen2) | 50 | ✅ ( :star::star: )  |  300-400V
| Tesla | [Model 3 & Y (all sizes)](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Tesla-Model-S-3-X-Y) | All | ✅ ( :star: )  | 280-400V
| Tesla |  [Model S & X (2020+)](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Tesla-Model-S-X) | All | ✅ ( :star: )  | 310-460V
| Volkswagen | [MEB Platform](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-MEB) | 48/55/61/82 | ✅ ( :star: )  | 252-450V* | Requires extra precharge circuit
| Volvo | [EX30](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Volvo-EX30)
| Volvo | [XC40](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Volvo-XC40---Polestar-2) | 78 | ✅ ( :star: )  | 290-450V | 

### Other batteries
* [Pylon batteries](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Pylon) ✅
* [DIY HV battery with RJXZS BMS](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-RJXZS-BMS) ✅
* [CHAdeMO vehicles](https://github.com/dalathegreat/Battery-Emulator/wiki/Chademo-vehicle) ⚠️ (Experimental support for emergencies)

## Supported chargers list (optional)
Emergency charging batteries via a generator, supported via the following standalone chargers:
* [Chevrolet Volt Gen1](https://github.com/dalathegreat/Battery-Emulator/wiki/Charger:-Chevrolet-Volt-Gen1)
* [Nissan LEAF 2013-2024 PDM](https://github.com/dalathegreat/Battery-Emulator/wiki/Charger:-Nissan-LEAF-PDM)

## Shunts
* [BMW S-BOX](https://github.com/dalathegreat/Battery-Emulator/wiki/Shunt:BMW-SBOX)

## How do I configure the software for my inverter?
All the changes to the software are done in the `USER_SETTINGS.h` file, located in the Software folder. At the top of this file, you can select which battery and which inverter protocol should be in use. If you are unsure which protocol you need, check the specific page for the inverter you are using linked here in the Wiki.


## How do I make changes to CAN configuration?
For advanced setups where you add CAN channels, you will need to change which channel a component is connected to. This is done in the `USER_SETTINGS.cpp` file.

Example, you want to change which CAN channel the inverter is connected to, since you added an MCP2515 chip. We then change the line `.inverter = CAN_NATIVE,` into the correct interface, `.inverter = CAN_ADDON_MCP2515,`

Example 2, you want to change which interface the battery connects to, since it needs CAN-FD add-on. We then change the line `.battery = CAN_NATIVE,` into the correct interface, `.battery = CANFD_NATIVE,`

## Status LED
The board has a built in LED that is used to signal current status. With this feature, it is easy to at a glance catch what info the board is getting. It will show the current colors:
* Pulses 🟢 if all is well and BMS is active
* Pulses 🔵 if CAN wires are disconnected, wrong polarity, or incorrect terminating resistor setup. Check wiring!
* Pulses 🟡 if battery has entered a warning state
* Solid 🔴 if battery goes into a fault state

## CAN wiring troubleshooting

CAN networks are vulnerable to lightning strikes. [See the dedicated wiki page for this for more info](https://github.com/dalathegreat/Battery-Emulator/wiki/Lightning-strike) :cloud_with_lightning: 

> [!CAUTION]  
> Grounding everything is especially important for certain inverters. If you fail to ground inverter or battery casing to protective earth (PE), there might be a voltage difference between the two components, which can fry the CAN communication chips on the Battery-Emulator. Always connect every component, and the communication shield wire to protective earth before turning the system on!

See this image for grounding: 

![image](https://github.com/dalathegreat/Battery-Emulator/assets/26695010/9e2324ae-c134-4244-88c5-ff3d60aafb6e)

Here is the best way to ensure that there are no paths for spikes in CAN voltage to fry chips on the boards (Important for [Solax](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-Solax) and [Foxess](https://github.com/dalathegreat/Battery-Emulator/wiki/Inverter:-FoxESS-H1-H3-AC1-KH), other inverters are more lenient on what power supply you use)

![image](https://github.com/user-attachments/assets/5aa86774-d227-44f9-b223-3604f2ddb006)

> [!CAUTION]  
> Never connect the signal wire shields in both sides. This creates a ground loop. One side of the shield should be freefloating, like shown in the above pictures.

Every CAN bus must be terminated with a 120 Ohm resistor at each end of the bus. For quick testing, the exact value of the termination resistors is not always critical. Sometimes a single terminator is sufficient. For final installs, proper termination is essential. If you see strange errors, you should check the termination.

> [!IMPORTANT]  
> To save yourself a lot of trouble, always terminate the CAN bus properly.

If you get events like  BATTERY_MISSING or INVERTER_MISSING, you need to check the CAN wiring. Here are some basic tips:
* Make sure all CAN devices are turned ON
* Make sure the polarity of High/Low is correct. High goes to High, Low to Low
* Make sure the terminating resistors are correct. CAN networks should have two 120 Ohm resistors in each end of the network. With everything OFF, you can measure resistance between CAN-H and CAN-L. The result should be 60 Ohm. If it shows 120 Ohm, one resistor is missing at an end. If it shows 40 Ohm, you have too many terminating resistors.
* On the LilyGo, the termination resistor can be removed like shown here:
![RemoveThisWhenUsingCANinverter](https://github.com/dalathegreat/Battery-Emulator/assets/26695010/eecda31b-4ce0-4e96-a696-ee78cef3ada2)
* On the Stark CMR board, the terminating resistor can be turned on/off via the switches on the PCB
![image](https://github.com/user-attachments/assets/daca8587-54e0-4ee7-b600-6a5d58059d77)
* Make sure the cable you are using is a twisted pair cable. This is important for signal quality.
* Make sure the cable you are using is shielded. One side of the shield should be connected to a pin labelled SHIELD (or PE if no dedicated shield exists). This improves signal quality
* Try a different powersupply for the board. Powering it via USB from a computer can cause noise on the signal output. Powerbank or phone charger might have cleaner voltage output. If you see CAN_TX_FAILURE occasionally your powersupply might be noisy

## What about safety? ⚠️ ℹ️
Reusing old often crashed EV packs always comes with risks. The system performs a few safety functions for safer charging and discharging. Apart from this, the data sent to the Inverter is also processed on the inverter side, and depending on which inverter is used a few additional safety checks are performed there. Here is a list of all safety functionalities that are in the system. Note that almost all safety features rely on communication data, so a physical error (damaged cell casings, ruptured/leaking cells, corrosion etc.) wont be detectable via software. For this you need fuses, and periodic visual inspections. 

> [!TIP]
> Be sure to checkout the [installation guidelines](https://github.com/dalathegreat/Battery-Emulator/wiki/Installation-guidelines) section for how to install your battery

> [!CAUTION]
> ***At the end of the day, you alone are responsible for the system.***

Safety features run on inverter side:
- Battery sends max total voltage allowed for charging. Incase this value is reached, inverter stops charging. (For instance 404V)
- Battery sends min total voltage allowed for discharging. Incase this value is reached, inverter stops discharge (For instance 300V)
- Battery sends max cell temperature. Incase this value goes too high, inverter stops charge/discharge (For instance 40*C)
- Battery sends min cell temperature. Incase this value goes too low, inverter stops charge/discharge (For instance -15*C)
- Battery sends max allowed charge in Watts. Incase this goes to 0W, no further charging is possible. (This can happen when battery is full)
- Battery sends max allowed discharge in Watts. Incase this goes to 0W, no further discharge is possible. (This can happen when battery is completely empty)
- Battery sends state of health %. Incase this value drops too low, the inverter will alert the user that it is time to recycle the battery.
- Inverter analyzes insulation resistance of the battery connection. Incase a leakage to ground is detected, the system stops.

Safety features run on Battery-Emulator side:
- If the code enters FAULT state, inverter gets notified, all charging/discharging stops, and contactors are opened ([if they are controlled via GPIO pins](https://github.com/dalathegreat/Battery-Emulator/wiki/Contactor-Control-via-GPIO-pins)).
- If CAN communication is lost between emulator and battery for more than 60s, the code enters FAULT state.
- Minimum cell voltage is sampled, and if one cell goes too low the code enters FAULT state. (For instance <2900mV)
- Maximum cell voltage is sampled, and if one cell goes too high the code enters FAULT state. (For instance >4250mV) 
- Battery state of health % is sampled, if it is below 25% the code stops and informs the user that it is time to recycle the battery.
- BMS fault codes are sampled, if any serious code is set, the code enters FAULT state (For instance LB_Failsafe_Status on Nissan LEAF packs)
- High voltage wiring is unhooked during operation. This will trigger interlock messages, and the code enters FAULT state
- Incase of a high voltage leak to battery casing (Protective earth), the code enters FAULT state (For instance LB_Failsafe_Status on Nissan LEAF packs)

> [!IMPORTANT]  
> Do note that all actual limits are battery/inverter specific, the values here are only used for example purposes. The amount of safeties will vary depending on your choice of battery.

> [!TIP]  
> You can also add an [equipment stop button](https://github.com/dalathegreat/Battery-Emulator/wiki/Equipment-Stop) to the Battery-Emulator, to increase the amount of safety.


## Connectivity
The board has wifi, and supports running a [Webserver that you can connect to for real time values](https://github.com/dalathegreat/Battery-Emulator/wiki/Webserver-guide), [Over The Air updates](https://github.com/dalathegreat/Battery-Emulator/wiki/OTA-Update) (OTA), cellmonitoring, changing settings and more. See the [Webserver](https://github.com/dalathegreat/Battery-Emulator/wiki/Webserver-guide) page for more info on how to use the system

For those into home automation, the code also supports [MQTT](https://github.com/dalathegreat/Battery-Emulator/wiki/MQTT) 

## Alternative hardware
There is also an excellent Raspberry Pi integration available here: https://gitlab.com/pelle8/batteryemulator This version focuses more on power users that want to experiment more than the LilyGo "Set and forget" solution does. Say you want to integrate charging only during certain hours, spotpricing etc., then the Raspberry Pi solution made by Per Carlen is the way to go! You can also use both hardware at the same time, use LilyGo for the control, and use Raspberry for additional statistic-gathering!