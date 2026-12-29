# Commit title

feat: add DODENA ANGIRA firmware v0.1.0

# Commit note

Add ESPHome firmware that turns an ESP32-C6 dev board into a Bluetooth anchor for AKUDIKO over Thread.

- Measure registered MAC beacons and iBeacons and report their signal strength to the AKUDIKO integration
- Receive the beacon list from the integration and never store it on the device
- Scan for 5 s every 30 s, and every 10 s while a location view is open
- Join Thread as an end device, because a router cannot share the radio with Bluetooth scans
- Clear the last measurement when Home Assistant disconnects, so it is not taken for a new one
- Add uptime, Thread role and restart button
