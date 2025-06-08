> [!CAUTION]
> Working with high voltage is dangerous. Always follow local laws and regulations regarding high voltage work. If you are unsure about the rules in your country, consult a licensed electrician for more information.

## Integration ongoing :low_battery: 

/* TODO:
This integration is still ongoing. Here is what still needs to be done in order to use this battery type
- Figure out contactor closing
   - Which CAN messages need to be sent towards the battery?
*/

### Supported Stellantis e-CMP batteries
The following eCMP ( Peugeot, Citroën, DS, Opel och Vauxhall ) batteries are currently being integrated

- Citroen ë-C4 (2020-)
- DS DS3 (2020-)
- Opel/Vauxhall Corsa-e/Mokka-e (2019-)
- Peugeot e-208/e-2008(2020-)
- Partner/Vivaro/Proace (2020-)

### Battery dimensions
The battery weighs approximately 350kg

The battery has an operating voltage between 392,2 and 453,6 VDC

The eCMP platform comes in three different physical sizes, A, B and C type:

| Designation |  Type | Models | Length (mm) | Width (mm) | Height (mm) |
| :--------: | :---------: | :---------: | :---------: | :---------: | :---------: |
| A | eCMP L1 | eP2JO (Corsa-e), eP21 (208), eD34 (DS3), eP2QO (Mokka) | 2090| 1280| 280
| B | eCMP L2 V1 | eP24 (2008) | 2145| 1280| 280
| C | eCMP L2 V2 | eC41 (C4) | 2145| 1280| 280

![image](https://github.com/user-attachments/assets/5ca3b9fd-e8e7-4845-a48e-15f114df6585)

### Wiring pinout
The following pinout has been reverse engineered on an ë-C4

- 1 (green) - CAN H (Connect to Battery Emulator CAN H)
- 2 (white) - CAN L (Connect to Battery Emulator CAN L)
- 5 (yellow) - 12v WAKE UP (Connect to permanent 12V)
- 6 (green) - Crash signal (12V via PWM, Relay/SSR needed, Battery Emulator pin X)
- 7 (red) - 12v permanent (Connect to permanent 12V)
- 10 (grey) - 12v permanent (Connect to permanent 12V)
- 11 (yellow) - unknown
- 12 (pink) - unknown
- 14 (light grey) - GND (Connect to GND for the 12V feed)

![image](https://github.com/user-attachments/assets/ef0daa40-60b6-499a-aadb-470a494c0de9)

![image](https://github.com/user-attachments/assets/327d73ef-f62c-424a-9868-961916717b99)

This platform shares its low voltage connector with the [Stellantis SMP platform](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Stellantis-SMP-platform)

### Part numbers and purchase links
Did your battery not come with all the required cables/plugs? No worries, here are the part numbers and purchase links!

High voltage connectors: https://a.aliexpress.com/_EImj7ZG


- Low voltage connector: 27ZRO-B-1A (unverified)
- Pins 0.3 to 0.5 mm$`^2`$: SZRO-A021T-M0.64 
- Pins 0.75 to 0.85 mm$`^2`$: SZRO-A031T-M0.64 
- Dummy Plug: WPHDP-H-1A-H

### Reverse engineering info
Can Logs can be found here:

### Unlocking the battery
Under the "More Battery Info" page you can run collision unlock, contactor stuck unlock, and isolation error unlocking procedures. Remember to press the "Open contactors" button via the main page before running these requests, otherwise they wont work.

![image](https://github.com/user-attachments/assets/bdf607c4-fab9-434d-9556-0f4473c7c886)


https://drive.google.com/drive/folders/1S-Nf0dN5nZi71HhXIoM3GTydEk_VHHuM?usp=drive_link