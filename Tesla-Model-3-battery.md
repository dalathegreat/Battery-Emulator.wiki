# Wiring up a Tesla Model 3 battery

## Which packs work?
The Tesla Model 3 packs have very many hardware/software revisions. Due to this it can be hard to know if a certain battery is compatible (or requires extra work with precharge / HVIL). Here is a list of packs we have used successfully:
* 2019 RWD
* 2022 RWD - China manufactured pack - LFP cells - Part number 1666969-00-C
* ? (feel free to add specs of known working packs)

## Part numbers for Tesla Model 3 batteries
Incase your battery is missing some wires/fuses, here are the OEM part numbers and purchase links. Do note that it might be cheaper to source from your local scrapyard!
|  Product | Part # | Purchase Link |
| :--------: | :---------: | :---------: |
| Pyrofuse | 1064689 106469-00-J 1064689-00 10646900J 1064689-00 | https://www.amazon.com/dp/B0CBRQJL7B?psc=1&ref=ppx_yo2ov_dt_b_product_details |
| HV connector | 1109000-00 | https://stock-tesla.com/en/1-asyhv-harnrdum3-1109000-00-d |
| X098 connector | 6189-7077 13 Pin Sumitomo Sealed Female | https://www.aliexpress.com/item/1005003491557509.html?spm=a2g0o.order_list.order_list_main.11.21ef1802JIEhLs  |


## High voltage wiring
Here is a simplified picture for the high voltage wiring on the Tesla battery. Depending on if your battery has the pre charge system (PCS), or not, the wiring varies
![bild](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/26695010/cbbc8b2d-3761-45db-b3cf-d3b60cb57834)
![bild](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/26695010/6b7d9115-b94d-4dbb-82a0-402989a7aa13)

⚠️ Please note that the non-PCS version is much more dangerous if handled incorrectly. Manually precharging the circuit is very dangerous, since it requires redistributing 400V during the procedure ⚠️ If possible, try to opt for a battery that has the PCS intact.

Please note that the 1000uF cap can be installed inside the battery housing (aka penthouse). The capacitor needs to be 1000uF/600V. Without the capacitor, the battery will not allow the internal battery contactors to close.

The blue wire shown is actually positive connection to the extra capacitor and is connected to the same location as the red wire shown here, which in this case also goes to the positive of your load or inverter.   If you're using the Tesla HV connector connected outside the pack then your load or inverter will be connected to that HV connector and you will only connect the capacitor to the bolt points shown.
![alt text](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/blob/main/Images/Tesla_capacitor.jpg)

## Low voltage wiring
The X098 connector has a few connections itself, scroll down to see where the pins should go.
If you want to run with the penthouse lid open, ground has to be connected to the two boltholes on each side of X098.
![alt text](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/blob/main/Images/Tesla_X098.png)

The connector above will need the following connections...(apart the grounding of the holes if the lid is open)

* Pin 1 and 3 - 60  Ohm resistor between these pins on RWD(68also works), 120 Ohm on AWD packs
* Pin 8 and 18 - To +12V
* Pin 9 - GND 
* Pin 16 and 15 - To LilyGo CAN-H and CAN-L

Make sure to also hook up 12V to the two screws close to the X098. Some new Tesla packs might be 16V, but if you use a fully charged lead acid battery, which sits at 13-14V, it should be enough!
![alt text](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/blob/main/Images/Tesla_battery_conn.jpg)

## High voltage interlock circuit (HVIL)
The Tesla battery contains pyro and glass fuses that can be broken if the battery comes from a crashed vehicle. For testing purposes, temporary copper cables can be used, but remember to install a proper fuse later on! The battery has many High Voltage InterLock (HVIL) checks on each high voltage connector. These HVILs need to be jumpered incase you are not using the original connectors, otherwise the battery wont start. There is a big plate covering the high voltage components, called the "penthouse".

Below is the HVIL for the AC connector, jumper location is shown (not the actual jumper itself).
![alt text](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/blob/main/Images/Tesla_hvil_ac.jpg)

With the penthouse lid open, there are jumpers for the two HV-connectors. In this picture, the pyro fuse has been removed and replaced with a copper cable and a jumper.
![alt text](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/blob/main/Images/Tesla_hvils_and_pyro_fuse.jpg)

## HVIL issues on some packs
There seems to be many hardware and firmware revisions of the Tesla Model 3 battery. Not all batteries will allow for contactor closing easily. Incase you run into a battery that cannot close contactors, you might have to tweak some resistor values between pin 1 and 3

An alternative way is to solder 2 wires on the back of this PCB board:
![bild](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/assets/26695010/31fd5fd6-4a6e-4397-92ad-6a149c6b5b23)
The downside of this is that you will never have any shutdown incase a high voltage cable gets unplugged while the system runs. Do not go for this method if possible!
