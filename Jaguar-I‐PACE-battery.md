> [!CAUTION]
> Working with high voltage is dangerous. Always follow local laws and regulations regarding high voltage work. If you are unsure about the rules in your country, consult a licensed electrician for more information.

### WIP

This battery is currently being reverse engineered by [@obbardc](https://github.com/obbardc) and [Cory Mac - ØY Electrical](https://www.youtube.com/@corymac) (along with lots of help from @dalathegreat and other community members).

We made two videos about the reverse engineering:
- [Part 1: Hacking an EV Battery From a £90,000 Car - DIY Vehicle to Grid](https://www.youtube.com/watch?v=C0RxlvLHm3Y)
- [Part 2: Hacking a Scrapped £90,000 EV Battery to get FREE Electricity - DIY Vehicle to Grid - Part 2
](https://www.youtube.com/watch?v=TKGAmPUtpQ0)


#### Reverse engineering threads/links
 - https://openinverter.org/forum/viewtopic.php?t=5124 - Connecting to standalone BECM including pinouts, UDS PIDs, UDS error codes etc. (by @obbardc)
 - https://openinverter.org/forum/viewtopic.php?t=4532 - BMS

 - [Car PIDs spreadsheet (incl. BECM)](https://docs.google.com/spreadsheets/d/1wNMtpPqMAejNeOZGsPCcgau8HODROzceFcUSfk2lVz8/edit?gid=445693275#gid=445693275)


#### TODO
- Engage contactors. We currently think there is some CAN message which engages the contactors. The Kia/Hyundai64 pack drivers originally used diagnostic commands that can be used to close contactors. I should find the commit where this was used!
- Make sure all interlock pins are closed (including 2x HV sockets on top of the pack).
- Simulate coolant sensors on top of pack?
- ENS Crash signal (10hz 50% duty cycle)
- Higher voltage/current for PSU to allow contactors to close. Closing contactors can have peaks up to 20-30A. Lead acid should work.
- Poll for all cellvoltages. Not sure if there is a UDS register for this.

#### Suggestions
- Try a capacitor on the HV lines, to emulate that the vehicle is still present. So some capacitance between HV+ and HV-, in the range of 650-1000uF is typical. Tesla S/3/X/Y worked with 650-1000µF , BMW i3 worked with 470µF and 960µF. The Jag probably will work with similar sizes.

#### CAN logs
- [here](https://drive.google.com/drive/folders/17RtvvRqCqwPwhIgQzoykOObO1e_TCcdt?usp=drive_link)

#### BECM
- BECM CAN ID is 0x7e4, returns data on 0x7ec.
- Appears to be in UDS format.
- [Spreadsheet containing UDS PIDs and UDS Error codes](https://docs.google.com/spreadsheets/d/1z68Okw8T8qvCoFy3QOkY0JGlpziNfyOmgKuFfwBVRm4/edit?usp=sharing)

### Specifications

### Pictures

### Wiring diagram (low voltage)

- For now see [connector pinout spreadsheet](https://docs.google.com/spreadsheets/d/17EmBsm7eqVYdQGEEauHqlMVK45hghRZNUVGEhLQdNIg/edit?usp=sharing)

### High voltage wiring
- 3x HV connectors with interlocks.