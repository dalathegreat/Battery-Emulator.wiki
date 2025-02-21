Battery list with part numbers up to MY2022. This is the list of Volvo supported batteries not the list of BE supported batteries. For the moment none of those are supported.

So everything before MY2022 is assumed to be 96 cells batteries with capacity 10-12kWh (30-34 Ah) and then some break from MY2022 and beyond with 102 cells batteries with capacity 18.83kWh (51 Ah). Not sure if the way older 27 Ah are representative (mostly for older XC90)

![WhatsApp_Image_2025-01-21_at_14 33 28](https://github.com/user-attachments/assets/26b4b7a5-e5fb-4dad-bde4-f1e4eacee08d)

Testing is ongoing with the 18.83kWh (51 Ah) battery with serial number 32336936 and it's assumed that the other batteries of the same capacity should behave the same way. Some of the CAN communication is shared with full electric Volvo SPA platform but not all.

> [!CAUTION]
> If you want to use Battery-Emulator to read info, check cells, on a standalone battery before buying, comment out any sending of 0x140 messages in the VOLVO-SPA-BATTERY.cpp file. Otherwise it will try to close contactors, and without the DC/DC converter it will permanently lock the contactors as welded. See further down for more info on DC/DC requirement