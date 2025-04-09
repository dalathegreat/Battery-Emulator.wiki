> [!CAUTION]
> Working with high voltage is dangerous. Always follow local laws and regulations regarding high voltage work. If you are unsure about the rules in your country, consult a licensed electrician for more information.

# BMW i3 60 / 94 / 120AH battery pack info

## Word of caution when buying i3 batteries ⚠️ 

> [!IMPORTANT]  
> The BMS (SME) inside the i3 battery will store crash data. If the battery comes from a really hard crash that triggered enough airbags, there is a possibility that the SME has entered a locked state, and will never engage the contactors. The only way to unlock the battery is with an expensive BMW tool called "EoS Tester" that costs 10k€. You have been warned!

> [!CAUTION]  
> When shutting down a working i3 battery system, no load can be present on the HV system. First shut down inverter before shutting off the battery, OR use the PAUSE button in the Webserver to ensure that 0A of current before shutting down the battery. The i3 has extremely sensitive welding detection. If there is over a few A of current during opening of contactors, it will set the "Contactors Welded" state and lock the battery permanently

The EoS tester can be rented from some places, a great i3 expert is available in CZ, https://www.i3upgrade.cz/
Another alternative when dealing with a locked battery, is to open up the battery and bypass the contactors. Nobody has reported if this works yet (feel free to edit this wiki!), worst case you could also replace the i3 BMS with an [RJXZS](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-RJXZS-BMS)

Crashed BMW i3 battery being reset with an EoS tester:

![image](https://github.com/user-attachments/assets/781376d0-bf34-4a67-aebb-283b9179f42e)


## Connection diagram

### High voltage connector
The HV connector needs to be plugged in for the battery to be able to turn on (Interlock detection)
![bild](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/26695010/c2928a1c-2760-4727-9bf5-b3f24eda46cb)

![image](https://github.com/user-attachments/assets/e0071119-c533-4d3e-9a8e-3c2de461a67f)

### High voltage connector (E196*1B)
* Pin 1 = HV+
* Pin 2 = HV-

#### HVIL part of high voltage connector (E196*01B)
* Pin 1 HVIL (loop to 2)
* Pin 2 HVIL (loop to 1)

### Low voltage connector (A191*1B)

The LV connector is located on the back of the battery pack, next to the A/C cooling port. A/C connector is not required for operation.
![bild](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/26695010/90265223-54e6-487e-94c3-c848789b5771)

It has the following pinout:

![bild](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/26695010/41648295-7018-4fe5-9174-8906b3aee616)

Connect the wiring as follow:
* Pin 1 30C - Connect to to 12V, 10A fuse optional
* Pin 9 15WUP-Signal (Green/GreenRed) - Connect to to 12V, 5A fuse optional. Control this pin with a Pololu Power Switch (or similar) controlled by PIN 25 in the LilyGo.
* Pin 7 (Red) - Connect to to 12V, 5A fuse optional
* Pin 2 Ground (BrownBlack) - Connect to Ground
* Pin 4 CAN-H (WhiteYellow) - Connect to LilyGo CAN-H - twist with CAN-L cable and put a 120Ω resistor across to CAN-L. 
* PIN 10 CAN-L (WhiteBlue) - Connect to LilyGo CAN-L
* Pin 6 I_LOCK (BlueRed) (connect to Pin 12 with a 33Ω resistor in between)
* Pin 12 I_LOCK (BlueRed) (connect to Pin 6 with a 33Ω resistor in between)
* Pin 3 Refrigerant valve (NOT USED)
* Pin 8 Refrigerant valve (NOT USED)

#### 15WUP-Signal
The wakeup signal needs to be actuated by the Battery-Emulator, and as soon as messages start to come thru from the batter we reply. This ensures a reliable startup. Same goes for rebooting/shutting down the battery. The Battery-Emulator sets WUP to low incase we need to command the BMS off.

Since the LilyGo board has 3.3V logic on the GPIO pins, we need to use a solid state relay in order to boost the 3.3V -> 12V. Example connection using 1x ASR-10DD solid state relay:

![WUP](https://github.com/user-attachments/assets/454434ec-770f-4733-af2b-d6012c8ecfb5)

#### Example wiring diagram
Below an example wiring diagram

![image](https://github.com/user-attachments/assets/ff994eb1-e15a-4bbb-9c80-261a2de44d4a)

## Parts list

* BMW i3 battery (60Ah, 94Ah or 120Ah)
* BMW HV cable 61129346573 or 61126809274
* BMW HVIL bridge 12527630408
* BMW Connector 61139165781 (also known as 9165781). Note: equivalent part from Kostal is # 9411204. 
* 8x BMW Bushing contact MQS with cable 61130030859 (they are all the same color though, recommend to mark them)
* HV Capacitor. Both 470µF and 960µF works. Should be able to handle more than 500V.
* 33Ω resistor, ¼ watt or similar is fine.

### Note on capacitor
Capacitors are high voltage, so they need to be inside an IP enclosure to prevent anyone from touching or water getting onto it and shorting it out. Most either mount the capacitor next to the battery, or next to the inverter, at either end of the HV bus. The most popular solution is to install fuses and the capacitor right at the start where HV comes out of the battery, sort of an add-on box that gets mounted on the original HV cable coming out of the battery. This is also a good place to step down the batteries thick DC cabling (Often 25-50mm²), down to a more manageable 10mm²

Example of capacitor integrated at point where wire gauge is reduced, inside exclosure:

![image](https://github.com/user-attachments/assets/c1b0c422-e0db-43bb-825e-ee71174ca28f)


## Software setup

> [!NOTE]  
> If you intend on using BYD-CAN with the BMW i3, the battery needs to be on a separate CAN bus. The BMW i3 is using the same CAN IDs as BYD do, so if you try to run them both on the same bus the IDs will collide and values get interpreted wrong

## Troubleshooting tips

| Problem | Suggested fix |
| :-----: | :---: |
| Contactors not closing | Check that capacitor is seated between HV+ and HV-. Check that negative and positive are not accidentally shorted together |
| Event "Error: Battery interlock loop broken. Check that high voltage / low voltage connectors are seated"  | Check that both interlocks are OK. 1. The High Voltage needs to have the two small HVIL wires joined together near the orange connector. 2. The Low Voltage connector also needs to have pin 6 and 12 connected via a 33 Ohm resistor. If you are doing the pins yourself, make sure they are seated all the way. |

## Example completed setup
Fronius Gen24 with 2x BMW i3 batteries in [double battery mode](https://github.com/dalathegreat/Battery-Emulator/wiki/Double-Battery)

![image](https://github.com/user-attachments/assets/605dd84c-bf70-4ab2-a039-ff2856c0cfbd)

i3 94Ah with Sofar inverter

![image](https://github.com/user-attachments/assets/e53c5d88-26cf-4075-a647-d3b5e78fda7a)


