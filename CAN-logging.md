## CAN logging basics
The board can operate as a CAN logger, skipping the need for purchasing an expensive tool. There are two ways to log CAN messages, via USB (more reliable), and via [Webserver](https://github.com/dalathegreat/Battery-Emulator/wiki/Webserver-guide) (easier).

## CAN logging via Webserver
Start by accessing the [Webserver](https://github.com/dalathegreat/Battery-Emulator/wiki/Webserver-guide)

On the main page, there is a button named "CAN logger" .When opened, the system starts logging CAN messages. This is disabled by default to not disturb the system.

![image](https://github.com/user-attachments/assets/20494efb-cba7-4253-acde-0dd5960c6979)

Refresh the page to get an updated list of incoming (RX) and sent (TX) CAN messages.

![image](https://github.com/user-attachments/assets/16c702ea-9090-4aef-93a2-d45713932687)


## USB CAN logging
To access the CAN-logging, enable the `DEBUG_CAN_DATA` feature. When this is enabled, all the incoming/outgoing CAN&CAN-FD messages will get timestamp, direction, ID, DLC, and data fields printed out via the Arduino IDE serial monitor. This can then be exported to a .txt file for later analysis. 

Example format, CAN log:

```
7556 TX 54A 8 10 0 70 2 0 0 0 2B 
7558 TX 54B 8 1 8 80 12 4 0 0 0 
7560 TX 54C 8 61 66 0 0 0 0 57 0 
7561 TX 1D4 8 F7 7 0 0 7 46 0 7B 
7573 TX 11A 8 1 40 0 AA C0 0 0 3 
```
Example format, CAN-FD log:
```
64644 TX 10A 32 D8 DE 99 00 00 00 00 01 FF 01 00 00 36 39 35 35 C9 02 00 00 10 00 00 35 00 00 0A 00 00 00 00 00  
64656 TX 120 32 6E F3 99 00 00 00 00 01 FF 01 00 00 37 35 37 37 C9 02 00 00 00 00 00 35 00 00 0A 00 00 00 00 00 
64668 TX 19A 32 19 48 88 55 44 64 D8 1B 40 20 00 00 00 00 11 52 00 12 02 64 00 00 00 08 13 00 00 00 00 32 00 00 
64669 TX 10A 32 12 35 9A 00 00 00 00 01 FF 01 00 00 36 39 35 35 C9 02 00 00 10 00 00 35 00 00 0A 00 00 00 00 00 
64681 TX 120 32 A4 18 9A 00 00 00 00 01 FF 01 00 00 37 35 37 37 C9 02 00 00 00 00 00 35 00 00 0A 00 00 00 00 00 
```

> [!NOTE]  
> If your serial monitor is filled with strange symbols "???!"?¤¤%" , change the baud rate in the serial monitor window from 9600 -> 115200  

