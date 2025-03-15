# Dacia Spring / Renault K-ZE ( CMFA-EV platform )

The Dacia Spring Electric (27.4kWh) / Renault K-ZE (26.8kWh), are both vehicles in the CMFA-EV platform. 

The following Chinese EVs also share the same CMFA-EV battery platform, and are also compatible with this integration
* Venucia e30
* Aeolus EX1
* Dongfeng EV EX1 
* Dongfeng Nano Box

These batteries are 72S, with an operating voltage range of approximately 216 to 302 VDC

![image](https://github.com/user-attachments/assets/78f6bc04-5deb-4018-a675-4b6f7e8a1144)

## Wiring diagram, Low Voltage

The battery contains a terminating resistor. The LV connector on the battery has the following pinout:

![image](https://github.com/user-attachments/assets/9d803be3-c63c-4ffd-b9b2-0353376abeb1)

The pin numbering is engraved on the LV connector

![image](https://github.com/user-attachments/assets/e4a1b27a-2bc4-4510-8042-c181663d7c10)

## Compiling the software
Enable the `CMFA_EV_BATTERY` option in USER_SETTINGS.h
