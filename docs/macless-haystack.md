# Macless Haystack experiments

[← Project overview](../README.md)

## Objective investigated

The software-side work investigated whether Macless Haystack could supply an owner-authorized location retrieval interface without requiring a Mac as the host for the workflow.

## Environment work recorded

The initial work encountered Docker availability limitations. Later experiments progressed to building a Macless Haystack CoreADI Docker image.

| Experiment | Outcome recorded |
| :-- | :-- |
| CoreADI Docker image build | Succeeded |
| CoreADI executable and emulator file check | Present |
| Python dependency installation | Succeeded |
| Macless Haystack container operation | Earlier containers exited with status 1 |
| Apple account registration / authentication | Reached trusted-device 2FA prompt |
| Subsequent account login | User reported logging in with a new Apple account |
| Successful retrieval of tracker location | Not established |

### Python packages recorded

| Package | Version |
| :-- | :-- |
| FindMy | 0.10.1 |
| Anisette | 1.2.4 |
| aiohttp | 3.14.5 |
| bleak | 3.0.2 |
| unicorn | 2.1.4 |

## Result at the end of the reviewed record

Software dependencies and container build work progressed, but a successful image build or account sign-in alone does not prove that the reporting service is functioning or that the tracker produces retrievable location reports.

Local BLE detection remains the verified functional milestone. End-to-end tracking remained unverified at the time of this documentation.

Only the user's own devices and accounts were in scope. Account identifiers, authentication information, security material, location reports and raw diagnostic output are not included.
