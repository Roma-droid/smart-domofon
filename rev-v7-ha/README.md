# SmartIntercom rev v7 WiFi + VIZIT + Home Assistant

ESPHome configuration starter for the SmartIntercom rev v7 WiFi / ESP8266 board, using the upstream SmartIntercom firmware packages.

> **Status:** source configuration published; not yet compiled or tested on a physical rev v7 board. Do not treat this as a verified binary release.

## Features

- Wi-Fi credentials are configured directly in `domofon.yaml`
- No browser-based Wi-Fi setup / ESPHome Captive Portal
- ESPHome native API connection to Home Assistant (automatic discovery)
- OTA updates after initial USB flash
- Keeps the upstream board's call detection, button, relay and intercom logic

## Files

- `domofon.yaml` — ESPHome build configuration

## Build and flash

1. Open `domofon.yaml`.
2. Replace `YOUR_WIFI_SSID` and `YOUR_WIFI_PASSWORD` with your home Wi-Fi network name and password.
3. Replace `CHANGE_THIS_OTA_PASSWORD` with a unique OTA password.
4. Install ESPHome (Home Assistant add-on or ESPHome CLI).
5. Validate/compile the YAML in ESPHome.
6. Flash the first build by USB using the correct ESP8266 serial adapter and board settings.
7. After boot, the device should connect to the Wi-Fi network configured in the YAML.
8. Add it in Home Assistant under **Settings → Devices & services → ESPHome** if it is not discovered automatically.

The upstream base package still defines a fallback recovery access point. It does not include the Captive Portal component and therefore does not provide a web page for Wi-Fi configuration.

## VIZIT wiring notes

The upstream SmartIntercom hardware guide describes installation in the apartment handset's incoming line, with the building line connected to `Line + / Line -` and the handset side to `Intercom + / Intercom -`. Follow the board's printed terminal labels and the official schematic for your exact revision.

- Disconnect power before changing wires.
- Photograph and label the original connections first.
- Verify the board and VIZIT model are compatible with a **coordinate** intercom system; this design is not for digital address-bus systems.
- Do not connect ESP8266 GPIO directly to the intercom line.
- If the intercom stops working normally, disconnect the SmartIntercom board and restore the original wiring before troubleshooting.

## Home Assistant entities

The upstream ESPHome package exposes its own entities and actions. Typical call-action states documented by the upstream project include `none`, `open_sw`, `open_hw`, `open_auto`, `reject_sw`, `reject_hw`, and `reject_auto`. Exact entity IDs depend on the ESPHome device name and package version.

## Important

This project references upstream ESPHome package files from Anonym-tsk/smart-domofon. Keep upstream attribution and licenses intact. A compiled firmware binary should only be published after validating the build and testing the exact board revision.
