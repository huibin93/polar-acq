# Polar ACQ Android

Polar ACQ Android is a Kotlin Android data collector for Polar BLE sensors.

The first target is a small, practical acquisition app that can connect to Polar
heart-rate sensors, stream data, and save local CSV files for later analysis.

## Current Scope

- Android Kotlin app.
- Polar H10 first, with H9 support for HR/RR-only collection.
- Real-time HR/RR collection through the Bluetooth Heart Rate Service.
- H10 raw ECG and accelerometer streaming through Polar BLE SDK.
- Local CSV export in app-controlled storage.
- Documentation-first project setup before implementation.

## Repository Layout

```text
polar-acq-android/
  app/                  Android application module
  doc/                  Requirements and technical notes
  third_party/          Optional local SDK checkout or vendored artifacts
```

## Documents

- [Requirements](doc/requirements.md)
- [Polar SDK Dependency Strategy](doc/polar-sdk-dependency.md)

