> [!CAUTION]
> Working with high voltage is dangerous. Always follow local laws and regulations regarding high voltage work. If you are unsure about the rules in your country, consult a licensed electrician for more information.

# What is isolation monitoring?

## Isolation monitoring inside an EV battery
All EVs have some form of isolation monitoring. The vehicle/battery constantly checks the isolation resistance between the HV+ to chassis ground, along with HV- to chassis ground. If a high voltage leak is detected, the vehicle will set a fault code, and if the leak is severe it will halt the operation of the vehicle.

See this excellent Youtube video explaining isolation resistance on EV side: https://www.youtube.com/watch?v=00eEj_EgMas

## Isolation monitoring on solar inverter side
All solar inverters perform isolation monitoring. The inverter keeps track of PV panel strings, and if these leak high voltage DC to protective earth, error codes are set. The solar inverter also keeps track of HV Battery, and if either HV+ or HV- is leaking towards protective earth, error codes are set and operation might be halted.

## Issues when both are active at the same time
When re-using an EV battery for stationary storage, both the EV battery and solar inverter might attempt to monitor isolation at the same time. Most of the times this works just fine, and you get a quite overkill isolation monitoring setup.

Sometimes this does not work so good, and depending on the type of inverter hardware topology you are using, often the EV battery will incorrectly interpret the inverter leakage test as an actual leakage! To further complicate things, the EV battery may work perfectly with one type of inverter, but exhibit this problem with another inverter. This is really bad, since it will lead to contactor opening.

### Contactor opening
Telltale signs of an issue might be that the battery runs fine for a few seconds/minutes, but then instantly opens contactors. This has been noticed on many EV platforms, for instance the Stellantis ECMP is notorious for opening contactors if battery detects leakage.

To get around this issue, users have experimented with disabling the isolation monitoring on the battery side, either via software mod or hardware mod.

#### Disabling isolation monitoring via software
It is very rare to be able to do this, but for instance on the "Stellantis CMP Smart" platform, we are able to via CAN command the battery to not perform any type of insulation testing. This avoids any issues when using the battery in stationary storage mode. No other EV platform has been cracked as well as this one!

#### Disabling isolation monitoring via hardware
Another way to get around this issue is to break the battery BMS way of performing isolation monitoring. This can involve isolating the BMS from the ground plane, clever connection of PE wiring, using galvanically isolated CAN wiring setups etc. See each batteries Wiki page for more info on any potential workarounds needed. [Example of ECMP platform, disabling isolation check via HW mod](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Stellantis-eCMP-(Citroen,-DS,-Opel,-Peugeot)#disabling-isolation-monitoring-via-hw-modification)