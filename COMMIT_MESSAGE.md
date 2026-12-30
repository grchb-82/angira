# Commit title

feat: listen for beacons almost without a pause (v0.3.0)

# Commit note

Measure in sections of 10 seconds one after the other instead of 5 seconds every 30 seconds.

- Listen 45 ms of every 60 ms, with gaps that the retries of a Thread router can use
- Make the share adjustable with the substitution "scan_window"
- Start a measurement again if its end was not reported within 20 seconds
- Do not listen without a connection to Home Assistant, so that Thread can recover
- Remove the button for fast measurements
