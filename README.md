# Sadi CNC

Sadi CNC is a Qt 6 / C++ Android application with a native 3D viewport and STEP import support.

## Android build

The GitHub Actions workflow builds the pinned Open CASCADE Technology (OCCT) 8.0.1 dependencies for Android arm64, installs Qt 6.8.3 for Android, builds the APK, and publishes it as a workflow artifact.

- Workflow: **Sadi CNC Android APK**
- Trigger: push to `main` or `build/**`, or manual dispatch
- ABI: `arm64-v8a`
- Android platform: API 26+
- APK artifact: `sadi-cnc-android-arm64` (retained for 14 days)

This public build mirror contains source and build configuration only. Android signing credentials, Sauce Labs credentials, and other secrets are not stored in this repository.

## Third-party components

OCCT is checked out from its upstream repository at the pinned `V8_0_1` tag during CI. Review the upstream OCCT license and exception before redistributing binaries.
