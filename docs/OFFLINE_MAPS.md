# Offline Maps Setup

Pip-OS uses Mapsforge vector map files. Once a map package is downloaded or loaded, the map works without mobile data.

## Recommended Method: Download in the App

1. Open `SET`.
2. Choose `MAP`.
3. Pick a catalog tab:
   - `EUROPE`
   - `N. AMERICA`
   - `C. AMERICA`
   - `S. AMERICA`
   - `OCEANIA`
   - `FAVORITES`
4. Find your country, state, province, or region.
5. Tap `GET`.
6. Wait for the package to finish downloading.
7. Tap `SET` to activate the region and make it primary. An active row shows `ON`; tap it to disable that region when another active map is available.

Map rows show:

- Region name.
- Install state.
- Download progress and speed.
- Installed package size.
- `GET`, `CANCEL`, `SET`, or `ON`.
- `LOAD` for local files.
- `DEL` for delete.
- `FAV` for favorites.

## Custom Map and POI Packages

Custom Mapsforge files appear as first-class entries beside catalog packages.

To import through Android's document picker:

1. Open `SET > MAP`.
2. Select the `FAVORITES` catalog tab.
3. Under `USER CUSTOM MAPS / POI`, tap `IMPORT CUSTOM FILES`.
4. Select one or more `.map` and `.poi` files.
5. Wait for `CUSTOM MAP/POI IMPORT COMPLETE`.

Files with the same base name are grouped into one package. For example, `nevada.map` and `nevada.poi` become one `NEVADA` entry. Each custom entry can be enabled or disabled, favorited, deleted, or made primary. Custom packages and catalog packages can remain enabled at the same time.

Pip-OS copies imported files into app-managed storage. The original source files are not moved, renamed, or deleted.

## Active Regions

You can keep multiple downloaded or custom regions active.

Use this when you drive across borders, for example:

- Spain and Portugal.
- Multiple US states.
- A US region package plus a specific state.

In `SET > MAP`, installed regions can be toggled active with the row action. With a GPS fix, Pip-OS automatically chooses the enabled predefined or custom map domain covering the current coordinates; custom domains take priority. The Map and Road View widgets share this current-map selection. The primary region is only the fallback when GPS or coverage cannot identify a more appropriate enabled map.

## Map Widget Controls

In `DASH`, choose the `MAP` widget.

Controls:

- Tap `NEAR`, `MID`, or `FAR` to cycle zoom level.
- Double tap the map widget to expand it.
- Double tap expanded map to return to the split dashboard.
- Long press the expanded map to open the widget picker.

The map label updates automatically when GPS crosses into another enabled region, including custom map coverage.

## Road View and Offline Navigation Data

Choose `ROAD VIEW` from the dashboard widget picker to show a moving perspective road beneath an offline navigation header.

The header shows:

- An abbreviated compass direction such as `SW` or `NW` in a circle on the left.
- The nearest city, town, or village above the nearest named road in the center.
- A matching speed-limit circle on the right.

Road names and speed limits are read from the enabled local `.map` files. Settlement names are read from local `.poi` data. Road View does not use Android Geocoder or an internet lookup. If no settlement is available, it uses the label of the map covering the current GPS position rather than blindly showing the primary map. This prevents an overlapping primary region, such as Spain, from replacing the correct current-region label while driving in Portugal.

Speed-limit values come from Mapsforge `maxspeed` tags, follow the configured KPH/MPH units, and show `--` when the current map does not provide a usable value.

Road motion uses GPS speed only, including speed supplied by the mock GPS routes. OBD-II and demo OBD speed do not affect it. The road remains stationary at 1 km/h or below and begins moving only above 1 km/h. GPS bearing turns the road and arrow, which smoothly return to center on straight sections.

## Loading a Catalog Package With the File Picker

Use this if you already downloaded the exact files required by a catalog region. For arbitrary files, use `IMPORT CUSTOM FILES` instead.

