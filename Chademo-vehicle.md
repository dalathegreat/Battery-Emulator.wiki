# Safety note 
NOTE ⚠️ The entire Battery-Emulator project focuses on re-using EV batteries for stationary storage. The following support page for Chademo connection to battery in-vehicle is only to be used for emergencies, where the grid is down and you need backup power. It is not intended for daily usage, the following info is ONLY for emergency situations! ⚠️

🔥 The Chademo connection requires a genuine Chademo cable. This is to prevent electrical shock to the person plugging in the vehicle. Using 3d-printed parts where you are close to 500VDC is potentially lethal 💀 Do not use anything other than a genuine connector! Be mindful that there is inherent risk to the rest of the vehicle if not wired correctly, and that you as the vehicle owner assume that risk. Do not attempt on a vehicle you do not own. Genuine connectors known to work will be listed below.

## Supported Chademo vehicles
Chademo vehicles v1.0 and forward are OK for V2X. Please note that the 2011-2012 Nissan LEAF is a Chademo v0.9 vehicle, and does not support V2X.

## Connection diagram
NOTE ⚠️ Use only OEM Chademo cables. Do not compromise your safety by using a 3d-printed connector. 
* Connect pin 8 (CAN-H) to LilyGo CAN_H
* Connect pin 9 (CAN-L) to LilyGo CAN_L
* Connect pin 5 (HV-) to inverter -
* Connect pin 6 (HV+) to inverter +
* Connect pin 1 to Ground (for 12V supply)
* Pin 2/10/7/4 should follow activation sequence for Chademo (TODO add this info here)