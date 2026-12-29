# DODENA ANGIRA v0.2.0

## New

- **iPhones as beacons.** The anchor recognizes every iPhone that was paired with an AKUDIKO, although it keeps changing its Bluetooth address. Nothing has to be set up on the anchor.
- **Protected keys.** The AKUDIKO integration encrypts the keys for each anchor individually. The anchor keeps them in memory only and deletes them as soon as the consent for a beacon is removed.
- The entity "AKUDIKO iPhone Schluessel" shows whether the keys have arrived.

## Upgrade notes

1. Update the AKUDIKO integration to 0.7.7 or newer and restart Home Assistant.
2. Replace `angira.yaml` and the folder `angira`.
3. In your own copies of `angira.yaml`, set the version to 0.2.0 and add this line below `packages:`

   ```yaml
     phones: !include angira/packages/phones.yaml
   ```
4. Install the firmware on every anchor.

## Known limitations

- Many iPhones send little or nothing while they are locked, so their location may be outdated until they are used again.
