# Firmware & BLE validation

[← Project overview](../README.md)

## Development history

### 17 November 2026 — Ubuntu setup

USB detection and access to the serial interface were investigated. A Python virtual environment and esptool/pyserial tooling were installed for development and troubleshooting.

### 27–29 November 2026 — Windows prototype

Git, Go, TinyGo and Go Haystack were installed. Tracker key files were generated locally. Direct flashing through the TinyGo workflow repeatedly encountered ESP bootloader synchronization failures.

The subsequent esptool workflow successfully programmed the tracker binary and additional debugging/fixed builds. The flashing process reported hash verification.

**Result:** programming succeeded; the firmware's radio behaviour was then checked separately.

## Local radio test

| Test detail | Recorded result |
| :-- | :-- |
| Receive environment | Windows BLE scan |
| Advertisement | Detected |
| Manufacturer advertisement length | 27 bytes |
| Received signal strength | Approximately −56 dBm |
| Observed identifier comparison | Matched the first configured tracker key |

### What the result establishes

- The ESP32-S3 emitted a locally detectable BLE advertisement.
- The detected identifier matched the configured tracker during the recorded test.
- The earlier flashing attempts did not prevent a successful local radio demonstration.

### What the result does not establish

- A quantified detection distance or RF coverage.
- Delivery of a location report by the Find My network.
- Successful retrieval of a location by the owner.
- Battery runtime or power consumption.

RSSI is a receive-side measurement for that particular test, not a universal range measurement. No raw scan packet or device address is included here because it can identify the tracker.

## Evidence note

This summary is reconstructed from the recorded project discussions and development history. Source binaries, private keys and raw logs have not been included.
