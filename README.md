# Govee Offline (H617C)

A minimal Android app project for direct Bluetooth LE control of a Govee H617C strip.

## Included
- Large power toggle
- Hue/saturation colour wheel
- Brightness slider
- Bluetooth LE scanning and device selection
- No Wi-Fi, cloud API, account, analytics, or `INTERNET` permission

## Important status
This is an initial source project, **not a compiled APK**. It has not been tested against your physical H617C. BLE packet format is based on public community protocol documentation; firmware variants may behave differently. The first scan currently lists nearby BLE devices so you can choose the strip. Select the H617C entry, not headphones or unrelated devices.

## Build an APK
1. Install Android Studio on a computer.
2. Open this `GoveeOffline` folder as a project.
3. Let Android Studio sync Gradle (the computer needs internet for the first dependency download).
4. Choose Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Install the generated APK on your Samsung S22.
6. Enable Bluetooth, grant Nearby devices permissions, scan, and select the H617C.

The installed app itself has no internet permission and does not need Wi-Fi.

## Privacy
The manifest requests only Bluetooth scan/connect permissions (plus legacy Bluetooth permissions capped at Android 11). `neverForLocation` is set on Bluetooth scanning. No location permission and no internet permission are declared.

## Protocol reference
The H617C community documentation identifies a 20-byte Govee BLE command frame, XOR checksum, power action `0x01`, brightness action `0x04`, and segmented RGB colour action `0x05` with mode `0x15`.
