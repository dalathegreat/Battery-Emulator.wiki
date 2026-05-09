> [!CAUTION]
> Working with high voltage is dangerous. Always follow local laws and regulations regarding high voltage work. If you are unsure about the rules in your country, consult a licensed electrician for more information.

### Volkswagen MEB battery platform

> [!IMPORTANT]  
> The MEB batteries do not have any precharge resistors built in. They need to see actual battery voltage on the high voltage terminals before the battery can turn on contactors. Due to this requirement the MEB batteries are harder to re-use compared to most EV batterypacks. To achieve this, a standalone lab PSU or high voltage isolated boost converter can be used to generate the high voltage needed to start the battery.

***
This platform is used across the brands of the Volkswagen Group (VW/ŠKODA/CUPRA/AUDI).
It is composed of cell modules, cell management controllers, battery management system and some auxiliary components (pyrofuse, fuse, current measuring, contactors, etc.).

The capacity of the battery is determined by the number of modules. Each module has a capacity of 6.85 kWh. The chemistry is NCM712
* 7 modules (2p12s) – 48kWh - 84cells in series
* 8 modules (2p12s) – 55kWh - 96cells in series
* 9 modules (2p12s) – 61kWh - 108cells in series
* 12 modules (3p8s) – 82kWh - 96cells in series

The MEB platform includes the following vehicles:

- Audi Q4 e-tron (2021–present)
   - Audi Q4 Sportback e-tron (2021–present)
- Audi Q5 e-tron (2021–present)
- Cupra Born (2021–present)
- Cupra Tavascan (2023–present)
   - Volkswagen ID. UNYX (2024–present)
- Ford Explorer EV (2024–present)
- Ford Capri EV (2024–present)
- Škoda Enyaq iV (2020–present)
   - Škoda Enyaq Coupé iV (2022–present)
- Škoda Elroq iV (2025-present)
- Volkswagen ID.3 (2019–present)
- Volkswagen ID.4 (2020–present)
   - Volkswagen ID.5 (2021–present)
- Volkswagen ID.6 (2021–present)
- Volkswagen ID.7 (2023–present)
   - Volkswagen ID.7 Tourer (2024-present)
- Volkswagen ID. Buzz (2022–present)
   - Volkswagen ID. Buzz Cargo (2022–present)

