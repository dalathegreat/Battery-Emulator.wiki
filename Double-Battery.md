### What is this feature?
Double Battery means running two battery packs at the same time. This doubles the capacity of the system. Incase you need more energy than one EV pack can provide, this functionality is for you.

### How does it work?
The batteries get connected in parallel. This means the voltage stays the same, but the capacity doubles.

:information_source:  The batteries need to be of the same model, and preferably as close as possible in state of health. Do not connect battery packs with too much variation in condition.

:warning: Do not connect packs in series. There are no safeties implemented for operation in series connection.

### Which batteries are supported?
Double battery support is only available for highly stable battery types:
- [Tesla S/3/X/Y](https://github.com/dalathegreat/Battery-Emulator/wiki/Tesla-Model-S-3-X-Y-battery)
- [Nissan LEAF](https://github.com/dalathegreat/Battery-Emulator/wiki/Nissan-LEAF-battery)
- [BMW i3](https://github.com/dalathegreat/Battery-Emulator/wiki/BMW-i3-battery)

If your batteries are not on this list, get in touch with a developer.

#### CAN communication
If you are using LilyGo:
* The first battery connects to CAN on the LilyGo. 
* The second battery connects to an add-on MCP2515 chip connected via GPIO. [See this page for more info on how to set up Dual CAN.](https://github.com/dalathegreat/Battery-Emulator/wiki/Dual-Can-(MCP2515-add%E2%80%90on))

![image](https://github.com/user-attachments/assets/bed487ed-a083-4195-bc95-37245bb97132)

If you are using Stark CMR:
* The first battery connects to CAN1
* The second battery connects to CAN2

Note, Stark support coming soon!

#### High voltage connection diagram