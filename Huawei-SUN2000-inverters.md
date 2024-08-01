> [!CAUTION]
> Working with high voltage is dangerous. Always follow local laws and regulations regarding high voltage work. If you are unsure about the rules in your country, consult a licensed electrician for more information.

## Compatible Huawei inverters
* SUN2000-2/3/3.68/4/4.6/5/6KTL-L1 (Single phase)
* SUN2000-3/4/5/6/8/10KTL-M0 (3-phase)
* SUN2000-3/4/5/6/8/10KTL-M1 (3-phase)

## ⚠️ DC/DC link
> [!WARNING]
> Batterysystem (LUNA2000) is a Battery including DC/DC. So this system is more like a current source. Voltage is given by the DC-Link of the inverter. This DC-Link is depending on the PV-Voltage. If PV-Voltage is less than 600V, the DC Link is at around 600V. For PV-Systems with a String voltage of >600V the DC-Link Voltage is higher. **This means there is no way to directly connect a battery to the SUN2000 Inverter.** There is always a need of an additional DC/DC stage

## Note about 400V / 800V
The initial support in the Battery-Emulator project focuses on emulating the **800V** LUNA2000 batteries.

The SUN2000 inverters are compatible with both 400V and 800V systems. However, when using a 400V system, your PV strings cannot exceed 495 V. This is a problem for many, since the Huawei SUN2000 inverters often have large arrays with 700-900 V. The second problem is that this low voltage mode requires emulating a LG RESU battery, which we don't have logs of yet.

## Installation manual
See this manual for more info on 400V LG Resu: https://support.huawei.com/enterprise/en/doc/EDOC1100011910