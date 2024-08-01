> [!CAUTION]
> Working with high voltage is dangerous. Always follow local laws and regulations regarding high voltage work. If you are unsure about the rules in your country, consult a licensed electrician for more information.


> [!IMPORTANT]  
> The EGMP battery platform cannot communicate over CAN. It only supports CAN FD!


Pinout on battery
![image](https://github.com/dalathegreat/Battery-Emulator/assets/128810834/1d56606e-12bf-4614-af20-1a6902c143ea)
![image](https://github.com/dalathegreat/Battery-Emulator/assets/128810834/3ea55e29-2f9c-4ffc-a8bd-760ef8c538c1)

Same as Kona(not final, we have not a working configuration)
![image](https://github.com/dalathegreat/Battery-Emulator/assets/128810834/9f06b424-6388-4876-8e7b-9b16536f0ac7)


Batterie Data (from Kia/Hyundai Service Manual)
![image](https://github.com/dalathegreat/Battery-Emulator/assets/128810834/3fbf2eb3-d95b-4469-bd30-177b0b295695)

Batterie BMU/CMU Info
![image](https://github.com/dalathegreat/Battery-Emulator/assets/128810834/8bde9eaf-88d7-4c64-93e5-9c8c5bc2d2b7)
![image](https://github.com/dalathegreat/Battery-Emulator/assets/128810834/080e79b7-0387-41cf-ac85-28bc0559590f)
![image](https://github.com/dalathegreat/Battery-Emulator/assets/128810834/1b6a7d9c-0701-43fa-82c7-eca76dbdee3a)
![image](https://github.com/dalathegreat/Battery-Emulator/assets/128810834/b4ef2aeb-7ba8-4979-b46b-0cee2df91a18)
![image](https://github.com/dalathegreat/Battery-Emulator/assets/128810834/e3ff382f-49c2-4de0-83b6-d6898a939cf4)


Images etc.

Similar thread: https://github.com/dalathegreat/Battery-Emulator/wiki/Hyundai-E%E2%80%90GMP-platform-(58.2-%E2%80%90-77.4-kWh)

***** This is a TEMPORARERY solution until we find the right commands to do so via Lilygo! ******
Please notify JorgenSeemann if you find any errors/improvements

The below "hack" will make the PRA to close the contractors. 
I have yet to see the SOC change, but it now shows Amp/Volt + battery charge/discharge status
Basically this is bypassing the BMS as the one for closing relays in the PRA (which close contactors). 
This "hack" just closes the contractors, thou it will also enable you to do so from lilygo if you have the relays for it (as it requires 12v!)
I found a polish website where they point to the relay connector - via their support I established that you need to supply 12v to the relay.
So to close relay/contractors you need to provide 12v to relay+ and 12v to relay-
The relay connector is located mid-front of the PRA (inside battery pack - be careful !!)
I peeled back the line cover and snipped the two wires to provide 12v to both! (better way would be the pins on lilygo to control some extra relays so the lilygo can actually open/close contractors via relay, wired into the PRA).
Pictures to show location below


![PRA1](https://github.com/user-attachments/assets/b65703f2-a1cc-462e-9123-054befd0788f)
![PRA2](https://github.com/user-attachments/assets/9238fd5e-8062-4a64-8d0a-9c2286d510ec)
![Connector1](https://github.com/user-attachments/assets/02d754a4-9b24-41f9-8c0b-0dcf9410ec69)
![Connector2](https://github.com/user-attachments/assets/4a566259-4065-49ec-90ca-8cf9378e03af)
