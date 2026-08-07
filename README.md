# FieldScope C5 · Bluefy dashboard

A static, privacy-first Bluetooth dashboard for the ESP32-C5 FieldScope firmware. Open this page inside [Bluefy](https://apps.apple.com/app/bluefy-web-ble-browser/id1492822055) on iPhone, connect to `C5 FieldScope`, and survey nearby Wi-Fi access points and BLE advertisements.

## What stays private

The GitHub Pages site contains only the dashboard code. Results are exchanged directly between the iPhone and the ESP32-C5 using Bluetooth Low Energy. Map samples are saved in that browser's local storage until you export or clear them.

## Use

1. Open the Pages link in Bluefy.
2. Tap **Connect C5** and select `C5 FieldScope`.
3. Tap **Run live survey**.
4. Optionally use iPhone location and save samples while walking through your area.

Use only for your own equipment and spaces. RSSI is a rough proximity reading, not an exact location, direction, or identity signal.