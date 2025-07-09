## Specifications
- The 2018–present MG HS PHEV comes with a 16.6kWh battery. :heavy_check_mark: 
- The 2024-present 2nd Generation MG HS PHEV comes with a 24.7kWh (Same as [Roewe RX5](https://en.wikipedia.org/wiki/Roewe_RX5)

Initial focus has been on getting the 16.6kWh battery working with the Battery-Emulator.

## Current status

The battery is fully usable if you bypass the contactors - it reports the live SoC, voltages and temperatures, but you don't benefit from the BMS's safety mechanisms such as over/under temperature protection and isolation failure detection.

When using the BMS to control the contactors, a Solax X1-AC battery inverter, and the Y-capacitor modification, it has occasional dropouts due to the BMS isolation failure detection being triggered, and needs power cycling to reset.

When and how the BMS manages cell balancing is currently unknown.

## Connectors
The MG HS PHEV battery has 3 separate HV connectors that require interlock to be seated (Orange), and a Low Voltage signal connector (Green). There are also two coolant ports that can be used for thermal management, left is inlet, right is outlet (optional)

![image](https://github.com/user-attachments/assets/cd617625-00ae-407e-b454-3f0df73e0a9a)

## Low voltage connector

![image](https://github.com/user-attachments/assets/2de82d5f-213d-452a-8158-8dc6ca4b2257)

![mg_lv_diagram](https://github.com/user-attachments/assets/03649def-0438-4281-b37f-5543aec52934)

This is the Low voltage connector plug: https://www.aliexpress.com/item/1005004815715620.html
The one you need is the one with the black face.
There's a non-wired version too for doing your own crimping but this looks easier to implement.

![20250617_192645](https://github.com/user-attachments/assets/d4e6418f-37b9-4782-bdd7-2fc8629ef299)

### Power connections

The battery needs a 12V-14V supply, and draws 600mA continuous with the contactors closed, and ~3A briefly when closing the contactors. It also needs a 12V signal to wake it up (via a 1kR resistor, or connected directly) as shown.

### CAN connections

It has (at least) three CAN buses:

**CAN1** is (likely) the powertrain bus, which connects the main powertrain components. The battery outputs its vital statistics (voltage, SoC and temperatures) on this bus, and listens for the messages which control the contactors. This bus outputs about 500 messages/sec.

**CAN2** is (likely) the wider status/diagnostics bus. This has fewer messages (80 msgs/s), and some messages are abridged (eg, it includes a scaled SoC but not real SoC, voltage or current). OBD requests (0x7e5) work over this bus, and can be used to query for detailed statistics such as SoH.

**CANHV** seems to be the raw data from the HV-side controller in the BMS, and contains raw cell voltages and temperatures, and the current sensor output. This is useful for battery diagnostics, but has high rate of messages (1000 msgs/s).

A connection to CAN1 should be sufficient to use the battery (pending a Battery Emulator update). It is also possible to bridge CAN1 and CAN2 together (connecting the high/low pins in parallel). This results in incorrect termination impedance, and the BMS receiving messages it was not expecting, but seems to work, and gives control over the contactors and vital statistics whilst still being able to query over OBD for extra detail.

Battery-Emulator currently works with CAN1/CAN2 bridged, or a connection to CAN2 only and the contactors bypassed.

Bridging all three buses does partially work, but the volume of messages seems to overload the BMS, with some OBD queries then going missing and not being responded to. The additional diagnostic messages that CANHV provides are not necessary for regular operation.

> Reverse engineering notes:  
> [MG HS battery front panel.xlsx](https://github.com/user-attachments/files/20715269/MG.HS.battery.front.panel.xlsx) -
> this pinout map is based on continuity testing with and identification of internal battery components.
> There are some pins on the bottom row that go to the same chip and I'm not certain what two of them are, so have marked them as do not connect +12V in case it causes damage. I could be wrong, so please update this if you can elaborate.
> I have a running system based on this.
> I have only used one of the 4 CAN channels available through the low voltage connector (CAN2), but this is enough to run the battery emulator (although closing the HV contactors is WiP).

## High Voltage Interlock (HVIL)

The HVIL connections under the MSD are bridged together by the MSD itself.

The other HVIL connections on the front panel (on each of the three HV connectors) can be left alone, as the BMS doesn't care whether they're bridged or not.

## Isolation resistance measurement

The BMS checks the isolation resistance between the HV connections and the battery case, when closing the contactors, and every few seconds whilst the contactors are closed. If it decides that there is a problem, the contactors will open, and the BMS will go into error state 15. To reset it, the 12V must be removed and reapplied.

There is a risk that your battery inverter's isolation checking may upset the battery's isolation resistance checking, or that the constantly varying potential of the HV terminals with respect to earth (due to the topology of transformerless inverters) may cause the BMS to drop out.

The battery seems to work reliably with a Solax X1-AC, although unrelated RCD trips can cause the battery to go into the error state and need power cycling.

If you are bypassing the contactors, then this checking does not occur.


## Earth leakage

The battery has two 90nF Y capacitors inside the contactor module between each HV output terminal and the battery case. It is therefore important to ground/earth the battery case, since with a transformerless inverter these will cause an earth leakage current of >20mA which could be hazardous if an ungrounded battery is touched.

Depending on your inverter and/or RCD, this current may be too high and trip the earth leakage detection. The easiest fix is to remove the capacitors and replace them with lower-valued ones. Check whether this is necessary by testing with your inverter/RCD first.

This is only necessary if you are using the battery contactors (and have not bypassed them). If the contactors are never closed, then this capacitance is never switched in.

**Obligatory warning - taking the cover off a high voltage battery is dangerous. Remove the MSD first, wear insulating gloves, and check the voltage on all terminals before touching them.**

This is the contactor module with the cover removed. The two problem capacitors are blue:

![image](https://github.com/user-attachments/assets/db659c0a-f1c0-499b-b807-9e7a39aa8175)

They can be removed by carefully snapping them off with pliers (they have very thin leads):

![image](https://github.com/user-attachments/assets/febf6f8c-a299-4e72-952d-52f6969bf8aa)

The covers can then be replaced.

The battery is unstable without any Y capacitors - the contactors may drop out after 1-2 hours with an insulation resistance error. Replacing the two 90nF capacitors with two 4.7nF Y-rated capacitors seems to be be enough to stop this occurring. This can either be done by soldering them to the wire stubs left behind after removing the old capacitors, or adding them elsewhere (eg, on the plug side of the HV connection).
