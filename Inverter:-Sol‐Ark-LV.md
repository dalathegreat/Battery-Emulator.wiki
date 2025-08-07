> [!CAUTION]
> Working with high voltage is dangerous. Always follow local laws and regulations regarding high voltage work. If you are unsure about the rules in your country, consult a licensed electrician for more information.

## Compatible Sol-Ark Low Voltage (48V) inverters
Please add info!

## Compiling the software for Sol-Ark inverters
Make sure that the settings in the "USER_SETTINGS.h" file are correct. The line:

`#define SOL_ARK_LV_CAN       //Enable this line to emulate a "Sol-Ark compatible LV battery" over CAN bus`

Needs to be uncommented for the software to emulate the Sol-Ark protocol over CAN.