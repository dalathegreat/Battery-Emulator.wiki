> [!CAUTION]
> Working with high voltage is dangerous. Always follow local laws and regulations regarding high voltage work. If you are unsure about the rules in your country, consult a licensed electrician for more information.

### Supported Stellantis Pro One / MCA batteries

110kWh - 90S - min ~270V max ~380V 

The following vehicles are supported
- E-Ducato 110kWh
- ProMaster 110kWh
- Proace Max 110kWh
- Movano 110Kwh
- Jumper 110Kwh
- Boxer 110Kwh

## Connectors


## HV connector
The battery needs to see capacitance on the HV lines in order to engage contactors. Two 470uF capacitors in parallel is confirmed working

HV connector (175 A max). This is the easiest one to source and use, while the others are much harder to find. (Has HVIL that needs to be seated!)

<img width="532" height="504" alt="image" src="https://github.com/user-attachments/assets/90a39489-3849-4bad-9aff-9a248af7c7ce" />

https://nl.aliexpress.com/item/1005003639011124.html?spm=a2g0o.order_list.order_list_main.18.252f79d2fTtchH&gatewayAdapt=glo2nld

Another HV connector, rated for up to 600 A, can also be used if you can find one. (Has HVIL that needs to be seated!)

<img width="642" height="568" alt="image" src="https://github.com/user-attachments/assets/e07080f1-49e8-4c1d-b6a8-b89fcbc08dde" />

The HV connector on the right side (DC fast charging) cannot be used with the Battery Emulator. (Has HVIL that needs to be seated!)

<img width="648" height="469" alt="image" src="https://github.com/user-attachments/assets/e88453b0-85e5-41e7-afae-79dfc71928e9" />

## Low voltage connector

<img width="691" height="1019" alt="image" src="https://github.com/user-attachments/assets/8e205682-7ae7-48ce-a08f-4194a8a79655" />

https://nl.aliexpress.com/item/1005005787269820.html?spm=a2g0o.order_list.order_list_main.12.252f79d2fTtchH&gatewayAdapt=glo2nld

### Wiring pinout

- Pin 4 is GND
- Pin 12 is 12v
- Pin 14 is 12v
- Pin 15 is CAN H
- Pin 16 is CAN L
- Pin 22 is 12v
- Pin 24 and 25 interlock together

## Software configuration
To use this battery, select the "Stellantis Pro One 110kWh (E-Ducato/ProMaster/Proace)" battery option

