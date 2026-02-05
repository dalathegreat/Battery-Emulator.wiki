![alt](url)** UNDER CONSTRUCTION **

## Specifications

| Year |  Model | Battery capacity | Supported? | Notes |
| :--------: | :---------: | :---------: | :----------: | :----------: |
| 2022- | MG4 EH32 | 51kWh LFP |   ✅ | |
| 2022- | MG4 EH32 | 64kWh NMC |   ✅ | |
| 2022- | MG4 EH32 | 77kWh NMC |   ✅ | |

## Current status

The battery is fully usable, 

Battery voltage and current, min/max cell temperatures, and individual cell voltages are reported to BE. The battery appears to be balancing automatically.

## Software configuration
For this battery type, use the option called "MG4 battery" under the "Battery Protocol" setting

<img width="590" height="75" alt="image" src="https://github.com/user-attachments/assets/44fd103c-55ff-4b2e-b0c6-bd4a6d11bdd0" />

## Connectors

The MG4 battery has an HV connector (Orange), and a 12 pin Low Voltage signal connector (Black/Red). There are also two coolant ports that can be used for thermal management, left is inlet, right is outlet (optional)

![image](https://github.com/user-attachments/assets/cd617625-00ae-407e-b454-3f0df73e0a9a)

## Low voltage connector

![image](https://github.com/user-attachments/assets/2de82d5f-213d-452a-8158-8dc6ca4b2257)

![mg_lv_diagram](https://github.com/user-attachments/assets/03649def-0438-4281-b37f-5543aec52934)

This is the Low voltage connector plug: https://www.aliexpress.com/item/1005004815715620.html
The one you need is the one with the black face.
There's a non-wired version too for doing your own crimping but this looks easier to implement.

![20250617_192645](https://github.com/user-attachments/assets/d4e6418f-37b9-4782-bdd7-2fc8629ef299)

This is how Molex and MG label the terminals in the connector:

<img width="897" height="691" alt="32 Pin Molex MG" src="https://github.com/user-attachments/assets/c861d665-c3be-4730-85f8-0cb66423f792" />

### Second generation (2022-?) LV pinout

Here is a list of functions for those pins on the second generation model:

<img width="433" height="731" alt="32 Pin Molex pins" src="https://github.com/user-attachments/assets/614483c8-d20d-4561-af03-816e2e74fbb5" />

Lots of useful information here: https://cardiagn.com/2022-2024-mg-ehs-hybrid-service-and-repair-manual-incl-wiring/

### Power connections

The battery needs a 12V-14V supply, and draws 600mA continuous with the contactors closed, and ~3A briefly when closing the contactors. It also needs a 12V signal to wake it up (via a 1kR resistor, or connected directly) as shown.

To reduce potential issues with the isolation measurement, it is preferable to have a 12V supply that is isolated from the grid (eg, powered from a 2-pin double-insulated adapter).

### CAN connections

The battery has three CAN buses:

**CAN PT** is the powertrain bus, which connects the main powertrain components. The battery outputs its vital statistics (voltages, SoC and temperatures) on this bus. It is an FD interface which requires a 50000kbit CAN  2Mb CANFD connection.  OBD requests (0x7e5 & 0x7DF) work over this bus

**CAN PT EXT** is the powertrain extension bus and it listens for the messages which control the contactors.  This has fewer messages (80 msgs/s), and some messages are abridged (eg, it includes a scaled SoC but not real SoC, voltage or current). , and can be used to query for detailed statistics such as SoH.  It's a regular CAN interface at 50000kbit.

**CAN BMS** seems to be the raw data from the BMS, we're not currently sure what information it contains.  It's a regular CAN interface at 25000kbit.


The PT and PT EXT buses may be able to be bridged together (connecting the high/low pins in parallel) which provides the necessary information as well as allowing OBD/UDS communication (necessary to reset the battery if isolation failure detection occurs).

## High Voltage Interlock (HVIL)

The HVIL connections don't seem to be an issue.


**Obligatory warning - taking the cover off a high voltage battery is dangerous. Remove the MSD first, wear insulating gloves, and check the voltage on all terminals before touching them.**

**The high voltages within the pack are reasonably well contained once the MSD is removed, but be careful around the orange-wrapped wires and connectors which may have ~175V between them.**


You will also need to use an isolated 12V power supply (a 2-pin power supply with no earth pin) to power the BMS as well as the Battery Emulator hardware (unless you are using isolated CAN), to ensure that there is no current path between the BMS case and the inverter's ground.
