WIP

This integration is pending on logs from vehicle and battery

## Specifications
- The 2018–present MG HS PHEV comes with a 16.6kWh battery.
- The 2024-psesent 2nd Generation MG HS PHEV comes with a 24.7kWh (Same as [Roewe RX5](https://en.wikipedia.org/wiki/Roewe_RX5)

Initial focus has been on getting the 16.6kWh battery working with the Battery-Emulator

## Connectors
The MG HS PHEV battery has 3 separate HV connectors that require interlock to be seated (Orange), and a Low Voltage signal connector (Green). There are also two coolant ports that can be used for thermal management, left is inlet, right is outlet (optional)

![image](https://github.com/user-attachments/assets/cd617625-00ae-407e-b454-3f0df73e0a9a)

## Low voltage connector

![image](https://github.com/user-attachments/assets/2de82d5f-213d-452a-8158-8dc6ca4b2257)

![mg_lv_diagram](https://github.com/user-attachments/assets/03649def-0438-4281-b37f-5543aec52934)



This pinout map is based on continuity testing with and identification of internal battery components.
[MG HS battery front panel.xlsx](https://github.com/user-attachments/files/20715269/MG.HS.battery.front.panel.xlsx)
There are some pins on the bottom row that go to the same chip and I'm not certain what two of them are, so have marked them as do not connect +12V in case it causes damage. I could be wrong, so please update this if you can elaborate.
I have a running system based on this.
I have only used one of the 4 CAN channels available through the low voltage connector, but this is enough to run the battery emulator (although closing the HV contactors is WiP).

This is the Low voltage connector plug: https://www.aliexpress.com/item/1005004815715620.html
The one you need is the one with the black face.
There's a non-wired version too for doing your own crimping but this looks easier to implement.

![20250617_192645](https://github.com/user-attachments/assets/d4e6418f-37b9-4782-bdd7-2fc8629ef299)
