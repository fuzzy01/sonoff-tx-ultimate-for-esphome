# TX Ultimate ESPHome configuration

This repository currently contains one file: `tx_ultimate_local.yaml`, an [ESPHome](https://esphome.io/) device configuration. The ESPHome project metadata names it `smarthomeyourself.tx_ultimate` (version `1.0`), with device name `tx-ultimate` and friendly name `TX Ultimate`.

The configuration targets an ESP32 (`board: esp32dev`) using the `esp-idf` framework. It pulls the custom ESPHome component `tx_ultimate_touch` from GitHub at compile time. That component’s source is not in this repository.

## What `tx_ultimate_local.yaml` configures

Substitutions at the top of the file set names, `relay_count` (`"2"`), LED colors and brightness, effect names, timing (`vibra_time`, `button_on_time`), and GPIO pin assignments.

The YAML then defines:

- **ESPHome core:** debug logging (several log tags set to `INFO`), Home Assistant native API, ESPHome OTA, Wi-Fi from secrets `wifi_ssid` and `wifi_password`, a fallback access point, captive portal, and time from Home Assistant plus SNTP.
- **External component:** `tx_ultimate_touch` from `https://github.com/SmartHome-yourself/sonoff-tx-ultimate-for-esphome` on `main`. A local path `/config/esphome/my_components` is present but commented out.
- **Switches:** GPIO switches `L1`, `L2`, and `L3`; template switches `LEDS Button 1`–`3` and `Nightlight`; `Vibration` (turns off after `vibra_time`); `Touch Panel Power`; an internal audio amplifier switch; and a restart switch.
- **Lights:** a 28-LED WS2811 strip (`NeoPixel Light`) with Rainbow and Pulse effects, plus partitions for button LEDs, top LEDs, and a nightlight group.
- **Audio:** I2S speaker, mixer, and resampler, exposed as media player `TX Ultimate Player` (WAV, 16 kHz, mono). Turning the player on or unmuting it enables the amplifier pin; turning it off or muting disables it.
- **UART:** 115200 baud, used by `tx_ultimate_touch`, with RX debug logging.
- **Events:** `Button 1`–`3` (`short_release`, `long_release`) and `Button All` (`multi_touch_release`, `swipe_left`, `swipe_right`).
- **Touch handling:** press, release, long-touch release, swipe left/right, and full-touch release drive LED feedback, vibration, and event triggers. Which button events fire depends on `relay_count` and the reported touch position.
- **LED scripts:** restore default button and nightlight LEDs, and briefly show configured top-LED colors and effects for touch, long press, multi-touch, and swipes.

`binary_sensor:` is present with no sensors defined.

## Prerequisites the config implies

- **ESPHome**, able to compile an ESP32 `esp-idf` configuration and resolve the git `external_components` entry.
- A Wi-Fi secrets file providing `wifi_ssid` and `wifi_password` (`!secret` references in the YAML).
- Network access at compile time to fetch `tx_ultimate_touch` from the GitHub URL above (unless that block is changed to a local source).
- Home Assistant is implied by the native `api:` block and the Home Assistant time platform. The YAML does not describe pairing or discovery steps.

## How to use or flash

`tx_ultimate_local.yaml` does not include install, compile, or flash instructions. Use the file with ESPHome as an ESPHome device configuration. After a firmware image is running, the config enables ESPHome OTA (`ota: platform: esphome`).

## What this repository does not document

This checkout contains no component source, secrets file, license, or setup guide. The YAML also does not explain hardware identity beyond the device and project names, wiring, or how touch positions map to physical keys beyond the `relay_count` position checks in the scripts.
