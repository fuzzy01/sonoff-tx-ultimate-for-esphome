# TX Ultimate for ESPHome

This repository is a custom [ESPHome](https://esphome.io/) component setup for Home Assistant. It uses the ESPHome component `tx_ultimate_touch` so a device can report touch gestures to Home Assistant through the native API.

The component source is not stored in this repository. `tx_ultimate_local.yaml` loads `tx_ultimate_touch` as an ESPHome external component. A device config then includes that file as a package.

## Files

| File | Role |
| --- | --- |
| `tx_ultimate_local.yaml` | Shared ESPHome package: board, UART, `tx_ultimate_touch`, relays, LEDs, audio, events, and touch scripts. |
| `bedroom-switch-example.yaml` | Example device configuration for Home Assistant. It sets device substitutions and includes the shared package. |

## What `tx_ultimate_touch` does in this setup

In `tx_ultimate_local.yaml`, the component is declared as:

```yaml
tx_ultimate_touch:
  id: tx_touch
  uart: my_uart
```

It reads the UART bus `my_uart` (115200 baud, 8 data bits, 1 stop bit, no parity). The package enables these automations, and each one can use `touch.x` and `touch.state`:

- `on_press`
- `on_release`
- `on_long_touch_release`
- `on_swipe_left`
- `on_swipe_right`
- `on_full_touch_release`

Those automations drive LED feedback, a short vibration pulse, and Home Assistant event entities:

- `Button 1`, `Button 2`, and `Button 3`: `short_release`, `long_release`
- `Button All`: `multi_touch_release`, `swipe_left`, `swipe_right`

On short or long release, the `handle_release` script chooses the button event from `relay_count` and `touch.x`:

- `relay_count` `1`: every release goes to `Button 1`
- `relay_count` `2`: `touch.x <= 5` is `Button 1`, otherwise `Button 2`
- `relay_count` `3`: `touch.x <= 3` is `Button 1`, `touch.x <= 7` is `Button 2`, otherwise `Button 3`

The example sets `relay_count` to `"2"`. The shared package defaults to the same value.

## Add the component in ESPHome

1. Put `tx_ultimate_local.yaml` where the example expects the package: `/config/esphome/common/tx_ultimate_local.yaml`.
2. Create a device YAML modeled on `bedroom-switch-example.yaml`. Set `name`, `friendly_name`, and `relay_count`, include the package, and fill in API, OTA, and Wi-Fi.
3. Provide ESPHome secrets `wifi_ssid` and `wifi_password`.
4. Compile with ESPHome. The package fetches `tx_ultimate_touch` from GitHub unless you change `external_components`.

The package currently loads the component like this:

```yaml
external_components:
#  - source: /config/esphome/my_components
  - source:
      type: git
      url: https://github.com/SmartHome-yourself/sonoff-tx-ultimate-for-esphome
      ref: main
    components: [tx_ultimate_touch]
```

ESPHome needs network access at compile time to fetch that Git source. The commented line is a local-source alternative; this repository does not include the files that path would load.

The shared package targets `esp32` / `esp32dev` with the `esp-idf` framework. It enables the Home Assistant API and a Home Assistant time source. The example adds API encryption for that connection.

## Example: `bedroom-switch-example.yaml`

```yaml
substitutions:
  name: "bedroom-switch"
  friendly_name: "Bedroom Switch"
  relay_count: "2"

packages:
  fuzzy.tx-ultimate: !include /config/esphome/common/tx_ultimate_local.yaml

api:
  encryption:
    key: "xxxx"

ota:
  - platform: esphome
    password: "xxxx"

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

  ap:
    ssid: "Bedroom-Switch"
    password: "xxxx"

captive_portal:
```

What each part does:

- **`substitutions`**: `name` and `friendly_name` become the ESPHome device name and friendly name from the package (`esphome.name: ${name}` and `esphome.friendly_name: ${friendly_name}`). The package uses those values for the restart switch and media player names as well. `relay_count: "2"` selects the two-button release mapping above.
- **`packages`**: includes the shared TX Ultimate package under the key `fuzzy.tx-ultimate`. That package supplies the component, UART, entities, and scripts.
- **`api.encryption.key`**: placeholder `"xxxx"`. Replace it with the encryption key for the Home Assistant API.
- **`ota`**: ESPHome OTA with placeholder password `"xxxx"`.
- **`wifi`**: SSID and password from secrets. Fallback AP SSID `Bedroom-Switch` and placeholder password `"xxxx"`.
- **`captive_portal`**: enabled, matching the shared package.

The shared package also defines defaults the example does not override, including LED colors and brightness, `vibra_time`, `button_on_time`, and the GPIO substitutions used by the package. Change those in `tx_ultimate_local.yaml` or by setting the same substitution names in the device YAML.

## Shared package defaults the example inherits

`tx_ultimate_local.yaml` sets project metadata `smarthomeyourself.tx_ultimate` version `1.0`, debug logging, captive portal, and SNTP time in addition to Home Assistant time.

Entities and hardware blocks defined there include:

- GPIO switches `L1`, `L2`, and `L3`; template switches for button LEDs and `Nightlight`; `Vibration`; `Touch Panel Power`; an internal audio amplifier switch; and a restart switch
- A 28-LED WS2811 `NeoPixel Light` plus partitions for button LEDs, top LEDs, and the nightlight group
- I2S audio and media player `${friendly_name} Player`
- UART `my_uart`, used by `tx_ultimate_touch`

On boot, the package runs `refresh_led_default`. Touch automations then apply the configured LED colors, brightness, and effects for press, long press, multi-touch, and swipes.

## What these files do not document

This repository does not contain the `tx_ultimate_touch` source, a secrets file, a license, or a flashing guide. The YAML files do not describe wiring, or any `tx_ultimate_touch` options beyond `id`, `uart`, and the automations listed above. Replace the example placeholders (`xxxx`) before compiling.
