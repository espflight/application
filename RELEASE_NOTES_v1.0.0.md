# ESPFlight Application v1.0.0

Release notes for the first Android release baseline of the ESPFlight Application. This maintained copy clarifies current distribution status without changing the historical release tag.

ESPFlight Application is the official companion app for discovering, configuring, monitoring, and controlling compatible ESPFlight-based drones.

## Highlights

- Automatic discovery of compatible ESPFlight controllers
- Live telemetry and connection status
- ARM / DISARM control
- Beginner and Advanced control modes
- Head Lock
- Takeoff and Landing flows
- PID configuration and tuning
- Flight-state and failsafe feedback
- ESPFlight Protocol (EFP) compatibility
- English and Persian interface support

## Validated Release Baseline

This release was validated with:

- ESPFlight Firmware v1.0.0
- ESPFlight Hardware Reference v1.0
- Android application ID: `com.espflight.app`
- Application version: `1.0.0`

The assisted Landing flow uses the validated application throttle ramp from 1500 to 1050 over approximately 3 seconds. Firmware safety and final-disarm conditions remain authoritative.

## Release Assets

The published release page had no attached APK or checksum assets when checked on 29 November 2026. The following filenames describe the expected release files, not current availability.

- `ESPFlight_Application_v1.0.0.apk`
- `ESPFlight_Application_v1.0.0.sha256`

Previously documented APK SHA-256 (not independently verified against an attached binary):

`936d1065f7f7a5efcbe303851db138e64e33983be88ee9dd29763d761a0d2025`

## Installation

Check the [official application page](https://espflight.com/app/) or [GitHub release page](https://github.com/espflight/application/releases/tag/v1.0.0). Stop if the official APK or checksum is unavailable, or if the computed hash does not match.

Android may ask for permission to install applications from the browser or file manager used to open the APK. Review the prompt carefully and disable that permission again afterward if you do not need it.

## Safety

ESPFlight Application can control real motors and flying hardware. Verify the connected drone, control directions, ARM / DISARM behavior, and failsafe operation before flight. Perform initial tests with propellers removed whenever practical.

## License

ESPFlight Application is proprietary software. Copyright © 2026 ESPFlight. All rights reserved.

The open-source licenses covering ESPFlight Firmware and the open-hardware license covering the ESPFlight Hardware Reference do not apply to the ESPFlight Application.

**Learn. Build. Fly.**

https://espflight.com
