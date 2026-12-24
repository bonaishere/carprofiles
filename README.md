# Car profiles (CAN DNA)

Shared `.carprofile` files for the launcher. A profile holds the CAN signals one car has learned (doors, windows,
lights, gear, gauges) plus a few quirks (box type, speed calibration, driver side), and optionally the car's 3D/photo skin.
Importing one sets up a new unit of the same car in seconds instead of teaching every signal.

## Add your car
1. In the launcher: **Settings → All features → Car profile → Export**. Fill in make, model, year and your name.
2. Put the file under `<make>/<model>-<box>.carprofile` (lower case, dashes).
3. Add an entry to `index.json`:
   - `file`: path relative to `index.json` (or a full `https://` URL)
   - `sha256`: `sha256sum file.carprofile` (required: the launcher refuses a file whose checksum doesn't match)
   - `size`: file size in bytes
4. Open a pull request.

## Rules
- Only `https://` links. `..` paths and `http://` entries are ignored by the launcher.
- A profile carries learned signals and quirks only: never themes, accounts, keys or other personal settings
  (the launcher drops anything else on import).
- Max 40 MB per file (most are a few KB; the skin is what makes them big).

## Use another catalog
The launcher reads `https://raw.githubusercontent.com/bonaishere/carprofiles/main/index.json` by default.
Change it in **Car profile → Catalog address** to use a fork or a club's own list.
