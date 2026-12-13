# AquaMQTT V3/V4 ESPHome external component

This is an ESPHome-native port of the AquaMQTT protocol implementation for the Atlantic Explorer V3 and V4 heat pumps.

## Current target

The component targets ESPHome 2026.9.x and ESP32/ESP-IDF. ESPHome's own UART component handles the physical UARTs; the AquaMQTT component only takes care of the V3/V4 framing and protocol handling.

Sensors, binary sensors, text sensors and the operation-mode select all use ESPHome's native entity platforms. The original custom MQTT client, Home Assistant MQTT discovery and custom Wi-Fi handling are not included.

## Repository layout

```
components/aquamqtt/
```

Put this directory in a Git repository and reference it with `external_components`.

## Hardware

Pin mapping on the AquaMQTT V2.0 board (Atom S3 Lite), as used in the example YAMLs:

| Signal  | GPIO   |
|---------|--------|
| MAIN RX | GPIO5  |
| MAIN TX | GPIO6  |
| HMI RX  | GPIO7  |
| HMI TX  | GPIO8  |
| DS18B20 | GPIO38 |

This board has no TX-enable pins, so `main_tx_enable_pin` and `hmi_tx_enable_pin` are not used.

Because ESPHome's public UART API does not expose the physical RX/TX GPIO numbers of a `UARTComponent`, the pins are specified twice: once in the native `uart:` blocks and once under `aquamqtt:`. Both must match.

### Original AquaMQTT board with Arduino Nano ESP32

The component also runs on the original [tspopp/AquaMQTT](https://github.com/tspopp/AquaMQTT) board (rev 1.0 and rev 2.0) with an Arduino Nano ESP32. Use `aquamqtt-mitm-nano-esp32.yaml` for this hardware. The GPIO numbers are the same as above; the Nano pin names are:

| Signal         | Nano pin | GPIO   |
|----------------|----------|--------|
| MAIN RX        | D2       | GPIO5  |
| MAIN TX        | D3       | GPIO6  |
| HMI RX         | D4       | GPIO7  |
| HMI TX         | D5       | GPIO8  |
| MAIN TX enable | D6       | GPIO9  |
| HMI TX enable  | D7       | GPIO10 |

Board rev 2.0 uses two SN74LVC2T45 level shifters whose direction is switched by the TX-enable pins, so `main_tx_enable_pin` and `hmi_tx_enable_pin` must be set. On rev 1.0 these pins are not connected and setting them does no harm, so the same YAML works for both revisions.

To flash the Nano ESP32 over USB for the first time, put it in ROM bootloader mode: connect `B1` to `GND`, press reset, then remove the connection. Later updates can be done over the air.

### Listener or man-in-the-middle: PSTRH bridge

The `PSTRH` bridge (jumper) on the board must match the mode in your YAML:

| PSTRH | Mode | YAML |
|-------|------|------|
| Bridged | Listener (read only) | `aquamqtt-listener.yaml` |
| Open (bridge removed) | Man-in-the-middle (read and control) | `aquamqtt-mitm.yaml` |

## Wi-Fi and security

The examples read all credentials from `secrets.yaml`. Copy `secrets.example.yaml` to `secrets.yaml` and fill in your own values:

- `wifi_ssid` / `wifi_password`: your Wi-Fi network.
- `fallback_ap_password`: password of the fallback hotspot `AquaMQTT V3/V4 Setup`. The device starts this hotspot when it cannot reach your Wi-Fi; with `captive_portal:` enabled you can then enter new Wi-Fi credentials. Anyone who knows this password can do the same, so pick your own.
- `ota_password`: required for over-the-air updates.
- `api_encryption_key`: encrypts the connection with Home Assistant. Generate one with `openssl rand -base64 32`.

In MITM mode this device can change the settings of your water heater, so do not run it without API encryption and an OTA password.

The MITM examples set `reboot_timeout: 0s` for `api:` and `wifi:`. By default ESPHome reboots after 15 minutes without a Home Assistant or Wi-Fi connection; in MITM mode every reboot interrupts the bus between display and main controller and drops all active overrides.

## Using it from GitHub

Add this to your YAML:

```yaml
external_components:
  - source:
      type: git
      url: https://github.com/fonske/esphome_atlantic_V3_V4
      ref: main
    components: [aquamqtt]
```

Then start from the supplied example YAML.

## Listener mode

The same protocol component can also run without MITM forwarding:

```yaml
aquamqtt:
  id: aquamqtt
  mode: listener
  uart_id: main_uart
```

In listener mode only one UART is used, and no frames are sent or modified.

## DS18B20 temperature sensor (optional)

The AquaMQTT V2.0 board (Atom S3 Lite) has a 3-pin connector for a DS18B20 temperature sensor, marked `ds18b20` on the board. Its pins are `GND`, `S` (data, connected to GPIO38) and `3V3`.

![AquaMQTT V2.0 board with the DS18B20 connector](images/ds18b20.jpg)

Both example YAMLs already contain the sensor, called `external_temp`:

```yaml
one_wire:
  - platform: gpio
    pin: GPIO38

sensor:
  - platform: dallas_temp
    id: external_temp
    name: external_temp
    update_interval: 30s
```

If you don't fit a DS18B20, remove the `one_wire:` block and the `dallas_temp` sensor from your YAML. With more than one DS18B20 on the wire, give each sensor an `address:`; ESPHome prints the addresses in the log at startup.

## Credits

Based on [AquaMQTT](https://github.com/tspopp/AquaMQTT) and the V5 port at [Heronimonimo/esphome_atlantic_v5](https://github.com/Heronimonimo/esphome_atlantic_v5).
