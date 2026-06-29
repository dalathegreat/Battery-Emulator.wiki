# Introduction

The Battery-Emulator has MQTT support. It can be configured to publish data to your MQTT broker and then be used in whatever way you choose. You can modify the Battery-Emulator code to publish more data, less data, or other data, as well as subscribing to MQTT topics. There are also advanced functions that can be triggered via MQTT, such as charge limits.

The main purpose of this implementation is better integration with popular home automation platforms such as Home Assistant, in order to (for example) keep track of battery temperature and cell deviation. If "MQTT" and "Home Assistant" are not familiar words, you will likely not benefit from this until you're up to speed on the current state of home automation.

- [Enabling MQTT in the software](#enabling-mqtt-in-the-software)
- [Published data](#published-data)
  * [`BE/info`](#beinfo)
  * [`BE/spec_data`](#bespec_data)
  * [`BE/balancing_data`](#bebalancing_data)
  * [`BE/events`](#beevents)
  * [`BE/status` (availability / LWT)](#bestatus-availability--lwt)
- [Home Assistant Discovery](#home-assistant-discovery)
  * [Sensor discovery](#sensor-discovery)
  * [Cell-voltage discovery](#cell-voltage-discovery)
  * [Event discovery](#event-discovery)
  * [Button (command) discovery](#button-command-discovery)
- [Subscriptions](#subscriptions)
  * [Opening and closing contactors (`STOP` / `RESUME`)](#opening-and-closing-contactors-stop-and-pause-vs-resume)
  * [SET_LIMITS](#set_limits)
  * [Remote BMS reset (`BMSRESET`) and the BMS power GPIO](#remote-bms-reset-bmsreset-and-the-bms-power-gpio)
  * [Opening and closing contactors](#opening-and-closing-contactors)
- [QoS, retain and LWT](#qos-retain-and-lwt)
- [Configuration reference](#configuration-reference)
- [Running multiple Battery Emulators on one broker](#running-multiple-battery-emulators-on-one-broker)
- [Migrating from older versions](#migrating-from-older-versions)
- [References](#references)

> **Note:** This page documents the MQTT implementation as found in `Software/src/devboard/mqtt/mqtt.cpp`. The behaviour described here matches recent builds (software version `10.x`). Older releases (`7.x` and earlier) behave differently — see [Migrating from older versions](#migrating-from-older-versions).

# Enabling MQTT in the software

To start using MQTT, enable the **Enable MQTT** checkbox under the Connectivity settings in the Webserver.

The server IP/hostname, port, username and password for MQTT can be set there. If you want to use no login info, leave the username and password fields empty.

The following options are configured at runtime (stored in NVS) and do not require recompiling:

- MQTT server, port, username, password
- Enable MQTT
- Home Assistant auto-discovery
- Transmit all cell voltages

> **NOTE: Make sure that your LAN is not on `192.168.4.x`, since this conflicts with the built-in ESP access point!**

# Published data

Out of the box, the implementation publishes the following topics. All topics are prefixed with the configurable topic name, which defaults to `BE`.

| Topic | Contents | Retained |
| ----- | -------- | -------- |
| `BE/status` | Availability string (`online` / `offline`) | `offline` (LWT) is retained; `online` is not |
| `BE/info` | Main battery + system status JSON | No |
| `BE/spec_data` | All cell voltages (when enabled) | No |
| `BE/balancing_data` | Per-cell balancing status (when cell voltages enabled) | No |
| `BE/events` | Battery-Emulator events | No |

When a **second battery** is configured (double-battery setups), additional `BE/spec_data_2` and `BE/balancing_data_2` topics are published, and the second battery's values are added to `BE/info` with a `_2` suffix on each key (e.g. `SOC_2`, `battery_voltage_2`).

The publish interval defaults to **5000 ms**. On each cycle the order is: `status` → `events` → `info` → `spec_data` (if enabled) → `balancing_data` (if enabled).

## `BE/info`

Holds the main battery state plus system/emulator status. Numeric scaling notes:

- All voltages (`battery_voltage`, `cell_min_voltage`, `cell_max_voltage`) are published in **volts** as floats.
- `cell_voltage_delta` is the raw difference and is published in **millivolts**.
- `battery_current` is in amperes, power values in watts, energy/capacity values in watt-hours.
- Temperatures are in °C.

Example payload (single battery):

```json
{
  "bms_status": "ACTIVE",
  "pause_status": "RUNNING",
  "SOC": 63.30,
  "SOC_real": 61.05,
  "state_of_health": 92.00,
  "temperature_min": 5.8,
  "temperature_max": 7.4,
  "stat_batt_power": -1450.0,
  "battery_current": -3.5,
  "battery_voltage": 386.4,
  "cell_max_voltage": 3.787,
  "cell_min_voltage": 3.765,
  "cell_voltage_delta": 22.0,
  "total_capacity": 75000.0,
  "remaining_capacity_real": 45780.0,
  "remaining_capacity": 47475.0,
  "max_discharge_power": 30000.0,
  "max_charge_power": 12000.0,
  "balancing_active_cells": 0,
  "balancing_status": "Ready",
  "event_level": "INFO",
  "emulator_status": "RUNNING",
  "cpu_temp": 41,
  "emulator_uptime": 10001
}
```

Additional keys appear conditionally:

- `charged_energy` / `discharged_energy` — only on batteries that support charged-energy tracking, and only once both totals are non-zero.
- `dc_dc_current` / `dc_dc_voltage` — only for Tesla Model 3/Y and Model S/X.
- `autocal_taper`, `autocal_dwell_s`, `autocal_cooldown_ready`, `autocal_soc_drift` — only for the BYD Atto 3.

`balancing_status` is one of: `Unknown`, `Error`, `Ready`, `Active`, `Blocked`.

## `BE/spec_data`

Published only when **Transmit all cell voltages** is enabled, and only on battery implementations that report per-cell voltages. Cell voltages are published in **volts** as floats (older versions published integer millivolts here).

```json
{
  "cell_voltages": [3.779, 3.780, 3.782, 3.767, 3.783, 3.769, 3.782, 3.768]
}
```

## `BE/balancing_data`

Published alongside `spec_data` (same enable flag) for batteries that report cell data. Each array element is the balancing status for the corresponding cell.

```json
{
  "cell_balancing": [true,true,true,true,false,false,false,false,true,...,false]
}
```

## `BE/events`

One message is published per new, not-yet-published event. All values are strings.

```json
{
  "event_type": "RESET_SW",
  "severity": "INFO",
  "count": "1",
  "data": "3",
  "message": "Info: The board was reset via software, webserver or OTA. Normal operation",
  "millis": "10001"
}
```

> **Changed from 7.x:** the `last_event` field no longer exists, and the timestamp key is now spelled `millis` (previously `milis`).

## `BE/status` (availability / LWT)

A plain-text availability topic (not JSON):

- `online` is republished on every publish cycle (not retained).
- `offline` is registered as the broker's Last Will and Testament (QoS 1, **retained**), so the broker marks the device offline if the connection drops.

This topic is referenced by the `availability` block of every Home Assistant discovery message.

# Home Assistant Discovery

When **Home Assistant auto-discovery** is enabled, the device publishes retained configuration topics so entities are created automatically. Discovery topics are published under the hardcoded `homeassistant/...` prefix (the entity/object portion is derived from the configurable topic name and object-id prefix).

All discovery payloads share a common block:

```json
{
  "device": {
    "identifiers": ["battery-emulator"],
    "manufacturer": "DalaTech",
    "model": "BatteryEmulator",
    "name": "Battery Emulator"
  },
  "availability": [{ "topic": "BE/status" }],
  "payload_available": "online",
  "payload_not_available": "offline",
  "enabled_by_default": true
}
```

The full set of auto-discovered sensors is generated from the battery and global templates, and includes (where supported): `SOC (Scaled)`, `SOC (real)`, `State Of Health`, `Temperature Min/Max`, `Stat Batt Power`, `Battery Current`, `Cell Max/Min Voltage`, `Cell Voltage Delta`, `Battery Voltage`, `Battery Total/Remaining Capacity (scaled & real)`, `Battery Max Charge/Discharge Power`, `Battery Charged/Discharged Energy`, `Balancing Active Cells`, `Balancing Status`, `DC-DC Current/Voltage` (Tesla), the `BYD Auto-cal` set (BYD Atto 3), and the global entities `BMS Status`, `Pause Status`, `Event Level`, `Emulator Status`, `Emulator Uptime` and `CPU Temperature`. With a second battery, each battery sensor is duplicated with a ` 2` name suffix.

## Sensor discovery

Topic: `homeassistant/sensor/<topic_name>/<entity_id>/config`

Example (`homeassistant/sensor/BE/SOC/config`):

```json
{
  "name": "SOC (Scaled)",
  "state_topic": "BE/info",
  "unique_id": "BE_SOC",
  "default_entity_id": "sensor.be_SOC",
  "value_template": "{{ value_json.SOC }}",
  "unit_of_measurement": "%",
  "device_class": "battery",
  "state_class": "measurement",
  "device": { "identifiers": ["battery-emulator"], "manufacturer": "DalaTech", "model": "BatteryEmulator", "name": "Battery Emulator" },
  "availability": [{ "topic": "BE/status" }],
  "payload_available": "online",
  "payload_not_available": "offline",
  "enabled_by_default": true
}
```

## Cell-voltage discovery

Topic: `homeassistant/sensor/<topic_name>/cell_voltage<N>/config` (second battery uses a `_2_` suffix in the topic).

Example (`homeassistant/sensor/BE/cell_voltage96/config`):

```json
{
  "name": "Battery Cell Voltage 96",
  "default_entity_id": "sensor.be_battery_voltage_cell96",
  "unique_id": "BEbe__battery_voltage_cell96",
  "device_class": "voltage",
  "state_class": "measurement",
  "state_topic": "BE/spec_data",
  "unit_of_measurement": "V",
  "value_template": "{{ value_json.cell_voltages[95] }}",
  "device": { "identifiers": ["battery-emulator"], "manufacturer": "DalaTech", "model": "BatteryEmulator", "name": "Battery Emulator" },
  "availability": [{ "topic": "BE/status" }],
  "payload_available": "online",
  "payload_not_available": "offline",
  "enabled_by_default": true
}
```

## Event discovery

Topic: `homeassistant/sensor/<topic_name>/event/config`

```json
{
  "name": "Event",
  "state_topic": "BE/events",
  "unique_id": "BE_event",
  "default_entity_id": "sensor.be_event",
  "value_template": "{{ value_json.event_type ~ ' (c:' ~ value_json.count ~ ',m:' ~ value_json.millis ~ ') ' ~ value_json.message }}",
  "json_attributes_topic": "BE/events",
  "json_attributes_template": "{{ value_json | tojson }}",
  "device": { "identifiers": ["battery-emulator"], "manufacturer": "DalaTech", "model": "BatteryEmulator", "name": "Battery Emulator" },
  "availability": [{ "topic": "BE/status" }],
  "payload_available": "online",
  "payload_not_available": "offline",
  "enabled_by_default": true
}
```

## Button (command) discovery

In addition to sensors, Home Assistant **Button** entities are auto-discovered for the supported commands, so they can be triggered from the HA dashboard. These are published once on MQTT connect.

Topic: `homeassistant/button/<topic_name>/<command>/config`

| Button | Command | Action |
| ------ | ------- | ------ |
| Reset BMS | `BMSRESET` | Triggers the BMS reset feature (only if remote BMS reset is enabled) |
| Pause charge/discharge | `PAUSE` | Triggers the pause feature |
| Resume charge/discharge | `RESUME` | Resumes from the paused state |
| Restart Battery Emulator | `RESTART` | Restarts the Battery-Emulator |
| Open Contactors | `STOP` | Triggers the stop feature |

# Subscriptions

The Battery-Emulator subscribes to `<topic_name>/command/+`, which defaults to `BE/command/+` (subscription QoS 1).

The currently supported commands are:

- `BMSRESET` — Triggers a hardware power-cycle of the BMS. **Only acted upon if remote BMS reset is enabled** (see [Remote BMS reset and the BMS power GPIO](#remote-bms-reset-bmsreset-and-the-bms-power-gpio)); otherwise the message is ignored.
- `PAUSE` — Triggers the pause feature
- `RESUME` — Resumes from the paused state, and clears an equipment stop, allowing contactors to re-close (see [Opening and closing contactors](#opening-and-closing-contactors-stop-and-pause-vs-resume))
- `RESTART` — Restarts the Battery-Emulator (pauses, then reboots the board after a short delay)
- `STOP` — Triggers the equipment stop (opens contactors); see [Opening and closing contactors](#opening-and-closing-contactors-stop-and-pause-vs-resume)
- `SET_LIMITS` — Sets a temporary charge and/or discharge limit

For example: `BE/command/PAUSE`

## Opening and closing contactors (`STOP` and `PAUSE` vs. `RESUME`)

The auto-discovered button labelled **"Open Contactors"** is the `STOP` command. There is **no separate "Close Contactors" command or button** — closing the contactors is exposed through MQTT as the `RESUME` command (the auto-discovered "Resume charge/discharge" button). The naming is asymmetric, which is why it can look as though closing is missing: `STOP` is named after its contactor effect, while its inverse `RESUME` is named after its pause effect.

Under the hood, `STOP` latches an equipment-stop state, and `RESUME` clears it:

- `STOP` sets the equipment-stop flag, which forces the contactor state machine open and prevents it from re-closing.
- `RESUME` clears the equipment-stop flag, which allows the contactor state machine to run through precharge and close again.

So the effective mapping is:

| Command | Effect on contactors | HA button label |
| ------- | -------------------- | --------------- |
| `STOP`   | Opens (sets equipment stop) | Open Contactors |
| `RESUME` | Closes (clears equipment stop) | Resume charge/discharge |

Two things to keep in mind:

- `RESUME` *allows* the contactors to close; it does not *force* them closed. They only actually close if the inverter also permits closing and the normal preconditions are met (battery detected, past the post-boot startup delay, no faults). If the inverter is what is holding the contactors open, `RESUME` will not override that.
- `RESUME` does double duty — it both ends a `PAUSE` and clears an equipment stop. There is no command that closes the contactors without also resuming charge/discharge, just as `STOP` cannot open them without also pausing.

## SET_LIMITS

Sets a **temporary** charge and/or discharge current limit for `timeout` seconds. While the limit is active it overrides the manual (user-set) limit in settings.

Limits are set as deciampere, i.e. `300` = 30.0 A.

| Parameter      | Data type | Default       |
| -------------- | --------- | ------------- |
| `max_charge`    | number    | disable limit |
| `max_discharge` | number    | disable limit |
| `timeout`       | seconds   | 30            |

If `max_charge` or `max_discharge` is omitted (or not an integer), the corresponding limit is disabled. If `timeout` is omitted, it defaults to 30 seconds.

Example payload (max charge 30 A, max discharge 40 A, timeout 60 seconds), published to `BE/command/SET_LIMITS`:

```json
{
  "max_charge": 300,
  "max_discharge": 400,
  "timeout": 60
}
```

### How the limit is applied and expires

- **Temporary by design.** The main loop checks every cycle whether `now > (timestamp_of_last_command + timeout)`. Once that is true, the remote limit flags are cleared and the remote values are zeroed, so the limit must be **re-sent before each timeout** to stay in effect.
- **Not persisted.** The remote limit is never written to flash, so it is also cleared by a reboot. After power-on no remote limit is active until a new `SET_LIMITS` is received.
- **Reverts to the manual/BMS limit, not to "unrestricted".** When the remote limit expires, the allowed current falls back to the manual (user-set) limit, or to the BMS/inverter-derived limit if no manual limit applies.
- **Overrides rather than combines with the manual limit.** While a remote limit is active, the manual user limit is bypassed — the remote value is used instead. The remote limit can therefore sit *above* your manual limit during the active window. It still only ever *lowers* the BMS/inverter-derived allowed current (it caps, it cannot raise the battery's own limit).

To cancel a limit quickly, send a new message with a short timeout (for instance `1` second).






## Remote BMS reset (`BMSRESET`) and the BMS power GPIO

The `BMSRESET` command does **not** send any battery protocol/CAN message. It performs a **hardware power-cycle of the BMS** by toggling the `BMS_POWER` GPIO pin, using the exact same routine as the optional *Periodic BMS reset every 24h* feature. The purpose is to force the BMS to recalculate SOC and clear drift/memory leaks by removing its power for a configured time. (This is unrelated to the Tesla-specific CAN BMS reset, which is a separate, webserver-initiated feature.)

This requires hardware support: the board must define a `BMS_POWER` pin **and** you must have physically wired the BMS's power supply through it (via a relay/MOSFET). Boards that define the pin include LilyGo T-CAN485, LilyGo-2-CAN, 3LB, Stark CMR, Waveshare and BeCom; the generic/default HAL leaves it unconnected (`GPIO_NUM_NC`), so the toggle is a no-op there.

### Enabling it

The `BMSRESET` command (and the auto-discovered "Reset BMS" Home Assistant button) is only acted upon when **"Remote BMS reset via MQTT allowed"** (`REMBMSRESET`) is enabled. If it is disabled, the command is silently ignored. Note that the HA button is published regardless of this setting, so it can appear in Home Assistant but do nothing until the option is enabled.

### GPIO behavior (important)

The `BMS_POWER` pin is only configured as an output and driven **HIGH** at boot if **at least one** of the following is true:

- *Periodic BMS reset every 24h* is enabled, **or**
- *Remote BMS reset via MQTT allowed* is enabled, **or**
- the board forces it on (only the Stark CMR board does this).

If none of these apply, the initialization block is skipped entirely — the pin is never set as an output and therefore stays low/floating. This is why the pin is not driven high unless one of these options is enabled.

Both options behave identically with respect to the pin: enabling **"Remote BMS reset via MQTT allowed"** alone is enough to drive the pin HIGH at boot, exactly like the periodic option. There is a brief window during startup, before this init runs, where the pin is not yet driven; expect a short low/indeterminate period at power-on before it goes HIGH. (On the Stark CMR board the pin is always HIGH at boot regardless of either option.)

### Reset sequence

When a reset runs (via MQTT, the HA button, or the 24h timer), the pin goes **LOW** for the configured duration, then HIGH again:

1. **Pause** the emulator so it stops requesting charge/discharge.
2. **Wait for safe current** — proceeds when current is 0 A, or below 1.0 A after 5 s. If current is still flowing after 10 s the reset **aborts** (to avoid damaging contactors under load) and raises `EVENT_PERIODIC_BMS_RESET_FAILURE`. Exception: if the emulator drives the contactors directly, it cuts power immediately since it can hold the contactors closed.
3. **Cut BMS power** — drive `BMS_POWER` LOW.
4. **Hold** for the *Periodic BMS reset off time* (`BMSRESETDUR`, default **30 s**, configurable in the webserver).
5. **Power back on** — drive `BMS_POWER` HIGH, then wait a fixed **3 s** warmup.
6. **Unpause**. Done.

# QoS, retain and LWT

- **Publish QoS** defaults to `0`. This is currently set by the `MQTT_QOS` define at the top of `mqtt.cpp` (it is no longer in `USER_SETTINGS.h`).
- **Subscription QoS** is `1`.
- **Retain:** only the Home Assistant discovery configuration topics and the LWT `offline` message are retained. The live state topics (`info`, `spec_data`, `balancing_data`, `events`, and the `online` status message) are published **without** the retain flag. Because state is not retained, it is recommended to rely on auto-discovery and the availability topic in Home Assistant rather than expecting the last value to survive a broker restart.
- **Last Will and Testament (LWT):** registered on `<topic_name>/status` with payload `offline`, QoS 1, retained. Used for Home Assistant availability.

# Configuration reference

Runtime settings (set in the Webserver, stored in NVS):

| Setting | Default | Notes |
| ------- | ------- | ----- |
| MQTT enabled | off | Master enable |
| MQTT server / port | empty / `0` | Broker address |
| MQTT username / password | empty | Leave empty for anonymous |
| HA auto-discovery | off | Publishes `homeassistant/...` config topics |
| Transmit all cell voltages | off | Enables `spec_data` and `balancing_data` |
| Topic name | `BE` | NVS key `MQTTTOPIC` |
| Object-id prefix | `be_` | NVS key `MQTTOBJIDPREFIX` |
| Device name | `Battery Emulator` | NVS key `MQTTDEVICENAME` |
| HA device id | `battery-emulator` | NVS key `HADEVICEID` |
| Remote BMS reset | off | NVS key `REMBMSRESET`; gates the `BMSRESET` command |

Compile-time / fixed values:

| Value | Default | Location |
| ----- | ------- | -------- |
| `MQTT_QOS` | `0` | `mqtt.cpp` |
| MQTT message buffer | `4096` bytes | `mqtt.h` |
| Connection timeout | `2000` ms | `mqtt.cpp` |
| Publish interval | `5000` ms | `mqtt.cpp` |

# Running multiple Battery Emulators on one broker

Multiple Battery Emulators can share the same MQTT broker, but **they do not separate themselves automatically** — out of the box they will collide. Only the MQTT client ID is unique by default (`BatteryEmulatorClient-<hostname>`, where the default hostname is `esp32-XXXXXX`), which is enough to stop the broker from disconnecting them, but everything used for data and Home Assistant comes from four values that default to the same fixed strings on every unit:

| Field | NVS key | Default | Used for |
| ----- | ------- | ------- | -------- |
| Topic name | `MQTTTOPIC` | `BE` | All publish topics, the `command/+` subscription, and the LWT topic |
| Object-ID prefix | `MQTTOBJIDPREFIX` | `be_` | Entity IDs and the button/cell-voltage `unique_id`s |
| HA device name | `MQTTDEVICENAME` | `Battery Emulator` | Display name of the device in Home Assistant |
| HA device ID | `HADEVICEID` | `battery-emulator` | `device.identifiers` — how Home Assistant groups entities into a device |

## What collides if you leave the defaults

Two emulators with default settings will:

- Publish to the **same topics** (`BE/info`, `BE/spec_data`, `BE/events`, …), so their data interleaves and overwrites each other.
- Subscribe to the **same** `BE/command/+`, so a single `PAUSE` / `STOP` / `BMSRESET` / `SET_LIMITS` command controls **both** boards at once.
- Share the **same LWT** topic `BE/status`, so one going offline marks the shared availability offline.
- Produce **identical Home Assistant discovery** — same `unique_id`s and, critically, the same `device.identifiers`. Home Assistant therefore merges everything under a **single device**, with the two boards fighting over each entity's state. The result is one device showing flapping/conflicting values, not two batteries.

## How to run multiple cleanly

Enable **"Customized MQTT topics"** in the webserver and give each emulator its own values. Which fields matter for what:

- **Topic name** — make it unique. This separates all data, command and LWT topics, and makes the sensor/event/cell `unique_id`s distinct (most are built as `<topic_name>_<entity>`).
- **Object-ID prefix** — make it unique. Button `unique_id`s are `<prefix><command>` and do **not** include the topic name, so without a unique prefix the HA buttons (`be_PAUSE`, etc.) still collide even if the topics differ.
- **HA device ID** — make it unique. This is the one most easily missed: without it, Home Assistant still groups every unit's entities under one device even when the topics and prefixes are unique.
- **HA device name** — cosmetic, but set it too so the devices are distinguishable in the UI.

In short, a unique **topic name + object-ID prefix + HA device ID** per unit is the minimum for clean separation, plus a unique device name for readability.

> **Note:** the legacy hostname-based naming mode (the compile-time `mqtt_manual_topic_object_name` flag) auto-derives the topic name, prefix and device name from the hostname, but still hardcodes the HA device ID to `battery-emulator`. As a result, even that mode would merge all units under one Home Assistant device. There is currently no automatic per-device derivation of the HA device ID.

# Migrating from older versions

If you are upgrading from a `7.x` (or earlier) installation, note the following behavioural changes:

- **MQTT client library changed** from PubSubClient to the native ESP-IDF `esp-mqtt` client. The old warning about QoS ≥ 1 crashing the message queue no longer applies in the same way.
- **Cell voltages and pack/cell voltages in `info` and `spec_data` are now floats in volts**, not integer millivolts. Update any Home Assistant value templates accordingly (a value that used to read `3787` now reads `3.787`).
- **JSON keys renamed:** `StateOfHealth` → `state_of_health`. In `BE/events`, `milis` → `millis`, and `last_event` was removed.
- **Retain behaviour changed:** state topics are no longer retained; only discovery configs and the LWT are.
- **More data published:** `BE/info` now carries many more fields, and new `BE/balancing_data` (+ `_2`) topics exist. Second-battery data is published with a `_2` suffix.
- **Configuration moved from compile-time `#define`s to runtime settings.** Topic name, object-id prefix, device name and device id are now editable in the Webserver and stored in NVS, rather than via `MQTT_MANUAL_TOPIC_OBJECT_NAME` / `HA_AUTODISCOVERY` in `user_settings.h`.
- **New Home Assistant Button entities** are auto-discovered for the supported commands.
- **The four Tesla-specific commands were removed** from the command handler.

# References

- [Home Assistant MQTT overview](https://www.home-assistant.io/integrations/mqtt/) — brokers, discovery, configuration and HA services related to MQTT
- [Home Assistant MQTT Sensor](https://www.home-assistant.io/integrations/sensor.mqtt/) — manual (non-discovery) setup of MQTT sensors
- [ESP-IDF MQTT (esp-mqtt) documentation](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/protocols/mqtt.html) — the MQTT client library currently used
