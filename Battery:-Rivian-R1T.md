> [!CAUTION]
> Working with high voltage is dangerous. Always follow local laws and regulations regarding high voltage work. If you are unsure about the rules in your country, consult a licensed electrician for more information.

## General battery info
The Rivian R1T comes in three different battery sizes. A checkbox means that an user has successfully used this battery.
- 105 kWh, x kg Lifepo4
- 135 kWh, x kg Samsung NCM ✅
- 149 kWh, x kg Samsung NCM

> [!WARNING]  
> If the battery pack is sourced from a crashed vehicle, the battery could be permanently locked. That means contactors will not turn on, and values will NOT update via CAN. Right now we have no way of unlocking a crashed battery, it requires assistance from Rivian. If the battery is not crashed, the contactors will turn on when the battery gets CAN data from the Battery-Emulator 

<img width="775" height="451" alt="image" src="https://github.com/user-attachments/assets/054867a1-af30-48c3-b2a0-657e7ef63b00" />

## Pinout Low voltage
The battery LV connector part number is **PT00051975** , and can be sourced via Ebay. 

- All red wires go to 12V, which should be 13.8V minimum, so using a lead acid battery that is being charged is recommended, alternatively a lab PSU providing enough amperage and voltage.
- All black wires go to GND
- All green/blue twisted pairs are CAN.
   - Battery CAN is unstriped green wire CAN-H, and blue wire CAN-L
   - Failover CAN is yellow striped green and blue
   - Platform CAN (this is the one we want!) is white striped green CAN-H and blue CAN-L (Connect this to Battery-Emulator)
- Light blue wire DO NOT CONNECT TO ANYTHING
- White whire DO NOT CONNECT TO ANYTHING

<img width="682" height="279" alt="image" src="https://github.com/user-attachments/assets/b3c34e24-fb85-44f0-9362-70ec8ccd7331" />

## High voltage connectons
The battery has a large amount of connectors available for tapping into the high voltage system. Some connections only have 3mm² wiring (OBC, EAC, DC/DC), others 95mm² internal wiring (FDU, DCFC). Due to this, it is recommended to use the largest connector

It can be sourced via Ebay, Part number **PT00001586-K**, wiring attached to it is fairly long. This connector plugs into for instance the DCFC port.

<img width="1267" height="521" alt="image" src="https://github.com/user-attachments/assets/5e191d0e-38a8-4a7f-b397-ed536bffcd3e" />

## High Voltage Interlock (HVIL)
The battery pack has a few HVIL loops that need to be seated. You can add jumpers on the connectors you are not using, so for instance if you use the DCFC HV connector, attach jumpers on all unused HV ports. Be careful also to isolate the connectors, so nobody accidentally touches them when the pack is in operation.