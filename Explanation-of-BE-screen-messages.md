Main Page:
Software: 8.13.0 Hardware: LilyGo T-CAN485 @ 76.7 °C	= Software version of BE and cpu temp.
Uptime: 0 days, 16 hours, 28 minutes, 51 seconds	= Uptime of the board BE runs on.
SSID: IoT RSSI:-84 dBm Ch: 1				= Signal strength of WiFi signal.
IP: 10.16.40.147					= IP address of the board BE runs on.
Inverter protocol: SolaX Triple Power LFP over CAN bus	= Protocol of the solar inverter connected.
Battery protocol: Kia/Hyundai 64/40kWh battery		= Protocol of the battery type used.
SOC: 57.50%						= State Of Charge: Value of remaining capacity.
SOH: 100.00%						= State Of Health: Actual remaining quality of battery.
Voltage: 370.0 V   Current: 30.3 A			= Actual voltage and running amps of battery
Power: 11.2 kW						= Actual power in or out of battery
Total capacity: 64.0 kWh			        = Nett capacity of the connected battery pack
Remaining capacity: 36.8 kWh				= capacity that remains in battery pack. (see SOC)
Max discharge power: 85.0 kW				= max. discharge capacity that is set.
Max charge power: 85.0 kW				= max. charge capacity that is set.
Max discharge current: 30.0 A (Manual)			= Max discharge current that is set.
Max charge current: 30.0 A (Manual)			= Max charge current that is set.
Cell min/max: 3760 mV / 3780 mV			        = Value of voltage of lowest and highest cell.
Cell delta: 20 mV					= Voltage difference between lowest and highest cell.
Temperature min/max: 19.0 °C / 21.0 °C			= Minimum and maximum temperature measured over (?) time.
System status: OK					= Status of the system. (ok=green).
Battery charging! (Settings limiting)			= Current status of battery; (dis-) charging, idle.
Battery allows contactor closing: ✓ Inverter allows contactor closing: ✓	= State of battery and inverter, V=ok
Power status: RUNNING					= Actual state of the battery atm.

More battery info:
Cells: 98S						= Total amount of cells of battery build
12V voltage: 11.9					= State of 12V battery input, actual value (minimum 12V!)
Waterleakage: 160					= Don’t know
Temperature, water inlet: 17				= Temperature on inlet side of water cooling.
Temperature, power relay: 26				= Temperature of power relays of battery.
Batterymanagement mode: 1				= Don’t know.
BMS ignition: 9						= Don’t know.
Battery relay: 135					= Don’t know.

Change Settings:
Manually editable settings of battery Emulator
SSID: IoT Edit						= Set your WiFi SSID name here.
Password: ######## Edit				        = Set your WiFi password here.
Battery interface: Add-on CAN-FD via GPIO MCP2518 (Classic CAN)	= information of loaded battery system.
Inverter interface: CAN					= Information of interface on battery side.
Battery capacity: 64000 Wh Edit				= Here is to set the net battery capacity.
Rescale SOC: ✕ Edit					= rescaling of battery capacity to limit battery use by inverter.
SOC max percentage: 98.0 Edit				= maximum charge percentage of battery capacity.
SOC min percentage: 20.0 Edit				= minimum discharge percentage of battery capacity.
Max charge speed: 30.0 A Edit				= maximum charge currect allowable.
Max discharge speed: 30.0 A Edit			= maximum discharge current allowable.
Manual charge voltage limits: ✓ Edit			= maximum voltage allowable when charging.
Target charge voltage: 415.0 V Edit			= Voltage when battery is full.
Target discharge voltage: 300.0 V Edit			= voltage when battery is empty.
