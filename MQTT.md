# Introduction
v5.0.0 introduces basic MQTT support. The battery emulator can now be configured to publish data to your MQTT broker and then be used in whatever way you choose. You can modify the battery emulator code to publish more data, less data, or other data, as well as subscribing to MQTT topics.

Main purpose for this implementation is better integration with popular home automation platforms such as Home Assistant, in order to for example keep track of battery temperature and cell deviation. If "MQTT" and "Home Assistant" are not familiar words, you will likely not benefit from this until you're up to speed on the current state of home automation.

- [Published data](#published-data)
  - [Custom publishing](#custom-publishing)
  - [Discovery](#discovery)
- [Subscriptions](#subscriptions)
  - [Usage](#usage)
- [Limitations](#limitations)
- [Future improvements](#future-improvements)
- [Inspiration](#inspiration)
- [References](#references)

# Enabling MQTT in the software
To start using MQTT, make sure that the line `#define MQTT` is set in the USER_SETTINGS.h file. Here you can also specify the IP address for the server on the `MQTT_SERVER` line, and the port used on the `MQTT_PORT` line.

![image](https://github.com/user-attachments/assets/171d7bba-f678-4a44-ac35-e0e7f3be0be8)

## Setting up credentials
The username and password for MQTT can be set in the USER_SETTINGS.cpp file. Incase you want to use no login info, set fields to NULL

![image](https://github.com/user-attachments/assets/c762671c-777e-48d9-8b33-fae1ffb8f797)

# Published data
Out of the box, the MQTT implementation publishes to a ```battery/info``` topic that holds SOC, SOH, min/max temperature and min/max cell voltage. On select battery implementations that update cell voltage data, all cell voltages are published in a separate ```battery/spec_data``` topic. By default, all data is published with the ```retain``` flag set, which simplifies having e.g. MQTT Sensors in Home Assistant.

```battery/info``` example payload (⚠️ Discovery not yet implemented, see [MQTT Sensor](#mqtt-sensor) for instructions):
```
{
  "SOC": 63.300,
  "StateOfHealth": 92.000,
  "temperature_min": 5.800,
  "temperature_max": 7.400,
  "cell_max_voltage": 3787,
  "cell_min_voltage": 3765
}
```

```battery/spec_data``` example payload (has a discovery topic):
```
{
"cell_voltages": [3779, 3780, 3782, 3767, 3783, 3769, 3782, 3768, 3782, 3777, 3782, 3776, 3781, 3776, 3775, 3765, 3782, 3776, 3782, 3777, 3773, 3765, 3774, 3768, 3773, 3765, 3772, 3771, 3773, 3772, 3772, 3768, 3773, 3772, 3772, 3767, 3772, 3778, 3784, 3778, 3773, 3769, 3773, 3767, 3783, 3769, 3782, 3769, 3779, 3777, 3775, 3777, 3774, 3774, 3780, 3767, 3773, 3770, 3773, 3769, 3775, 3765, 3777, 3777, 3783, 3774, 3787, 3776, 3776, 3775, 3784, 3767, 3778, 3763, 3776, 3763, 3784, 3773, 3778, 3767, 3777, 3771, 3787, 3775, 3783, 3774, 3784, 3772, 3781, 3773, 3780, 3773, 3773, 3766, 3773, 3765]
}
```

## Custom publishing
The SW supports publishing of whatever data you have to whatever topic you want, whenever and where ever you want (with some caveats). To avoid clashes in publications you should only publish from the main/loop() thread, i.e. only from functions that have their origin in the loop() function of Software.ino. This is because the current MQTT implementation uses a common global message buffer, so if you access it from another thread for some reason, it might clash with the recurring publication of general data.

To implement your own publishing code, use the ```mqtt_publish_retain()``` and ```snprintf()``` functions along with the ```mqtt_msg``` global buffer:
```
float my_float = 1.234f;
snprintf(mqtt_msg, sizeof(mqtt_msg), "{\"some_float_data\": %.3f}", my_float);
mqtt_publish_retain("category/subcategory/topic");
```

See online documentation for snprintf to understand the details. For one-shot messages there's nothing to consider, but when you need to build your message cumulatively/iteratively (for example with a loop or just line by line for some reason), basically with several calls to ```snprintf()``` you need to be careful with the two first parameters. See ```mqtt.cpp:publish_cell_data()```, in the ```else``` clause for more info and a tricky example with cell voltages.

## Discovery
If you want to implement discovery topics for your data, an example can be found in ```mqtt.cpp:publish_cell_data()```, in the block below ```if (mqtt_first_transmission == true)```. The example is a bit complex since it publishes discovery topics for a dynamic amount of cell voltages, but it should sink in after staring at it for a few minutes. The current discovery topic is hardcoded to ```homeassistant/...``` which should probably be configurable in the future.

homeassistant/sensor/battery-emulator/cell_voltage96/config example payload:
```
{
  "device": {
    "identifiers": [
      "battery-emulator"
    ],
    "manufacturer": "DalaTech",
    "model": "BatteryEmulator",
    "name": "BatteryEmulator"
  },
  "device_class": "voltage",
  "enabled_by_default": true,
  "object_id": "sensor_battery_voltage_cell96",
  "origin": {
    "name": "BatteryEmulator",
    "sw": "4.4.0-mqtt",
    "url": "https://github.com/dalathegreat/Battery-Emulator"
  },
  "state_class": "measurement",
  "name": "Battery Cell Voltage 96",
  "state_topic": "battery/spec_data",
  "unique_id": "battery-emulator_battery_voltage_cell96",
  "unit_of_measurement": "V",
  "value_template": "{{ value_json.cell_voltages[95] }}"
}
```

⚠️ NOTE: Entity availability (or rather unavailability) with discovery has not been tested

## MQTT Sensor
The general information topic ```battery/info``` does not yet have a discovery topic. For now, you can until that happens or set up MQTT sensors in Home Assistant as follows:

configuration.yaml:
```
mqtt: !include mqtt.yaml
```

mqtt.yaml:
```
sensor:
  - name: "Battery Cell Voltage Max"
    state_topic: "battery/info"
    unit_of_measurement: "mV"
    unique_id: battery_cell_max_mqtt
    value_template: "{{ value_json.cell_max_voltage | int }}"
    expire_after: 60
  - name: "Battery Cell Voltage Min"
    state_topic: "battery/info"
    unit_of_measurement: "mV"
    unique_id: battery_cell_min_mqtt
    value_template: "{{ value_json.cell_min_voltage | int }}"
    expire_after: 60
  - name: "Battery Temperature Max"
    state_topic: "battery/info"
    unit_of_measurement: "°C"
    unique_id: battery_temp_max_mqtt
    value_template: "{{ value_json.temperature_max | float }}"
  - name: "Battery Temperature Min"
    state_topic: "battery/info"
    unit_of_measurement: "°C"
    unique_id: battery_temp_min_mqtt
    value_template: "{{ value_json.temperature_min | float }}"
  - name: "Battery SOH"
    state_topic: "battery/info"
    unit_of_measurement: "%"
    unique_id: battery_soh_mqtt
    value_template: "{{ value_json.StateOfHealth | float }}"
  - name: "Battery SOC"
    state_topic: "battery/info"
    unit_of_measurement: "%"
    unique_id: battery_soc_mqtt
    value_template: "{{ value_json.SOC | float }}"
```

You can use this for inspiration on how to implement your own MQTT data publishing and integrate it into Home Assistant without using discovery. Also, see the [References](#references) section.

# Subscriptions
Subscriptions are defined in ```USER_SETTINGS.h``` and all data lands in the ```mqtt.cpp:callback()``` function. Reactions to data is TBD.

## Usage
Ideas for usage would be charge/discharge automation (if your inverter supports charge/discharge limits from the battery), manipulating other functionality that the battery emulator has control over, or simply overriding data. Be creative but careful 😺 

# Limitations
- Publishing is limited to QoS 0
- Subscription is limited to QoS 0 or 1
- Last Will and Testament (LWT) is not supported (Birth could be, but doesn't help much)

# Future improvments
- Changing to a more complete MQTT library
- Investigating availability when using discovery without LWT, which might be solved in your MQTT Broker instead

# Inspiration
A fairly complex Home Assistant example that uses MQTT for cell voltages, SOC and temperature. Other graphs are based on a mix of MQTT, Fronius Modbus TCP and an internal Fronius API:

![HA_prt_sc](https://github.com/dalathegreat/Battery-Emulator/assets/81711263/f548ba20-a303-4d05-b805-cbd9a69956f2)

Another Battery-Emulator dashboard on Home Assistant:

![image](https://github.com/user-attachments/assets/b063ad70-56e9-4fd9-83a4-e091500ef5da)


# References
- [Home Assistant MQTT overview](https://www.home-assistant.io/integrations/mqtt/)
  Covers brokers, discovery, various configuration and Home Assistant services related to MQTT

- [Home Assistant MQTT Sensor](https://www.home-assistant.io/integrations/sensor.mqtt/)
  Explains manual (non-discovery) setup of MQTT related sensors. In a way offers more control over details compared to using Discovery, but requires more work

- [PubSubClient](https://github.com/knolleary/pubsubclient)
  The library currently used for MQTT