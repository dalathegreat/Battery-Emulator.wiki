> [!CAUTION]
> Working with high voltage is dangerous. Always follow local laws and regulations regarding high voltage work. If you are unsure about the rules in your country, consult a licensed electrician for more information.

# Volvo SPA S60 90 V60 90 XC60 90 Hybrid batteries wiki

Battery list with part numbers up to MY2022. This is the list of Volvo supported batteries not the list of BE supported batteries. For the moment none of those are supported.

So everything before MY2022 is assumed to be 96 cells batteries with capacity 10-12kWh (30-34 Ah) and then some break from MY2022 and beyond with 102 cells batteries with capacity 18.83kWh (51 Ah). Not sure if the way older 27 Ah are representative (mostly for older XC90)

![WhatsApp_Image_2025-01-21_at_14 33 28](https://github.com/user-attachments/assets/26b4b7a5-e5fb-4dad-bde4-f1e4eacee08d)

Testing is ongoing with the 18.83kWh (51 Ah) battery with serial number 32336936 and it's assumed that the other batteries of the same capacity should behave the same way. Some of the CAN communication is shared with full electric Volvo SPA platform but not all.

> [!CAUTION]
> If you want to use Battery-Emulator to read info, check cells, on a standalone battery before buying, comment out any sending of 0x140 messages in the VOLVO-SPA-BATTERY.cpp file. Otherwise it will try to close contactors, and without the DC/DC converter it will permanently lock the contactors as welded. See further down for more info on DC/DC requirement

## Battery specifications / Serial numbers
The following SPA platform batteries are supported, checkbox on those confirmed by users to work

* Volvo hybrid SPA 2017-2022
   * 7.26 kWh (usable), 10.37 kWh (gross)
   * 8.23 kWh (usable), 11.75 kWh (gross)
* Volvo hybrid SPA 2022-present
   * 14.69 kWh (usable), 18.83 kWh (gross)
       * Volvo P/N 32290825
       * Volvo P/N 32336936

## Wiring diagram, low voltage
Connect HVIL_2_IN and HVIL_2_OUT together with a cable. (this will close the HVIL loop in BECM)
Connect HVIL_3_IN and HVIL_3_OUT together with a cable. (this will close the HVIL loop in BECM)
Connect the MSD to close HVIL1. (this will close the HVIL loop in BECM)

The BECM has no built in 120ohm resistor. (BECM = Battery Energy Control Module) 
Make sure the terminating resistors are correct. CAN networks should have two 120 Ohm resistors in each end of the network. With everything OFF, you can measure resistance between CAN-H and CAN-L. The result should be 60 Ohm.

Attached below are pictures of the BECM pinout. Connect the highlighted red pins to the LilyGo and 12V supply like this:

![Connector](https://github.com/user-attachments/assets/d1024dbb-32c2-4046-a887-14a3518509c9)


