### What is this feature?
Double Battery means running two battery packs at the same time. This doubles the capacity of the system. 

### How does it work?
The batteries get connected in parallel. This means the voltage stays the same, but the capacity doubles.

#### CAN communication
If you are using LilyGo:
* The first battery connects to CAN on the LilyGo. 
* The second battery connects to an add-on MCP2515 chip connected via GPIO. [See this page for more info on how to set up Dual CAN.](https://github.com/dalathegreat/Battery-Emulator/wiki/Dual-Can-(MCP2515-add%E2%80%90on))

If you are using Stark CMR:
* The first battery connects to CAN1
* The second battery connects to CAN2