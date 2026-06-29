## Why is Periodic Reset needed?
Some EV batteries are not able to operate 24/7 nonstop under all conditions. Over time the SOC% will become less and less accurate, and in some integrations like the Nissan LEAF, even the GIDS (Wh remaining) becomes confused (see [Issue 86](https://github.com/dalathegreat/Battery-Emulator/issues/86)). Balancing also becomes a problem on some packs.

The purpose is to force the BMS to recalculate SOC and clear drift/memory leaks by removing its power for a configured time. This requires hardware support: the board must define a `BMS_POWER` pin **and** you must have physically wired the BMS's power supply through it (via a relay/MOSFET). Boards that define the pin include LilyGo T-CAN485, LilyGo-2-CAN, 3LB, Stark CMR, Waveshare and BeCom; the generic/default HAL leaves it unconnected (`GPIO_NUM_NC`), so the toggle is a no-op there.

### Batteries that benefit from Periodic Reset

- [Nissan LEAF](https://github.com/dalathegreat/Battery-Emulator/wiki/Battery:-Nissan-LEAF---e%E2%80%90NV200)

### GPIO behavior

The `BMS_POWER` pin is only configured as an output and driven **HIGH** at boot if **at least one** of the following is true:

- *Periodic BMS reset every 24h* is enabled, **or**
- *Remote BMS reset via MQTT allowed* is enabled, **or**
- the board forces it on (only the Stark CMR board does this).

If none of these apply, the initialization block is skipped entirely — the pin is never set as an output and therefore stays low/floating. This is why the pin is not driven high unless one of these options is enabled.

Both options behave identically with respect to the pin: enabling **"Periodic BMS reset every 24h"** or **"Remote BMS reset via MQTT allowed"** alone is enough to drive the pin HIGH at boot, exactly like the periodic option. There is a brief window during startup, before this init runs, where the pin is not yet driven; expect a short low/indeterminate period at power-on before it goes HIGH. (On the Stark CMR board the pin is always HIGH at boot regardless of either option.)

### Reset sequence

When a reset runs (via MQTT, the HA button, or the 24h timer), the pin goes **LOW** for the configured duration, then HIGH again:

1. **Pause** the emulator so it stops requesting charge/discharge.
2. **Wait for safe current** — proceeds when current is 0 A, or below 1.0 A after 5 s. If current is still flowing after 10 s the reset **aborts** (to avoid damaging contactors under load) and raises `EVENT_PERIODIC_BMS_RESET_FAILURE`. Exception: if the emulator drives the contactors directly, it cuts power immediately since it can hold the contactors closed.
3. **Cut BMS power** — drive `BMS_POWER` LOW.
4. **Hold** for the *Periodic BMS reset off time* (`BMSRESETDUR`, default **30 s**, configurable in the webserver).
5. **Power back on** — drive `BMS_POWER` HIGH, then wait a fixed **3 s** warmup.
6. **Unpause**. Done.

## Taking it into use

There are two ways you can implement Periodic BMS reset:

- triggered locally on Battery Emulator
- triggered from an external system through MQTT

Local triggering has the benefit of operating completely standalone, without any dependency of any third party system. Remote triggering has the benefit of having control of the exact moment you want to perform the reset, take into account various aspects of your energy usage.

### Local trigger on Battery Emulator

<img width="448" height="39" alt="image" src="https://github.com/user-attachments/assets/85f72732-a5b4-4b2e-b6b4-8ee18ca57609" />

The solution is to periodically reset the 12V power going into the BMS. This can be automated by using the `Periodic BMS reset every 24h` option. When this is enabled, a GPIO pin (See the HAL file for your hardware to see which pin), will be toggled ON upon start, and after 24 hours it will turn off for 30seconds. When the power is cut to this pin, the emulator is put into Paused state, meaning no CAN messages will be sent towards the battery, and the charge/discharge limits will go to 0W. After the 30 seconds have passed, power is turned back on to the pin, and the emulator is unpaused. This 3.3V pin can be used to control the 12V power going into the BMS via an SSR or other type of relay.

This makes it possible to use the problematic BMS (like Nissan LEAF batteries) continuously, without any worry of SOC% drifting overtime.

The day starts when Battery-Emulator is powered on. So after 24 hours of uptime, the reset will be triggered.

By default the system will power off for 30 seconds during the daily reboots. This time can be tweaked in the Webserver settings if you want the reset to be shorter or longer. Some batteries are OK with as short resets as 2 seconds. Here is the setting:

<img width="363" height="95" alt="image" src="https://github.com/user-attachments/assets/d5731ec2-c1e2-4dcb-9758-16374e5fc86a" />

### Remote trigger through MQTT

Battery Emulator's [MQTT](https://github.com/dalathegreat/Battery-Emulator/wiki/MQTT#button-command-discovery) implementation subscribes to the `BMSRESET` command topic to trigger a hardware power-cycle of the BMS. 

The `BMSRESET` command (and the auto-discovered "Reset BMS" Home Assistant button) is only acted upon when **"Remote BMS reset via MQTT allowed"** (`REMBMSRESET`) is enabled. If it is disabled, the command is silently ignored. Note that the HA button is published regardless of this setting, so it can appear in Home Assistant but do nothing until the option is enabled.

It doesn't send any battery protocol/CAN message. It performs a **hardware power-cycle of the BMS** by toggling the `BMS_POWER` GPIO pin, using the exact same routine as the optional *Periodic BMS reset every 24h* feature. 

