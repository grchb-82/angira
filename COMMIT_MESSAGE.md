# Commit title

feat: measure iPhones paired with AKUDIKO (v0.2.0)

# Commit note

Recognize iPhones that were paired with an AKUDIKO and report their signal strength like that of other beacons.

- Receive the keys of the registered iPhones from the AKUDIKO integration, sealed for this anchor
- Keep the keys in memory only and delete them when a beacon is revoked
- Report the state of the keys in the entity "AKUDIKO iPhone Schluessel"
- Give the main loop a stack of 16 KB for the decryption
- Add the example for secrets.yaml and a .gitignore
