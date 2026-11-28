# ESPFlight Application

**Learn. Build. Fly.**

**Official configuration and control application for the ESPFlight platform.**

[Website](https://espflight.com) · [Build v1.0](https://github.com/espflight/docs/blob/main/BUILD_V1.0.md) · [Documentation](https://espflight.com/docs/) · [Firmware](https://github.com/espflight/firmware) · [Hardware Reference](https://github.com/espflight/hardware)

ESPFlight Application provides the user interface for discovering, configuring, monitoring, and controlling compatible drones running ESPFlight Firmware.

The application works together with ESPFlight Firmware to provide a practical interface for setup, telemetry, flight control, and experimentation.

## Current Release

**ESPFlight Application v1.0.0** is the documented Android release baseline. The [release page](https://github.com/espflight/application/releases/tag/v1.0.0) is published, but its APK and checksum assets were not attached when checked on 29 November 2026.

The release APK was validated with ESPFlight Firmware v1.0.0 and the ESPFlight Hardware Reference v1.0.

Check the [official application page](https://espflight.com/app/) and the [v1.0.0 Release](https://github.com/espflight/application/releases/tag/v1.0.0) for availability. Do not proceed with installation until the official APK and checksum are available and the computed SHA-256 matches.

Expected release assets (not confirmed available):

- `ESPFlight_Application_v1.0.0.apk`
- `ESPFlight_Application_v1.0.0.sha256`

Previously documented SHA-256 for the v1.0.0 APK (not independently verified against a downloadable file):

`936d1065f7f7a5efcbe303851db138e64e33983be88ee9dd29763d761a0d2025`

Do not download or install repackaged versions of ESPFlight Application from untrusted sources.

## Start with ESPFlight v1.0

For the complete path from hardware and firmware setup to validation and first controlled flight, see:

**[Build ESPFlight v1.0](https://github.com/espflight/docs/blob/main/BUILD_V1.0.md)**

## Features

ESPFlight Application provides:

* Automatic discovery of compatible ESPFlight controllers
* Drone connection and status monitoring
* Live telemetry
* Flight controls
* ARM / DISARM control
* Beginner and Advanced control modes
* Head Lock mode
* PID configuration
* Flight-state monitoring
* Configuration tools
* Compatibility with ESPFlight Protocol (EFP)

Available features may depend on the firmware version and hardware configuration.

## Compatibility

ESPFlight Application is designed for use with compatible versions of ESPFlight Firmware.

The firmware and application must implement compatible ESPFlight Protocol (EFP) behavior. The name EFP does not change the underlying compatibility checks.

For the v1.0 release baseline, use ESPFlight Application v1.0.0 with ESPFlight Firmware v1.0.0 and compatible ESPFlight-based hardware.

## Accounts, boards and support

The maintained platform documentation describes verified email accounts for local control, nonexclusive association of multiple compatible boards with an account, and online account services separate from local Wi-Fi flight communication. A board association is not proof of physical ownership or control authority. Voluntary donations do not unlock features or grant special account access in the current documented model.

These statements describe the maintained platform model, not proof that an older released APK implements the latest source changes. Check the [application guide](https://espflight.com/docs/) and release availability before use.

## Source Code

ESPFlight Application is proprietary software.

The Application source code is not published in this repository and is not released under an open-source license.

The open-source status of ESPFlight Firmware and the open-hardware status of ESPFlight Hardware Reference do not apply to the ESPFlight Application.

## Independent Products

Independent Makers, developers, engineers, teams, and businesses may create hardware, kits, and products that work with the ESPFlight Application, subject to the applicable ESPFlight licenses and Brand Policy.

Independent products should direct users to official ESPFlight distribution channels to obtain the Application.

The ESPFlight Application itself may not be repackaged or presented as software belonging to an independent product or brand without authorization.

## Safety

ESPFlight Application can control real motors and flying hardware.

Before flight:

* Verify the connected drone.
* Verify firmware and hardware configuration.
* Verify control directions.
* Verify ARM / DISARM operation.
* Verify failsafe behavior.
* Complete initial bench validation without propellers before attempting flight.
* Keep people, animals, and property clear during testing.

Use ESPFlight responsibly and follow applicable local laws and safety requirements.

## License

ESPFlight Application is proprietary software.

Copyright © 2026 ESPFlight. All rights reserved.

See [LICENSE.md](LICENSE.md) for the applicable terms.

## ESPFlight

**Learn. Build. Fly.**

https://espflight.com