1. Open `SET > MAP`.
2. Select the region row.
3. Tap `LOAD`.
4. In Android's file picker, select the required `.map` and `.poi` files together.
5. Pip-OS copies them into its private app storage.
6. Wait for `LOAD COMPLETE`.

The exact filenames needed for the selected catalog region are listed under `PACKAGE CONTENTS` in `SET > MAP`.

## Shared-Folder Custom Import

If Android's document picker does not work on your head unit, place custom `.map` and `.poi` files in any of these folders:

```text
Internal Storage/
  Music/
    PipCarRadio/
      custom_maps/
```

```text
Internal Storage/
  Download/
    PipCarRadio/
      custom_maps/
```

```text
Internal Storage/
  PipCarRadio/
    custom_maps/
```

Then open `SET > MAP` and tap `IMPORT PIPCAR RADIO/CUSTOM_MAPS`. Android 11 and newer may require All Files Access for Pip-OS to scan these shared folders.

## Legacy Catalog Folder Placement

The app also recognizes the older `PipCarMaps` folder pattern for catalog-specific packages. This is separate from the first-class custom importer above and is useful for exact catalog filenames or troubleshooting.

Common internal storage paths:

```text
Internal Storage/
  PipCarMaps/
    spain.map
    spain.poi
```

Region subfolder by region id:

```text
Internal Storage/
  PipCarMaps/
    spain/
      spain.map
      spain.poi
```

Region subfolder by Mapsforge slug:

```text
Internal Storage/
  PipCarMaps/
    great-britain/
      great-britain.map
      great-britain.poi
```

Removable storage patterns may also work:

```text
USB or SD Root/
  PipCarMaps/
```

```text
USB or SD Root/
  Android/
    data/
      com.pipcar.launcher/
        files/
          PipCarMaps/
```

Always match the exact filenames shown in `SET > MAP > PACKAGE CONTENTS`.

## Map Package Storage

After download or import, Pip-OS stores map data privately under the app's internal files area. You normally do not need to manage that folder manually. Custom imports are copies; their source files remain untouched.

Use `DEL` in `SET > MAP` to remove a package safely.

## Supported Map Content

The catalog covers:

- Most European countries.
- US regional packages and individual US states.
- Canadian provinces and territories.
- Mexico, Central America, and Caribbean regions.
- South American countries.
- Australia, New Zealand, and Oceania/Pacific regions.

Map POI categories include settlements, towns, fuel, police, medical, farms, industry, parks, airports, ports, churches, museums, and rail stations.

## POI Labels Explained

Pip-OS uses Fallout-style names for some real-world map markers. Here is what each label means:

| Pip-OS map label | Real-world place type |
|---|---|
| `SETTLEMENT` | City |
| `TOWN` | Town or village |
| `RED ROCKET` | Gas station / fuel stop |
| `LAW` | Police station or police-related location |
| `MEDICAL` | Pharmacy, hospital, or clinic |
| `FARM` | Farm, farmland, or farmyard |
| `FACTORY` | Industrial area or factory-type zone |
| `GREEN ZONE` | Park, garden, or nature reserve |
| `AIRFIELD` | Airport or airfield |
| `PORT` | Port or ferry terminal |
| `CHURCH` | Place of worship / church marker |
| `MUSEUM` | Museum or tourism museum POI |
| `RAIL` | Train station or rail stop |

## Notes About POIs

- `MEDICAL` can come from more than one source type in the map data. In practice it may represent a pharmacy, hospital, or clinic.
- `SETTLEMENT` and `TOWN` are the most prominent labels when zoomed farther out.
- The exact POIs available depend on the downloaded map package and its POI database.
- If a region has no installed POI package, the map may still render roads and position, but nearby place markers can be limited.
- City and village label text is offset from its marker so the first character remains readable.
- Road View uses the nearest city, town, or village from local POI data; when none is available it falls back to the current map label.
- A Road View speed limit is available only when the local map contains a usable `maxspeed` value for the nearby road.
