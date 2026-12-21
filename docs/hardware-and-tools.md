# Hardware & development environment

[← Project overview](../README.md)

## Hardware used

| Item | Recorded detail |
| :-- | :-- |
| ESP32-S3 module | ESP32-S3-N16R8 |
| Flash capacity | 16 MB |
| PSRAM capacity | 8 MB |
| Serial bridge | CH343 USB serial |
| Later USB enumeration | Native USB Serial/JTAG |
| Radio selected | BLE |

The prototype development used an ESP32-S3 board. No custom PCB has been fabricated or verified in the reviewed record.

## Development tools

| Tool | Recorded version / role |
| :-- | :-- |
| Git | 2.56.1 — repository tooling |
| Go | 1.27.4 — host tools |
| TinyGo | 0.44.0 — embedded tooling |
| esptool | 5.7.0 in the earlier Ubuntu environment — flash programming |
| Python / pyserial | Earlier Ubuntu serial-programming environment |
| Go Haystack | Tracker key and firmware workflow |

## Serial connection history

- Ubuntu initially did not detect a usable USB serial connection.
- The USB serial device was subsequently recognized; a serial interface appeared as `/dev/ttyACM0`.
- Windows enumerated the CH343 bridge as COM9.
- Native ESP32-S3 USB Serial/JTAG later appeared as COM10.

The port names above describe the observed development setup, not fixed port assignments.

## Technical design discussion

The project compared traditional Bluetooth, BLE, Wi-Fi and Zigbee as wireless options. BLE was selected for the tracker prototype because it supports short, low-power advertisements and compatibility with nearby smartphone BLE receivers. Zigbee was discussed as a different approach for networks with dedicated receivers and mesh routers.

The intended compact form factor and multi-day operation were design objectives only; measured power consumption and battery endurance are not yet recorded.
