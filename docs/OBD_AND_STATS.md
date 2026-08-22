# OBD-II and Vehicle Stats

Pip-OS can show live vehicle information from a Bluetooth ELM327 OBD-II adapter.

## What You Need

- A vehicle with an OBD-II port.
- A powered, discoverable Bluetooth ELM327-compatible adapter.
- Android Bluetooth enabled.
- Bluetooth scan/connect permission granted to Pip-OS.

Pairing the adapter in Android settings first is optional. Pip-OS tries a direct connection before it requests a bond.

Pip-OS scans both Classic Bluetooth and BLE advertisements so it can show as many nearby devices as Android exposes. The ELM327 data connection itself uses the Classic Bluetooth Serial Port Profile (SPP), so BLE-only OBD adapters are not supported by this connection path.

## Find and Select the Adapter

1. Plug the ELM327 adapter into the car's OBD-II port.
2. Turn the ignition/accessory power on.
3. Open `SET > OBD-II`.
4. Tap `SCAN` and allow the scan to finish. Pip-OS combines remembered paired devices with two Classic discovery passes and a staged BLE scan, and joins a system scan that is already running. OBD auto-connect pauses during discovery.
5. Tap the adapter in `NEARBY BLUETOOTH DEVICES`. `PAIRED` means Android already has a bond; `DIRECT` means it does not.
6. Pip-OS connects and checks for a valid ELM327 response. A successful adapter is saved automatically by Bluetooth name and MAC address, and auto-connect is enabled.
7. Optional: adjust the auto-connect retry interval from 5 to 300 seconds.

After the adapter has been saved, use `CONNECT` in `SET > OBD-II` or `QUICK CONNECT` on `STATS`.

If a head unit rejects app-owned Classic discovery and exposes Android Companion Device Setup, Pip-OS opens Android's system-managed device picker automatically. Select the adapter there to continue validation and connection. Head units without that Android feature cannot provide this picker.

## Connection Compatibility Fallback

For the widest head-unit and adapter compatibility, Pip-OS tries the selected or saved MAC address in this order:

1. Direct insecure SPP.
2. Secure SPP.
3. If both fail and the device is not paired, request a Bluetooth bond.
4. After bonding, retry secure SPP.

Android may show a pairing/PIN dialog during the secure or bonding stages. Common ELM327 PINs are `0000` and `1234`, but the correct value depends on the adapter. An adapter that accepts direct insecure SPP can connect without pairing.

## Live Data Shown

Pip-OS polls:

| Value | Source |
|---|---|
| RPM | OBD PID `010C` |
| Coolant temperature | OBD PID `0105` |
| Voltage | ELM command `ATRV` |
| Intake temperature | OBD PID `010F` |
| Mass air flow | OBD PID `0110` |
| Engine load | OBD PID `0104` |
| Vehicle speed | OBD PID `010D` |
| DTC codes | OBD mode `03`, read on demand |

The app updates quickly while connected. Some low-cost adapters or vehicles may not support every value.

The `S SPEED` stat uses OBD PID `010D`. Road View motion is separate and always uses GPS speed, including mock-route speed; OBD and demo OBD speed do not move the Road View road.

## STATS Screen

The `STATS` screen shows:

- `S SPEED`: OBD speed in KPH.
- `P POWER`: RPM.
- `E ENGINE`: coolant temperature.
- `C CHARGE`: voltage.
- `I INTAKE`: intake temperature.
- `A AIRFLOW`: MAF.
- `L LOAD`: engine load percentage.
- DTC trouble-code area.

Warning colors:

- RPM turns red at or above the configured RPM warning.
- Coolant is blue when cold and red when hot.
- Voltage turns red when outside the configured safe range.

## Center Image Customization

Long-press the center image on `STATS` to open `SELECT CENTER IMAGE`.

- Choose a built-in preset: `UNIT 99-E`, `GEAR VAULT BOY`, or `VAULT-TEC`.
- Tap `ADD CUSTOM PNG` to import a transparent PNG through Android's file picker.
- Tap `[ X ]` beside an imported image to remove it from the selector.
- Choose `MONOCHROME` for theme coloring or `COLOR + TINT` to retain the image colors with a theme tint.
- The image list grows only as needed and scrolls at its maximum height so the composition controls remain visible.

On head units whose file picker is unavailable, put PNG files in one of these folders and tap `LOAD PIPCAR RADIO/CUSTOM_IMAGES`:

- `Music/PipCarRadio/custom_images`
- `Download/PipCarRadio/custom_images`
- `PipCarRadio/custom_images` at the shared-storage root

Android 11 and newer may require All Files Access for the shared-folder fallback.

## Reading Trouble Codes

1. Connect OBD-II.
2. Open `SET > OBD-II`.
3. Tap `READ DTCs`.
4. Trouble codes appear in the settings panel and on `STATS`.

## Demo Mode

For testing without a car:

1. Open `SET > DEV`.
2. Enable `DEMO OBD DATA`.

Demo mode simulates RPM, coolant, voltage, load, speed, and example DTC codes. It is unavailable while a real OBD connection is active.

## Troubleshooting

- If no devices appear, confirm the adapter is powered and discoverable, then allow the scan up to 45 seconds to complete.
- On Android 12 and newer, grant both Nearby Devices permissions (`BLUETOOTH_SCAN` and `BLUETOOTH_CONNECT`).
- On Android 11 and older, grant precise location and enable Android's Location switch while scanning.
- If Classic discovery is unavailable and the head unit supports Android Companion Device Setup, use the system device picker that Pip-OS opens automatically. On head units without that feature, keep the adapter discoverable and retry the in-app scan.
- If a device appears but validation fails, confirm it is an ELM327-compatible Classic SPP adapter rather than a BLE-only device.
- If Android asks for a PIN during the final compatibility fallback, try the code supplied with the adapter; common defaults are `0000` and `1234`.
- If the adapter connects but values stay blank, the adapter or vehicle may not support the queried PID.
- If auto-connect loops too quickly, increase retry interval in `SET > OBD-II`.
- If demo mode will not start, disconnect the real OBD adapter first.
