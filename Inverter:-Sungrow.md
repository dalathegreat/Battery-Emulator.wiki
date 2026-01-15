> [!CAUTION]
> Working with high voltage is dangerous. Always follow local laws and regulations regarding high voltage work. If you are unsure about the rules in your country, consult a licensed electrician for more information.
>**DC ARC is a REAL THING - ENSURE NO LOAD** is on any DC wires before working on the system.

## Contents
- [Compatible Inverters](#compatible-inverters)
- [Protocol Selection](#protocol-selection)
  - [BYD CAN Protocol](#byd-can-protocol)
  - [Sungrow SBRXXX Protocol](#sungrow-sbrxxx-protocol)
- [Communication wiring](#communication-wiring)
- [Which protocol to use](#which-protocol-to-use)
- [Setting up the Sungrow inverter for self-consumption mode](#setting-up-the-sungrow-inverter-for-self-consumption-mode)
- [Starting and stopping the system (Leaf specific)](#starting-and-stopping-the-system-leaf-specific)
  - [Startup](#startup)
  - [Shutdown](#shutdown)
- [Notes on startup](#notes-on-startup)
- [Troubleshooting](#troubleshooting)

## Compatible Inverters

| Model | BYD CAN | Sungrow SBRXXX CAN | Notes |
|-------|---------|--------------------|-------|
| SH5.0/6.0/8.0/10RT | ✅ | ✅ | |
| SH3.0/3.6/4.0/5.0/6.0RS | ✅ | ✅ | |
| SH3.0/3.6/4.0/5.0/6.0RS (Australia) | ❌ | ✅ | No BYD support. [Old firmware](https://github.com/dalathegreat/Battery-Emulator/issues/670#issuecomment-2546911926) may work with BYD |
| SH8.0RS/SH10RS (Australia) | ❌ | ✅ | No BYD support |
| SH15T/SH20T/SH25T | ✅ | ✅ | Some regions dropping BYD support |
| SH15T/SH20T/SH25T (Australia) | ❌ | ✅ | No BYD support |

> [!NOTE]
> Sungrow is promoting their own battery systems and dropping third-party battery support in some regions. As of June 2024, [Australia has officially dropped all support for non-Sungrow batteries](https://service.sungrowpower.com.au/TI_20210824_Approved%20battery%20declaration%20for%20sungrow%20hybrid%20inverters_V16_EN-1.pdf). If your inverter lacks BYD support, use the Sungrow SBRXXX protocol instead.

## Protocol Selection

### BYD CAN Protocol

Use **"BYD Battery-Box Premium HVS over CAN Bus"** for inverters with BYD support.

<img width="484" alt="BYD CAN protocol selection" src="https://github.com/user-attachments/assets/a85dbc6b-0464-4176-bddd-21a719f9ea15" />

### Sungrow SBRXXX Protocol

Use **"Sungrow SBRXXX battery over CAN bus"** for inverters without BYD support (e.g., Australian models).

When using this protocol, select the battery model that best matches your actual battery capacity:

| Model | Capacity  | Modules | Min V | Max V |
|-------|-----------|---------|-------|-------|
| SBR064 | 6.4 kWh  | 2       | 108 V | 146 V |
| SBR096 | 9.6 kWh  | 3       | 162 V | 219 V |
| SBR128 | 12.8 kWh | 4       | 216 V | 292 V |
| SBR160 | 16.0 kWh | 5       | 270 V | 365 V |
| SBR192 | 19.2 kWh | 6       | 324 V | 438 V |
| SBR224 | 22.4 kWh | 7       | 378 V | 511 V |
| SBR256 | 25.6 kWh | 8       | 432 V | 584 V |

See the [SBR battery datasheet](https://info-support.sungrowpower.com/application/pdf/2024/09/13/DS_20240907_SBR064_096_128_160_192_224_256_Datasheet_V5_EN.pdf) for full specifications.

> [!NOTE]
> The Sungrow SBRXXX protocol uses 250 kbps CAN bitrate, which differs from most battery protocols.

> [!IMPORTANT]
> The emulator sends your actual battery's minimum and maximum voltage limits to the inverter. Before connecting, verify that your battery's voltage range is compatible with your Sungrow inverter's supported battery voltage range (check your inverter's datasheet).

## Communication wiring
> [!NOTE]
> It is required to have the Sungrow on a dedicated CAN channel for maximum safety and stability. Sungrow SBRXXX uses a bitrate of 250k which is also likely different to the battery you will be using.

The Sungrow inverter works via CAN. The LilyGo board can have both a CAN battery and a CAN inverter connected on the same pins. When the board is used with two CAN devices at the same time that have termination resistors in all ends, the terminating resistor needs to be removed from the board. Please measure CAN termination if you have issues. This is explained in [CAN-troubleshooting](https://github.com/dalathegreat/Battery-Emulator/wiki#can-wiring-troubleshooting)

ℹ️ Always check the termination resistance of the system! That way you know if resistor needs to be removed or not.

ℹ️ Grounding is extremely important. Make sure the battery case is connected to protective earth, and the shield part of the twisted pair CAN is connected to PE also! Failing to do this will result in CAN errors.

If the inverter CAN wiring is correct and with the inverter on, you should see a voltage of over 1V (eg 1.38V) - wires plugged into the inverter only.

Some Sungrow inverters seem to have CAN communication issues when the battery and inverter are on the same LilyGo (known issue with SH5.0RS and Leaf battery). To resolve this, you can do either of the following:

* You can [add an isolated MCP2515 CAN channel](https://github.com/dalathegreat/Battery-Emulator/wiki/CAN-add%E2%80%90on-(MCP2515))
* You can [add an isolated MCP2518 CANFD channel, and run it in classic CAN mode](https://github.com/dalathegreat/Battery-Emulator/wiki/CAN%E2%80%90FD-add%E2%80%90on-(MCP2518FD))
* You can use the [Stark CMR](https://github.com/dalathegreat/Battery-Emulator/wiki/Hardware:-Stark-CMR) hardware
* You can use a [CAN filter](https://github.com/dalathegreat/Battery-Emulator/wiki/CAN-filter-hardware) between inverter and the rest of the system 

> [!CAUTION]
> If you are using only a single CAN channel, Sungrow has a nasty software bug. Incase the LilyGo board is disconnected while the system is running (wire break or hardware failure), the inverter will still charge/discharge the battery! This is because the Sungrow inverter sees the automotive CAN messages as the system still being alive. This can lead to a dangerous situation where the battery is over/under-charged. This can be avoided by using a dedicated CAN channel for the inverter.

Sungrow Inverters have the wiring diagram on the side of the Inverter, check this, some are different. As at 2024, the inverter wiring diagram for an 'SHxxRS' Inverter is:

![image](https://github.com/user-attachments/assets/10559cad-8eda-4e8e-a661-1f467bddc2ac)


Note: Sungrow inverters also have an inbuilt FUSE on the battery terminals. Check the data Spec sheet:
[SH3.0_3.6_4.0_5.0_6.0RS](https://aus.sungrowpower.com/upload/file/20210816/SH3.0_3.6_4.0_5.0_6.0RS-UEN-Ver11-20210629.pdf)
![image](https://github.com/user-attachments/assets/57f27e41-27ce-480f-aafe-d7e82b6dcb61)


## Which protocol to use
For this inverter type, use the option called "BYD Battery-Box Premium HVS over CAN Bus" under the "Inverter Protocol" setting

<img width="484" height="68" alt="image" src="https://github.com/user-attachments/assets/a85dbc6b-0464-4176-bddd-21a719f9ea15" />

## Setting up the Sungrow inverter for self-consumption mode2
ℹ️ If you want to limit export power into the grid (feed-in) you will need to use Sungrow Smartmeter.

It is needed so that the system can measure consumption and generation.
 
Sungrow Smart Meter model "DTSU666" that comes with the SH10RT is compatible.

Adjust the parameters in Winet-S local web interface through web browser, iSolarCloud app or isolarcloud.com

Settings at Winet-S local web interface
<img width="1717" alt="sungrow_winets_energy_management_parameters" src="https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/5539972/c067d9cf-bfa0-4b42-8e67-1f65db3fdac5">

Settings at isolarcloud.com
<img width="1724" alt="isolarcloud_energy_management_parameters" src="https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/5539972/84b4265e-d53f-4357-b793-32b2b2a7d762">

Note, it takes 10-15minutes for the iSolarCloud software to update the details for the Inverter.

## Starting and stopping the system (Leaf specific)
When turning the system on, follow this startup procedure. Work quick, to avoid the inverter getting stuck in battery not detected mode.
### Startup
1. First start the Sungrow inverter via AC switch
2. Turn on the Solar DC switch
3. Turn on the Battery DC switch
4. Start the LEAF battery BMS with 12V
5. Start the LilyGo hardware with 5V
6. Then either handle precharge/contactor closing manually or let the LilyGo hardware handle it automatically

### Shutdown
1. Turn off the LEAF BMS, cut the 12V supply to it. Wait 60seconds
2. LilyGo status LED will turn red. The Sungrow inverter will within 30seconds stop using the battery.
3. After 30s has passed, turn off the contactors incase the LilyGo isn't setup to automatically handle them
5. Turn off the Sungrow inverter via AC switch
4. Turn off the Battery DC switch
2. Turn off the Solar DC switch

## Notes on startup
Also, the sungrow is a bit finnicky with startup timing, For me the following works everytime 100% : From everything down, startup the complete system, inverter, then battery emulator and then battery (in short order). As soon as the emulator complains about missing inverter, reboot the emulator. Do this 2 or 3 times,  and eventually the inverter checks and emulator checks will run in sync and they will happily talk to eachother and continue to do so

## Troubleshooting

User note on Firmware: Just updated my SH10RT from SAPPHIRE-H 03011.95.01 to .95.07 and had no data. After a downgrade to 95.01 all data came back. 

**Important Note for SH10RT(AU) Inverter Users:**

You may experience unusual behavior even if all connections are correctly made. 
_Common issues include:_
* Error codes 714 and 703 appearing in the iSolarCloud app
* An "Inverter_missing" message on the LilyGO BMS interface

If you encounter these errors, clear any faults, error codes, and battery emulator events, then wait a short while for the system to complete the automatic handshake. This should restore normal communication and operation.

_Successfully tested with:_
* BYD CAN protocol
* Battery Emulator firmware version 8.0
* LCD firmware:
* MDSP firmware:

_Sungrow SBRXXX emulation over CAN bus_
* Battery Emulator firmware version 9.1.4
* SH10RS (AU)
* LCD (ARM) firmware: SUNSTONE-H_01011.02.55
* MDSP firmware: SUNSTONE-H_03021.01.09
* SDSP firmware: SUNSTONE-H_04011.02.03
* AFCI firmware: AFCI_06002.10.11


_Hardware configuration:_
* RJXZS BMS → CAN NATIVE (LilyGO) → Battery Emulator → MCP2515 CAN module (with J1 header jumped) → inverter using PIN5 and PIN7