Lots of useful info at batterydesign.net: [MEB](https://www.batterydesign.net/volkswagen-meb-battery-pack-id-family/) and [ID4 82kWh](https://www.batterydesign.net/vw-id-4-82kwh-battery/).

## Testing battery before purchase
You can test a battery before buying it, with a simple LilyGo+CANFD add-on board. With this setup, you can see if the battery is in crashed mode (blown pyrofuse). Explained in this Swedish video (use english subtitles) https://www.youtube.com/watch?v=PsB-5heAPhg

For even more info on the MEB battery, you can get ODIS to read out full error registers

## Software configuration
For this battery type, use the option called "Volkswagen Group MEB platform via CAN-FD" under the "Battery Protocol" setting

<img width="584" height="74" alt="image" src="https://github.com/user-attachments/assets/8c590cd1-39af-4134-a37a-634c33abd667" />

## LV connector

![MEB_connector](https://github.com/dalathegreat/Battery-Emulator/assets/166173233/9c84a1bc-9cde-47c7-a47b-0a484e8a7624)

For communication with the battery, slot C must be used. 
For this purpose, either an existing connector can be used or the new one must be purchased.

![Slot_C_female](https://github.com/dalathegreat/Battery-Emulator/assets/166173233/49a4ab06-c9c7-477e-99b5-e3e0d976b126)

The original TE connector is restricted, no information will be given by TE, but it can be found via Aliexpress or Alibaba (some will arrive without terminals/receptacles, ask the seller up front). The easiest and quickest way to get the connector housing is to buy it as a spare part from a VAG dealer.
 
![5Q0973733A](https://github.com/user-attachments/assets/e9e3a3b6-62aa-420d-a08c-9b16484c30ed)

- Connector housing (complete spare part kit including connector cover etc. but without pins):
    TE-Part: 0-2315221-1 or 5-2315221-1
    VAG-Part: 5Q0 973 733 A
- Small pins 0.5x0.4mm: 1-2177909-1 (or 2177909-1)
- Large pins 1.2x0.6mm: 7-1452671-1
- 3D printed cover for the connector [meb_CAN_cover_v1.zip](https://github.com/user-attachments/files/19849815/meb_CAN_cover_v1.zip)

The pins can also be requested directly from TE.com as (free) sample.

## HV connector

![MEB_connector_description](https://github.com/user-attachments/assets/bea70acd-e8af-4952-a188-0b9aba549d59)

The connector marked 'AC Charger' is wired in parallel to the 'motor invertor' port. The DC-charging port has it's own contactors.
- 3D printed cover for the AC Charger port [MEB-Cover_for_internal_Charger.zip](https://github.com/user-attachments/files/27005556/MEB-Cover_for_internal_Charger.zip)

Cable partnr for the inverter connector : 1EA971015T or or 1EA971015AA or 1EA973732X

If reusing cables from a donor car:
- Cable to the DC charge port: 70 or 95mm<sup>2</sup>
- Cable to motor invertor: 35 or 50mm<sup>2</sup>
- Cable to onboard AC charger/airco/ptc etc.: 6mm<sup>2</sup>
- 3D printed cover for the CCS or Inverter connector [MEB-Cover_for_inverter_or_CCS.zip](https://github.com/user-attachments/files/26513415/MEB-Cover_for_inverter_or_CCS.zip)


## Wiring details


![Slot_C_pin_description](https://github.com/user-attachments/assets/d55c3da2-6c3f-489a-b78c-4484641bd173)
![Slot_C_details](https://github.com/dalathegreat/Battery-Emulator/assets/166173233/36f68cae-005d-40f2-ab2d-bfe0b73af91b)
![Wiring example](https://github.com/user-attachments/assets/576db0f5-2b4d-4e7a-aae9-9ae7264e27ab)

An AWG24 ethernet cable seems to work well. One pair for CAN, one for Pilotline, two pairs for 12V, where I crimped two wires together on pin 1 for GND.

For the 12V a 30W power supply has been found to work ok, the BMS draws around 21W.

Note on wiring size: Using 1 strand of a pair for +12VDC, ignition and GND also seems to work but has a maximum allowable length of <10 meter. If going longer you will experience problems closing the contactors, this failure to close contactors will NOT show up in ODIS as an error. It might be possible you hear 1 contactor close, but it will open again as the voltage drop will be to big when the BMS tries to close both contactors.

### Important information
The battery control unit uses **CAN-FD** for its communication !!!

If CAN communication is lost, contactors open right away (Nice safety feature!)

The Pilotline circuit needs to be closed, without this connection, the control unit will not allow the contactors to be closed. It is therefore necessary to connect pins **16** and **22**.
If this Pilotline circuit is broken, the Battery-Emulator raises an event.
The KL30C message on the "More battery info" page shows the status of the ~~+12VDC ignition~~ service disconnect input (pin C5). This needs to be high (12VDC) to allow the battery to operate.

Another requirement from the BMS, it evaluates the presence of voltage on the external terminals of the battery before closing the contactors. Under normal circumstances in the car, the main inverter starts generating the actual voltage (depending on battery model and SOC, 300-450V) from the 12V battery. The battery controller detects this external voltage, if it is close enough (within a few volts), and if everything else is OK, the battery is switched on. This is to prevent arcing of the contactors, an alternative to precharge resistor. The same approach is required when the battery is outside the car and you want to turn it on. You need an external voltage source that connects to the battery terminals (output to the motor inverter) and puts the same voltage of the battery on those terminals to within a few volts. Then it is only possible to switch on the battery by command via the CAN bus. For info on high voltage sources, see [this page](https://github.com/dalathegreat/Battery-Emulator/wiki/High-Voltage-source).

You can check if your battery fulfils the required preconditions, by opening the "More Battery Info" page. This is what a functional battery looks like, with the contactors ON

<img src="https://github.com/user-attachments/assets/6f33fab1-0b2c-47cf-935d-17e0c3ef423b" alt="Status">

### Hardware list
- Lilygo TCAN / Stark CMR module, see main wiki page
- CANFD addon board, see: [CANFD addon wiki page](https://github.com/dalathegreat/Battery-Emulator/wiki/CAN%E2%80%90FD-add%E2%80%90on-(MCP2518FD))
- A high voltage boost convertor, eg. the HIA4V1, see above
- Low voltage connector + pins, see above
- 12V power supply, eg. Meanwell HDR-30 12V
- High voltage connector+cable, see above for options
- High voltage DC circuit breakers + eg. din rail clamps to go from 50mm2 to smaller diameter wire (if using the motor invertor connector)
- Nice-to-have: Emergency/maintenance shutdown button, preferably protected against accidental turn on with a lock [Eg one of these](https://nl.aliexpress.com/item/1005006825289029.html)

NOTE: For beginners it is much easier to use the Stark CMR with this battery, compared to the LilyGo boards.

### SW settings example

Stark CMR based, automatic precharge enabled.
<img src="https://github.com/user-attachments/assets/2ade5acd-064a-4ef9-bd4f-243b2f7b8195" />
<img src="https://github.com/user-attachments/assets/938e5d79-0e55-4443-b090-cfd0108ecc8d" />


### Strange behaviors
#### Pilotline does not function as expected:
- Disconnecting the pilot line before turning the battery on results in contactors not closing
- Disconnecting the pilot line when contactors are closed, only results in 'HVIL status: Open!' but contactors stay closed  (pilotline alone is therefore not suitable for emergency shutdown)
- In all cases the pilotline bit in 0x5A2 does not change.

Alternative option may be to remove 12V from T30C (service-disconnect), which directly results in contactors opening.

#### AUTOMATIC_PRECHARGE_FAILURE
At startup, the HV init process starts, and the pre charge relay is activated. Incase precharge fails for some reason (cabling issue), the pack can log P0C7800 , and BE logs AUTOMATIC_PRECHARGE_FAILURE, which can be recovered this way:

- Remove power from full system (BE and battery 12V)
- Open precharging breaker, which disconnects the HIA4V1 from the battery
- Add power again, system tries to start precharging but fails -> BE gives AUTOMATIC_PRECHARGE_FAILURE
- Remove power from full system
- Reconnect precharging
- Re-apply power
- The BMS is in error state which required ODIS to reset -> Precharge Time Too Long P0C7800
- After clearing this via ODIS it works again normal

### Info for specific inverters
#### Solax G4
Set the following Solax settings to get the battery to work

NUMBER_OF_MODULES 8
BATTERY_TYPE 131

# Unlocking a MEB battery

## Steps: 
1. Communicate to battery and identify issues
2. Physical repair battery 
3. Built and connect ODIS via bridge
4. Battery unlock procedure


## Tools:
  * T25 Torx to open metal cover
  * 24mm (?? check size) socket wrench
  * T27 isolated Torx
  * Personal protection
  * Additional Lilygo flashed with SW: [ODIS relay](https://github.com/dalathegreat/Battery-Emulator/archive/refs/heads/feature/ODIS-relay.zip ) (Adjust AP name if you already have the same name)
  * CANFD interface (remove 120Ohm resistor R2 and R3)
  * Windows 10 laptop with ODIS installed
  * VAS 6154 dongle or clone

## Procedure:
### Battery issues that can be unlocked
> **Crash locked:**
> On the "More Battery Info" page the error "BMS fault emergency shutdown" has the state "Active!"

> **Welded contactor locked:**
> On the "More Battery Info" page the error "Welded contactors" has the state "At least 1 contactor welded"


## Clearing Crash log from MEB using ODIS V25:

1. First go to Self-diagnoses, ODIS will try to detect the VIN but it will fail. This can take some time just wait. When it does fail you can add a VIN. Any VIN shut work: WVGZZZE2ZPE010564 then Start OBD to launch ODIS.
<img width="1910" height="1036" alt="image" src="https://github.com/user-attachments/assets/865ebd43-63a2-49e9-afd6-a6d1e3d7548c" />

2. After starting ODIS you get this screen where you can select the the vehicle.
<img width="1917" height="1033" alt="image" src="https://github.com/user-attachments/assets/74bb9f76-bc7d-4b1f-8eca-f6d240f9ab93" />

3. We need to access 008C just double click it.
Sometimes this will throw a error, When it does just restart the ODIS gateway and continue.
<img width="1919" height="1034" alt="image" src="https://github.com/user-attachments/assets/6a299a41-8a1e-422b-8815-1d94ced097dc" />

4. When we have selected 008C we get the following screen.
<img width="1579" height="638" alt="image" src="https://github.com/user-attachments/assets/0bd3043b-5d76-48bf-8513-9813e75174a2" />

5. Here we can see the Crash log is active.
<img width="1918" height="1030" alt="image" src="https://github.com/user-attachments/assets/fe47df75-19b5-4d13-bc52-7757c085821f" />

6. Now we go to Access Authorization. And press the small green arrow.
<img width="1916" height="1034" alt="image" src="https://github.com/user-attachments/assets/44e0e327-e1e1-4c01-84d1-8a9c774c436c" />

7. To get access we use code 20103 and press implement.
<img width="1919" height="1028" alt="image" src="https://github.com/user-attachments/assets/1e191a7f-41ed-435d-a924-e9aa518e6600" />

8. Next up we change to basic settings and press the small green error again. Then we can start clearing the crash log memory.
<img width="1919" height="1029" alt="image" src="https://github.com/user-attachments/assets/e1cca77b-f3b6-4133-8222-15817d4f42ab" />

9. In basic settings we select DTC memory entry deletion trigger and move it to the right with the arrows in the middle. Next, we press next (Arrow on bottom right above red cross). again we press next on the page that follows
<img width="1919" height="1031" alt="image" src="https://github.com/user-attachments/assets/9ee8e91a-ae2e-4660-9344-80f51874420e" />

10. We see a load of entries but the one we need is the Crash signal. Just search for it and move it to the right. Only clear this one!
<img width="1919" height="1031" alt="image" src="https://github.com/user-attachments/assets/a95c5d02-1898-4b27-8c23-1b761a98dd45" />

11. Now press start and go back to DTC Memory by the small arrow top right.
<img width="1919" height="1031" alt="image" src="https://github.com/user-attachments/assets/15e6d950-a76b-4ea7-a592-aa8d071e1535" />

12. Finally, to clear out the crash log press OBD-System and Oke on the next screen.
<img width="1918" height="1028" alt="image" src="https://github.com/user-attachments/assets/bef26bff-239a-4c6a-99cf-dc1c095bd47c" />

13. If all went successfully we shut see no more crash log after pressing Update NOW
<img width="1919" height="1038" alt="image" src="https://github.com/user-attachments/assets/e56afa3d-c365-452d-ab5a-7af52f3a0f5e" />

### Battery disassemble, and replace pyrofuse steps

1: Remove all little torx screws around the top. There are many, so kame use of a electric impact srewdriver. (TX20)
<img width="3000" height="4000" alt="20260509_092112" src="https://github.com/user-attachments/assets/3c084d0c-dcbc-40ca-8608-aeb619a974f6" />

2: Remove the larger big head bolts, coated in paraffin. (TX30) Remove the 4 big lug nuts (28mm). They are really tight. If you have a large impact, i'd advise on that.
<img width="3000" height="4000" alt="20260509_092547" src="https://github.com/user-attachments/assets/715322b3-ce8d-483e-8db7-f6085436c502" />

3: Remove the lid, so you can access the BMS and remove its orange protection cap. (its a loose fit, just grab it and lift the cap.)
<img width="3000" height="4000" alt="20260509_093624" src="https://github.com/user-attachments/assets/822ccc3a-7617-49d1-ae87-ccfe56e1a2e2" />

4: BMS top view
<img width="3000" height="4000" alt="20260509_093628" src="https://github.com/user-attachments/assets/7a0d5102-5553-4b16-84e5-27409443a4ac" />

5: Remove both high voltage bus bars, preferrably with insulated tools (TX30)
<img width="3000" height="4000" alt="20260509_093752" src="https://github.com/user-attachments/assets/d17ee0d3-133f-4973-b498-4b5ca4051e06" />

6: Pull the red lid up to unlock the connector and get it out of the BMS.
<img width="3000" height="4000" alt="20260509_093848" src="https://github.com/user-attachments/assets/560a51b0-e717-42e5-a113-d953c2aebafa" />

7: Push both sides of this connector and pull it up.
<img width="3000" height="4000" alt="20260509_093912" src="https://github.com/user-attachments/assets/279c376f-2349-428a-a3a7-77b6d02d364d" />

8: The black connectors just have a locking latch. Put them to the side and light pull to get them out. (mark them R and L to avoid swapping) The pyrofuse can be a bit stuck. just wiggle with a small srewdriver.
<img width="3000" height="4000" alt="20260509_094207" src="https://github.com/user-attachments/assets/a28feadd-42cc-47d7-8698-468ca3c4ee95" />

9: Loosen all 4 long boths in the corner of the BMS. Loosen the 4 black bolts of the bussbar. Put a small screwdriver under the BMS in order to loosen the adhesive thermal paste, and push it as far to the back as possible to create space for the bussbar.
<img width="3000" height="4000" alt="20260509_094232" src="https://github.com/user-attachments/assets/e9712991-8910-400c-b903-a5ac78bb704b" />

10: When you know, its easy. Spoiler: lift the bussbar vertically and lift it. :)
<img width="3000" height="4000" alt="20260509_094426" src="https://github.com/user-attachments/assets/0418c87c-0146-4c06-98cc-cc98c909ac31" />

11: All clear to take it out
<img width="3000" height="4000" alt="20260509_094437" src="https://github.com/user-attachments/assets/48cb4e34-5526-47b5-98d7-7d4b24b32c92" />

12: There are small locking hooks on the left and the right. Push them in with a screwdriver while you pull upwards. You can put a screwdriver on the corners to push the lid up. (keep the locking hooks in your line of attention! )
<img width="3000" height="4000" alt="20260509_094604" src="https://github.com/user-attachments/assets/26de8d16-d247-4bad-9dd7-8e627331a7fb" />
<img width="3000" height="4000" alt="20260509_094607" src="https://github.com/user-attachments/assets/3b64b611-790c-46a6-9f1e-21e9b7131497" />

13: Opened
<img width="3000" height="4000" alt="20260509_094639" src="https://github.com/user-attachments/assets/21319934-d6f9-4e98-aa70-adb8e9cf44a6" />

14: The cu
<img width="3000" height="4000" alt="20260509_094649" src="https://github.com/user-attachments/assets/6184b7f5-1774-47e3-b2c2-79cbf99c02ec" />
lprit: defective pyrofuse.

15: When disassembled, measure your pyrofuse. There are 2 dimensions: one 83mm long and one 85 mm long. Holes of 7mm at 63 vs 70mm heart to heart. I used a nickeplated grounding bar of 20mm wide and 6mm thick, capable of 360 amps.
<img width="3000" height="4000" alt="20260509_094727" src="https://github.com/user-attachments/assets/fca20d17-4eec-479f-b6a4-fc5c441d3fff" />
<img width="4000" height="3000" alt="20260509_094734" src="https://github.com/user-attachments/assets/6909d0ee-4706-41be-8a16-2d9dc7971ddd" />
<img width="4000" height="3000" alt="20260509_094736" src="https://github.com/user-attachments/assets/379099d5-0e36-4abe-9f6c-b4c2ae291d84" />

16: Note the differences
<img width="4000" height="3000" alt="20260509_095023" src="https://github.com/user-attachments/assets/bda2319b-c41c-496a-b3c8-ffec296b7c2e" />

17: try to recoup the pins of the pyrofuse.
<img width="4000" height="3000" alt="20260509_100746" src="https://github.com/user-attachments/assets/a7296d59-58b0-4da2-91dc-d90b6189ddbb" />

18: Bussbar in place
<img width="3000" height="4000" alt="20260509_105037" src="https://github.com/user-attachments/assets/f06f3cff-6db1-4840-bbb6-44a971a8a956" />
<img width="3000" height="4000" alt="20260509_105039" src="https://github.com/user-attachments/assets/f2041e8e-2493-4659-8e38-af161e96e3d8" />
<img width="3000" height="4000" alt="20260509_105041" src="https://github.com/user-attachments/assets/17d4d68d-b7ee-4884-916a-bdcf61d972ba" />
<img width="4000" height="3000" alt="20260509_105110" src="https://github.com/user-attachments/assets/f3fe03af-ca64-4b7c-b8d6-f6aaebd732e6" />

19: close it up
<img width="3000" height="4000" alt="20260509_105329" src="https://github.com/user-attachments/assets/4b901484-d390-47c4-8c4b-b77a1191d985" />

20: the recouped pins connected to a 2,7 Ohm resistor, isolated with schrinktube
<img width="4000" height="3000" alt="20260509_130711" src="https://github.com/user-attachments/assets/fc9087bd-9cda-46c8-8a69-770031a99312" />

21: install it on the pyrofuse connector
<img width="3000" height="4000" alt="20260509_131021" src="https://github.com/user-attachments/assets/4907af76-1150-4746-997d-95b3147659ff" />

22: Put a schrinktube on the connector and resistor so it cant come loose.
<img width="3000" height="4000" alt="20260509_131102" src="https://github.com/user-attachments/assets/43b55864-6634-4ed6-b987-30f0855f45ba" />
<img width="3000" height="4000" alt="20260509_131104" src="https://github.com/user-attachments/assets/f394943a-0943-4063-93b8-65c10be000c0" />

23: install everything in reversed order. Dont forget the cable ties to keep it all in place.
<img width="3000" height="4000" alt="20260509_131517" src="https://github.com/user-attachments/assets/3b0dd885-c866-48bf-8506-6c24a8cc2166" />

24: Install the 2 high voltage bussbars. Dont be afraid of a little protest; its charging the capacitors and electronics. (be very careful though! High voltage DC is really not to be joking with!)
<img width="3000" height="4000" alt="20260509_131602" src="https://github.com/user-attachments/assets/d8b54d72-1ecd-4925-9dff-91a265cf5208" />

25: Put the orange cap on, and assemble the lid again. (i'd advise on testing first.)
<img width="4000" height="3000" alt="20260509_131611" src="https://github.com/user-attachments/assets/54ef0f53-0d97-4320-a1aa-63bfd925bc7d" />


Good luck, and have fun with your beautiful battery!!



### Battery repair procedures

> [!CAUTION] 
> When disconnection the BMS (battery internal), the repair manual specifies a specific order of disconnection!
> Failing to do this can trigger the pyro fuse!!! Make sure to follow the correct procedures when performing internal repairs to the battery, service manual is avaiable.
>> 1.  First remove any external connection to the battery (Motor/inverter, AC-charging, DC-charging and data conneciton). 
>> 2.  Then remove the orange busbars connection to the positive and negative connector/contactor blocks. 
>> 3.  After this split the pack in 2 by removing the small orange busbar at the end of the pack. 
>> 4. Finally the BMS can be disconnected.
>> Reconnection happens in reverse connection.


Welded contactor: Test contactor and check if welded. If needed replace contactor.

Todo: add contactor part numbers

Pyro fuse: Replace pyro fuse options
   * New pyro fuse (todo add typenumber)
   * Normal fuse, like (todo add typenumber) and 2.5ohm resistor to BMS connection (can replace external fuse)
   * Jumper bridge (diy) and 2.5ohm resistor to BMS connection (external fuse still required)

![Pyrofuse](https://github.com/user-attachments/assets/b5b18ffb-5c67-42a6-841a-34c4626a02bd)

There are 2 different length of pyrofuses used 63mm and 70mm! (screw holes center to center) (note: my pack only had 1 pyrofuse...)

63mm center to center -> 9j1915463a
70mm center to center -> 11k915463b (black one)
Genuine Volkswagen Sealant part nr: D454300H2 (blue sealant between the top cover of the battery)
Oval hexagon socket head bolt part nr: WHT009218 

### Lilygo ODIS setup
Below the connection diagram for the setup. When wifi AP's are used make sure both lilygo's have a different name.
Remove the 2 x 60 ohm resistors in series.

![image](https://github.com/user-attachments/assets/f89b8867-0ea4-469e-a510-28a08a5453f6)

### List unlock procedure
* Go to ODB
* Start diagnostics
* Manually insert VIN and car type
* Read modules
* Open Hybrid battery module
* Check errors
* Enable acccess via code 20103
* Basic settings, clear DTC that is needed (create list here)
* Enable acccess via code 20103
* Clear ODB memory

Check if error is gone via Lilygo

party time!

# Manually balancing a module

## Important information
The balancing of the modules is working and is automatically controlled by the BMS when there is a significant imbalance. It seems to only get activated during the charging cycle of the battery, but this needs to be verified by other users. If there is a significant imbalance when first buying the battery, it is easier to manually balance the battery first.

Depending on the type of battery pack you have, you need to make sure to buy the correct balancer as the supply voltage is different.

Module voltages:
* 8s3p module (82kWh) = ±33V
* 12s2p module (62kWh, 55kWh & 48kWh) = ±50V (OK for 48V systems)

For the 8s3p module you need to use the JK BMS B2A16S active balancer as it has a lower voltage range of 24V - 70V while the B2A24S (the standard one you find on the JK BMS website) has a voltage range of 40V - 100V. The B2A24S will not start up as the module voltage is out of range. While you can use a DC-DC boost module to make it work according to JK BMS, it becomes unnecessary complex as you don’t need the 24 cell balancer for either MEB module type.

For the 12s2p it doesn’t really matter which one you decide to use as the module voltage is high enough and within range of both of the balancers.

<img alt="JK_B2A16S" src="https://github.com/user-attachments/assets/39b559fe-46ba-4c40-8636-bc85b281a2c0"/>

## Making the connectors
Follow the guide on https://www.evcreate.com/using-volkswagen-meb-battery-modules/#connecting-bms

The white connector is the module connector for the 8s module, the black connector is the module connector for the 12s module.

Cut the wires of the blue/brown connector and solder them to the corresponding leads of the balancer. The wire of the last positive cell also needs to be connected to the PWR input of the balancer as well.

![20s-battery-writing-diagram](https://github.com/user-attachments/assets/91e7798b-3908-495a-af84-1c4a15b46b4f)



## Module lay-out
The battery modules follow the order they are plugged into the CMU modules. You can see the alternating brown, blue, … connectors indicating the module order. 

![MEB module order](https://github.com/user-attachments/assets/20c3c0bb-6b04-4774-914f-4783ee6f745f)

In this case cell 31, 33, 49, 65, 72 and 88 need to be balanced or module 4, 5, 7, 9 and 11.

<img alt="MEB_Cell_Monitor" src="https://github.com/user-attachments/assets/10c251b0-a392-459a-ae3a-f8f8bbaa32d7" />

## Steps
1. Charge the entire pack to 100% or until all of the cells are around 4,15V;
2. Split the battery pack in two by removing the middle connector in the back;
3. Remove all of the other orange module connectors. Make sure to follow the correct order as mentioned above;
4. Remove all the BMS connectors and unplug all of the module connectors (black/white);
5. Verify that all the modules are approximately the same voltage and connect them in parallel. Now all of the modules will start to equalize their voltage on module level. It is important that all of the modules have the same voltage before connecting them in parallel to prevent high balancing currents! You can used 1,5mm2 wire, the maximum current in this case was ± 5A. Make sure to not let the parallel wire touch anything else than the intended terminals!!! Connecting the modules in parallel is important to prevent the module that is being balanced to have a lower module voltage than the rest of the pack. The active balancer will actively move charge from one cell to another, but it is never a 100% efficient. By connecting the modules in parallel the balancer will balance the individual cells and the parallel connection makes sure all of the modules keep the same voltage.
6. Plug the balancer in the module that needs to be balanced. When first plugging in the balancer you need to configure the cell number and the maximum balancing current. DO NOT exceed 300mA!!! If the balancing current is too high you risk blowing the fuse inside the module, this cannot be repaired. Even though the B2A16S claims a minimum balancing current of 100mA, the settings don’t allow anything lower than 300mA;
7. Enable balancing and wait. The 120mV imbalance of cell 31 took about 8 days to fully equalize;
9. Reassemble the battery when finished, make sure the follow the torque specs when tightening the bolts ⬇️ 

<img alt="Torque specificaties MEB" src="https://github.com/user-attachments/assets/d8811fdb-efaf-4861-aa26-3e52fbb1c34e" />

Example of balancing current after connecting the modules in parallel ⬇️ 

![PXL_20251115_120208330](https://github.com/user-attachments/assets/80f3a70d-8802-4445-bff2-73a0727d1a29)


### Extra info
From safety testing, we have concluded that the MEB batteries will automatically open contactors if the temperature sensors inside the battery goes over 70*C. (We automatically write 0W allowed if temperature goes too high, but nice to know there is an extra layer of safety built into the MEB BMS)


