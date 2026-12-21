# ESP32 BLE Tracker

> An affordable personal-item tracker prototype using ESP32-S3 and Bluetooth Low Energy.

![Platform](https://img.shields.io/badge/Platform-ESP32--S3-1F6FEB?style=flat-square)
![Radio](https://img.shields.io/badge/Radio-BLE-008C95?style=flat-square)
![Prototype](https://img.shields.io/badge/Prototype-BLE%20verified-238636?style=flat-square)
![Location](https://img.shields.io/badge/Location%20reporting-Unverified-9A6700?style=flat-square)

## Overview

This project explores a small, affordable wireless tracker for the owner's personal belongings, with a low-power design and location reporting as its original objectives. The prototype uses an ESP32-S3 development board and the OpenHaystack ecosystem.

The work documented here covers hardware setup, firmware flashing, BLE advertisement validation and the Macless Haystack software experiments performed through 21 December 2026.

## Prototype at a glance

| Component | Recorded configuration |
| :-- | :-- |
| Microcontroller | ESP32-S3-N16R8 |
| Flash / PSRAM | 16 MB / 8 MB |
| Radio | Bluetooth Low Energy (BLE) |
| Firmware tooling | Go, TinyGo, Go Haystack, esptool |
| Development environments | Ubuntu and Windows |
| Reporting experiments | Macless Haystack, Docker and Apple account authentication |

## System investigated

```mermaid
flowchart LR
    A[ESP32-S3 prototype] -->|BLE advertisement| B[Nearby receiver]
    B -. Intended reporting path .-> C[Find My ecosystem]
    C -. Retrieval under investigation .-> D[Macless Haystack]
    classDef verified fill:#e6f4ea,stroke:#238636,color:#17251b
    classDef pending fill:#fff4ce,stroke:#9a6700,color:#3b2900
    class A,B verified
    class C,D pending
```

The solid link represents the local BLE reception demonstrated on Windows. The dotted links are the architecture investigated, **not verified end-to-end operation**.

## Progress recorded

| Milestone | Status |
| :-- | :-- |
| ESP32-S3 identified and serial connection established | Completed |
| Go and TinyGo environment installed | Completed |
| Tracker keys generated | Completed |
| Firmware flashed using esptool; hash verification passed | Completed |
| Local BLE advertisement detected | Completed |
| Macless Haystack container image built | Completed |
| Apple registration / trusted-device authentication explored | Attempted |
| End-to-end location retrieval | Not verified |

### BLE validation

A Windows BLE scan detected a 27-byte manufacturer advertisement associated with the tracker. The recorded received signal strength was approximately **−56 dBm**, and the observed address matched the first configured tracker key.

This confirms local advertising and detection during that test. It does not establish a tracking range, battery lifetime, successful relay by an iPhone or retrieval of a location report.

## Documentation

- [Hardware and development environment](docs/hardware-and-tools.md)
- [Firmware flashing and BLE validation](docs/firmware-and-validation.md)
- [Macless Haystack experiments](docs/macless-haystack.md)

## Scope

This repository is a historical record of work performed to date, not a finished product or a release of firmware. Original binaries, tracker keys, credentials, authentication tokens, unredacted logs and precise location data are deliberately excluded. No PCB, commercial deployment or battery-life testing is represented as completed.

Use is limited to the owner's belongings and devices used with consent.

## Acknowledgements

The prototype investigated the OpenHaystack, Go Haystack and Macless Haystack ecosystem alongside Espressif's ESP32-S3 and esptool utilities. These are upstream projects; their source code is not reproduced here.
