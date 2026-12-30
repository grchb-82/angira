# DODENA ANGIRA v0.3.1

## Changed

- **The file of a device stays as it is.** `angira.yaml` and your copies of it now only contain the names and your own values. The version and the list of building blocks are in `angira/firmware.yaml`, so an update no longer needs any change in the files of your anchors.
- **Firmware from GitHub.** The file of a device can load the current firmware directly from this repository. The section for it is included as a comment.

## Upgrade notes

1. Replace the folder `angira` and the file `angira.yaml`.
2. Change your own copies one last time: keep the names and values such as `scan_window`, and take the section `packages:` from the new `angira.yaml`. Remove the line `firmware_version`.
3. Install the firmware on every anchor.
