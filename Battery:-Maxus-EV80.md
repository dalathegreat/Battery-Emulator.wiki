> [!CAUTION]
> Working with high voltage is dangerous. Always follow local laws and regulations regarding high voltage work. If you are unsure about the rules in your country, consult a licensed electrician for more information.

## Battery general info
Note! The EV80 battery does not contain any contactors or shunt. This means there is no way to control the battery, and the battery does not keep track of SOC% in any way. This is handled externally on the EV80 vehicle. Due to this, you will need to fit an aftermarket BMS onto the battery to use it, for instance the RJXZS BMS.

- Maxus EV80

<img width="795" height="692" alt="image" src="https://github.com/user-attachments/assets/85aae160-206d-4e85-9531-3e557227295b" />

## Battery overview

<img width="1333" height="697" alt="image" src="https://github.com/user-attachments/assets/ed13e82a-ce69-4ed3-8c56-6ba49d4b528f" />

Left to right,  Low voltage connector, service disconnect switch, high voltage connector

## Low voltage wiring

Apart from the HV plug, the BMS has two plugs "A" and "B", A seems to be responsible for charging, B for everything else.
Service manual wiring attached, (PT CAN = PowerTrain CAN):

<img width="447" height="367" alt="image" src="https://github.com/user-attachments/assets/3d47cf3d-8763-471e-a222-615e2539e93a" />

Other BMS connections
<img width="1542" height="645" alt="image" src="https://github.com/user-attachments/assets/da2eab9e-3c1f-4f56-8f1a-c51781dfc7cb" />

The battery has an interlock on Connector B that needs to be shorted
<img width="583" height="518" alt="image" src="https://github.com/user-attachments/assets/e36ccdf4-4171-4a8b-9f04-5cf5f125493a" />

### How do I connect the battery to the Battery-Emulator?
TODO
- Connector B: Pin 3 to Pin 2 to satisfy interlock detection

The cables are labelled in Chinese

<img width="1098" height="805" alt="image" src="https://github.com/user-attachments/assets/264b841e-327f-4860-9cc6-543090e032ae" />

<img width="1095" height="588" alt="image" src="https://github.com/user-attachments/assets/f2aff619-b6f5-416b-8e3c-b615fac02015" />


## High voltage wiring
Cable for heater?

<img width="974" height="372" alt="image" src="https://github.com/user-attachments/assets/8fe3d85f-d52c-457b-9a3f-5adabc5bef55" />

