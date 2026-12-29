# DODENA ANGIRA v0.1.0

First release of the Bluetooth anchor for AKUDIKO on an ESP32-C6 dev board.

## Features

- Measures the signal strength of all beacons registered in the AKUDIKO integration, with a fixed MAC address or as an iBeacon
- Is added in the integration options under "Weiterer Anker" with area, deck and optional coordinates
- Receives the beacon list from the integration; nothing is configured in ESPHome and no beacon is stored on the device
- Measures every 30 seconds, and every 10 seconds while a location view is open
- Ignores all other Bluetooth devices: they are neither stored nor reported
- Measurement can be switched off in Home Assistant
- Discards outdated measurements when the connection to Home Assistant is lost
- ESPHome over Thread with encrypted API and updates, without Wi-Fi or Matter
- Several anchors can share one set of firmware files

## Installation

Requires ESPHome 2026.12.0 or newer, a Thread border router and the DODENA AKUDIKO integration. The first installation is done via USB. See `README.md`.

## Known limitations

- iPhones paired with an AKUDIKO are not measured, because the integration hands their keys to AKUDIKO devices only.
- Thread and Bluetooth share one radio. The anchor works as a Thread end device and needs good reception to a Thread router or border router.
