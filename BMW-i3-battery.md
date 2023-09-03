# BMW i3 60 / 94 / 120AH battery pack info

## Connection diagram

### Low voltage connector
The LV connector is located on the back of the battery pack, next to the A/C cooling port
![bild](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/26695010/90265223-54e6-487e-94c3-c848789b5771)

It has the following pinout:
![bild](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/26695010/41648295-7018-4fe5-9174-8906b3aee616)

**NOTE, WIRING NOT CONFIRMED YET**
* Pin 1 HVIL (loop to 2)
* Pin 2 HVIL (loop to 1)
* Pin 4 CAN-H (WhiteYellow) - Connect to LilyGo CAN-H
* PIN 10 CAN-L (WhiteBlue) - Connect to LilyGo CAN-L
* Pin 9 15WUP-Signal - (Connect to Pin 7 [12V] )
* Pin 6 I_LOCK (BL/RT) (connect to Pin 12)
* Pin 12 I_LOCK (BL/RT) (connect to Pin 6)
* Pin 7 (RED) - Connect to to 12V, 5A fuse optional


### High voltage connector
* Pin 1 = HV+
* Pin 2 = HV-
