# Permissions Explained

Pip-OS asks for broad permissions because it is a launcher, media controller, map viewer, radio player, and optional vehicle dashboard. You can deny permissions for features you do not use, but those features may not work.


## Location

Used for:

- GPS speedometer.
- Top-bar speed readout.
- GPS info widget.
- Current position on the offline map.
- Road View position, GPS speed, and turn direction.
- Heading/course information when available.
- Nearby Bluetooth discovery on Android 11 and older.

Permissions:

- `ACCESS_FINE_LOCATION`
- `ACCESS_COARSE_LOCATION`
- `FOREGROUND_SERVICE_LOCATION`

Precise location is recommended because approximate location is not accurate enough for driving speed, map positioning, or Road View. Android 11 and older also require fine location permission, and may require the system Location switch to be enabled, while scanning for nearby Bluetooth devices.

## Storage and Media

Used for:

- Scanning `Music/PipCarRadio/` and `Download/PipCarRadio/`.
- Reading local audio files.
- Reading `station.ini` files.
- Importing custom `.map` and `.poi` files selected by the user.
- Importing custom PNG images for the `STATS` center image.
- Reading the `PipCarRadio/custom_maps` and `PipCarRadio/custom_images` shared-folder fallbacks.

Permissions:

- `READ_EXTERNAL_STORAGE` on older Android versions.
- `WRITE_EXTERNAL_STORAGE` for legacy compatibility.
- `READ_MEDIA_AUDIO` on Android 13+.
- `READ_MEDIA_IMAGES` and `READ_MEDIA_VIDEO` may appear on some Android versions because the app declares media access. Android's document picker grants access to each selected custom PNG; All Files Access covers the shared-folder fallback.
- `MANAGE_EXTERNAL_STORAGE` may be requested on Android 11+ so the app can scan normal folders, read `station.ini`, and use the custom map/image folder fallbacks.

Shared-folder imports are searched in `Music/PipCarRadio`, `Download/PipCarRadio`, and `PipCarRadio` at the shared-storage root. Selected map files are copied into app-managed storage; their source files remain untouched.

## Internet and Network State

Used for:

- Downloading offline map packages from the in-app map catalog.
- Checking network availability.

Permissions:

- `INTERNET`
- `ACCESS_NETWORK_STATE`

Offline maps do not require internet after the package is downloaded or manually loaded.

## Bluetooth

Used for:

- Combining remembered paired devices with live Classic Bluetooth and BLE scan results.
- Connecting to and validating a selected ELM327 OBD-II adapter by MAC address.
- Requesting a Bluetooth bond only as the final fallback after direct insecure and secure SPP attempts fail.
- Monitoring Bluetooth on/off state for the HUD.

Permissions:

- `BLUETOOTH` and `BLUETOOTH_ADMIN` on older Android versions.
- `BLUETOOTH_CONNECT` on Android 12+.
- `BLUETOOTH_SCAN` on Android 12+.

Android 12 and newer present `BLUETOOTH_SCAN` and `BLUETOOTH_CONNECT` as Nearby Devices access. The scan permission is declared with `neverForLocation`. Android 11 and older use fine location permission for nearby Bluetooth discovery.

The adapter does not need to be paired in Android settings before scanning. Pip-OS tries insecure SPP, secure SPP, explicit bonding when necessary, and then a final secure retry. Android can display a PIN prompt if the adapter reaches the bonding fallback.

## Microphone / Audio Capture

Used for:

- Optional live audio capture for the Radio and dashboard music visualizers.

Permission:

- `RECORD_AUDIO`

This is only needed when `SET > AUDIO > LIVE RADIO WAVEFORM` is enabled. Without it, the visualizers remain available but do not use live microphone/audio capture.

## Notification Access

Used for:

- Reading active Android media sessions.
- Showing external music app title, artist, and album art.
- Sending play/pause/next/previous commands to external media apps.

This is enabled through Android's notification listener settings, not a normal permission dialog.

## Accessibility

Used for:

- Opening Android Recents through the `OPEN SYSTEM RECENTS` speed tap action.

Service name:

- `Pip-OS System Recents Control`

The accessibility service does not inspect app content. It exists so Pip-OS can call Android's global Recents action.

## Usage Access

Used for:

- Showing the recent-app shortcut menu when tapping the top speed readout.
- Jumping to the last recently used app.

Permission:

- `PACKAGE_USAGE_STATS`

Android grants this from `Usage access` settings.

## Installed Apps Access

Used for:

- Building the `APPS` app drawer.
- Configuring shortcut slots.
- Launching selected apps.

Permission:

- `QUERY_ALL_PACKAGES`

This is a manifest-level Android permission. It normally does not appear as a runtime prompt.

## Startup and Foreground Services

Used for:

- Starting Pip-OS after device boot.
- Keeping the launcher active.
- Running GPS tracking while the launcher is active.

Permissions:

- `RECEIVE_BOOT_COMPLETED`
- `FOREGROUND_SERVICE`
- `FOREGROUND_SERVICE_SPECIAL_USE`
