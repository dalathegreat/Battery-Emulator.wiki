WIP

The BMS expects a capacitance of 940 µF (1000 µF will also work) at the DC bus, otherwise it won't successfully precharge. The HVIL in and out need to be connected with a 180 Ohm resistor in series. The Tesla BMS does isolation measurements, these could interfere with an inverter.

Connector X035:

<img width="451" height="347" alt="image" src="https://github.com/user-attachments/assets/97e450a5-5515-4f92-b25d-aeadde136cef" />

Connector X036:

<img width="465" height="360" alt="image" src="https://github.com/user-attachments/assets/0741dd72-d8df-4492-9cdc-5e6d326f8f5d" />


Pinout X035:
* 2 + 5: +12 V (10 A fuse)
* 8 + 12: GND
* 10: HVIL in


Pinout X036:
* 2 + 5: +12 V (10 A fuse)
* 8 + 12: GND
* 9: PT_CAN-
* 10: PT_CAN+
* 11: HVIL out


Digikey links:
* X035: https://www.digikey.be/nl/products/detail/molex/0334721201/1756779
* X036: https://www.digikey.be/nl/products/detail/molex/0334721202/3838609
* 18-20AWG pins (CANbus + HVIL): https://www.digikey.be/nl/products/detail/molex/0330122002/2421383
* 14-16AWG pins (+12 V + GND): https://www.digikey.be/nl/products/detail/molex/0330122001/2404852