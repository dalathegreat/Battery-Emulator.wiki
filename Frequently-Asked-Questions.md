If you have a question about this project, the answer may be here. If not, add it to this document with a `pending` note

## Why don't you use a relay for the A/B/C/D switcher?
This project is still in development and is currently at the proof of concept stage. This is a sensible suggestion, it just hasn't happened yet. Feel free to spec and build one, then open a PR to add to the repo!

## Which inverters are supported?
The inverter needs to be a BYD HVS compatible inverter. A quick internet search will return [likely models](https://www.bydbatterybox.com/uploads/downloads/BYD%20Battery-Box%20Premium%20HVS&HVM%20Compatible%20Inverter%20List-V2.10-63d76b3b31b89.pdf). Currently it has been tested on Fronius Gen24 Plus inverters, and a few SunGrow inverters.

## Could I use this project to use my Leaf battery without removing it from the car?
While technically you could potentially make this work over the CHAdeMO connector, finding a suitable connector is prohibitively expensive. For the price of a Chademo connector alone, you can purchase ~10kWh of stationary storage! The [scope of this project](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/issues/7) is battery reuse outside of a vehicle.

## Can I buy this as an off-the-shelf unit?
No. This is a DIY project to enable battery reuse. It should be done by competent individuals who understand the risks involved with HV batteries.

## What batteries are supported?
* Leaf 24kwh and 30kwh - tested as working
* Some progress has been made towards using Tesla Model 3 batteries
* Work to support Renault Zoe batteries is ongoing
* See [Home](https://github.com/dalathegreat/BYD-Battery-Emulator-For-Gen24/wiki) for more.

## For the Leaf data connector, do you have a 3d printable plug suitable for use with the current SSR precharge/contactor setup?