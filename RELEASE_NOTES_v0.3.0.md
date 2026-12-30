# DODENA ANGIRA v0.3.0

## New

- **Listening almost without a pause.** The anchor now searches for beacons and paired iPhones about 70 % of the time, up from 8 %, and reports a value every 10 seconds. Changes of the room are noticed sooner, and iPhones that rarely send are missed less often.
- **Adjustable share of the radio.** `scan_window` in `angira.yaml` leaves more time for Thread if the connection to Home Assistant is weak.
- The button "AKUDIKO Schnellmessung" is gone, because the anchor always measures at this pace.

## Upgrade notes

1. Replace the folder `angira`.
2. Set the version in `angira.yaml` and in your own copies of it to 0.3.0.
3. Install the firmware on every anchor.
4. Optional: exclude the entity "AKUDIKO Anker Messwerte" from the recorder of Home Assistant, because it now changes every 10 seconds.
