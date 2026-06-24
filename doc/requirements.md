# Polar ACQ Android Requirements

## Goal

Build an Android Kotlin application that collects data from Polar BLE sensors and
saves the collected stream data for analysis.

The app should start with a focused acquisition workflow instead of a large demo
surface. It should be easy to connect a sensor, choose streams, start collection,
stop collection, and retrieve saved files.

## Target Devices

### Primary

- Polar H10

### Secondary

- Polar H9
- Polar Verity Sense, later if optical PPG and SDK Mode workflows become needed
- Polar 360, later if headless optical sensor workflows become needed

## Data Types

### H10

- Heart rate in BPM
- RR intervals in milliseconds
- ECG samples
- Accelerometer samples
- Battery level and basic device information

### H9

- Heart rate in BPM
- RR intervals in milliseconds

H9 does not support Polar Measurement Data streaming, so ECG and accelerometer
collection should be hidden or disabled for H9.

## Acquisition Modes

### Normal Streaming Mode

Use this mode for the MVP.

Normal streaming can collect HR/RR and H10 raw streams such as ECG and ACC. This
is the practical default when HR/RR and raw sensor data are both needed.

### SDK Mode

SDK Mode can expose wider sensor settings on supported devices, such as extra
sampling-rate and range options. It is not the MVP default.

Important limitation: when SDK Mode is enabled, device algorithms are disabled.
Computed values such as HR, PP, and RR may no longer be available. The app should
make this tradeoff explicit before enabling SDK Mode.

## MVP Workflow

1. Request required Bluetooth permissions.
2. Scan nearby Polar devices.
3. Let the user select a device or enter a printed Polar device ID.
4. Connect to the selected device.
5. Show device connection state and ready features.
6. Allow stream selection:
   - HR/RR
   - ECG
   - ACC
7. Query stream settings before starting ECG or ACC.
8. Allow the user to choose ACC sample rate and range when available.
9. Start acquisition.
10. Write selected streams to CSV files.
11. Stop acquisition and close files cleanly.
12. Disconnect and release SDK resources.

## CSV Output

Use one CSV file per stream per session.

Recommended filenames:

- `session_<timestamp>_hr.csv`
- `session_<timestamp>_rr.csv`
- `session_<timestamp>_ecg.csv`
- `session_<timestamp>_acc.csv`

Recommended columns:

### HR

```text
device_id,received_at_ms,hr,corrected_hr,ppg_quality,contact_supported,contact
```

### RR

```text
device_id,received_at_ms,rr_ms
```

### ECG

```text
device_id,received_at_ms,sensor_timestamp_ns,voltage_uv
```

### ACC

```text
device_id,received_at_ms,sensor_timestamp_ns,x_mg,y_mg,z_mg
```

## Android Permissions

The app needs Android Bluetooth permissions:

- `BLUETOOTH_SCAN`
- `BLUETOOTH_CONNECT`
- `BLUETOOTH`
- `BLUETOOTH_ADMIN`
- `ACCESS_FINE_LOCATION` for Android 11 and older scan behavior
- `ACCESS_COARSE_LOCATION` for Android 11 and older scan behavior

If acquisition continues while the app is backgrounded, add a foreground service
in a later phase.

## Non-Goals For MVP

- Cloud sync
- User accounts
- Firmware update
- Full Polar watch support
- Medical diagnosis or life-critical monitoring
- Long-running background collection before the foreground service is designed

## Engineering Notes

- Prefer official Polar BLE SDK APIs on Android.
- Keep the MVP app small and independent from Polar's large example app.
- Do not copy the entire Polar SDK source tree into the app module.
- Treat PMD and PSFTP as Polar-private implementation details unless using the
  official SDK wrapper.
- Keep data files in app-specific external storage first. Add export/share later.

