# Wiring up a Tesla Model 3 battery
The Tesla battery contains pyro and glass fuses that can be broken if the battery comes from a crashed vehicle. For testing purposes, temporary copper cables can be used, but remember to install a proper fuse later on! The battery has many High Voltage InterLock (HVIL) checks on each high voltage connector. These HVILs need to be jumpered incase you are not using the original connectors, otherwise the battery wont start. There is a big plate covering the high voltage components, called the "penthouse".

Below is the HVIL for the AC connector, jumper location is shown (not the actual jumper itself).
![alt text](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/blob/main/Images/Tesla_hvil_ac.jpg)

With the penthouse lid open, there are jumpers for the two HV-connectors. In this picture, the pyro fuse has been removed and replaced with a copper cable and a jumper.
![alt text](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/blob/main/Images/Tesla_hvils_and_pyro_fuse.jpg)

Next, the X098 connector had a few connections itself, scroll down to see where the pins should go.
If you want to run with the penthouse lid open, ground has to be connected to the two boltholes on each side of X098.
![alt text](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/blob/main/Images/Tesla_X098.png)

The connector above will need the following connections...(apart the grounding of the holes if the lid is open)

Pin 1 and 3 - I have a 68 ohm resistor here (should possibly be 60 ohm, but 68 works)
Pin 8 and 18 - To +12V
Pin 9 - GND 
Pin 16 and 15 - To LilyGo CAN-H and CAN-L

Make sure to also hook up 12V to the two screws close to the X098
![alt text](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/blob/main/Images/Tesla_battery_conn.jpg)

And finally, hook up the inverter + and -, and connect a capacitor (1000uF/600V works) to one of the HV connectors. Without the capacitor, the battery will not allow the internal battery contactors to close.
![alt text](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/blob/main/Images/Tesla_capacitor.jpg)

## HVIL issues on some packs
There seems to be many hardware and firmware revisions of the Tesla Model 3 battery. Not all batteries will allow for contactor closing easily. Incase you run into a battery that cannot close contactors, you can bypass the contactors to get the voltage out of the battery. The downside of this approach is that incase the battery reports a fault and requests shutdown, there wont be any mechanical disconnection of the battery