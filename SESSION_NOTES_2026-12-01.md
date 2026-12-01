# Session Notes — 2026-12-01: Maintenance under Settings, device registry removed

The top nav is now Overview, Leases, Reservations, Settings.

## What changed

- **Maintenance moved under Settings (#77).** It's a Settings subtab at
  `/settings/maintenance`, between DHCP and Users, and viewers can still see
  it. `/maintenance` redirects there, so old bookmarks work. The action
  endpoints (`/maintenance/dhcp/...`, `/declined/...`, `/wipe`) kept their
  paths. `maintenance.html` was deleted, and the panels now render inside
  `settings.html`.
- **Device registry UI removed (#78).** Reservations labels already name
  devices, and leaving the IP blank gives a name-only reservation, so Devices
  was a duplicate. Deleted: the Devices tab, `routes/devices.py`,
  `devices_data.py`, its templates and tests, `helpers.distinct_real_hostnames`,
  the hover card's Device row, and registry results in Search.
- **Overview:** the 4th KPI tile is now **Online now**: how many addresses
  answered the last sweep and how long ago, or "Not checked yet". The duplicate
  "N on the network" line under Active leases is gone. "Unknown" on the map now
  means a lease with no hostname and no label.
- **Help:** `devices-and-whos-online.md` became `whos-online.md` ("Who's Online").
- **Database:** no migration. The `device_registry` table and its `db.py`
  functions stay, so nothing is lost. Dropping the table is a later migration.
- **Hotfix (`fix/merge-leftovers`):** the #78 merge conflict kept the
  Maintenance nav line and the guide's old `maintenance.html` template entry.
  Both are removed.

## Tradeoff accepted

A Reservations label follows the **MAC**, whereas the registry followed the
lease hostname. A device that uses a private (randomised) Wi-Fi address loses
its label when its MAC changes, so turn private addressing off for the home
SSID on those devices. A name-only reservation also writes a host entry into
Kea's config, while the registry wrote only to SQLite.

## Deploying on netstack

1. **Before deploying**, list any registry names you want to keep:
   `docker exec keanexus sqlite3 /app/data/keanexus.db "SELECT friendly_name, hostname FROM device_registry"`
   Recreate the ones you want as name-only reservations (label + MAC, blank IP).
2. `git fetch origin && git reset --hard origin/main`
3. `docker compose up -d --build`
4. Check: the nav shows four tabs, Settings › Maintenance loads, and the
   Overview's Online now tile fills after a sweep.

## Lesson

A GitHub merge doesn't run the pre-push hook. When you resolve a conflict in
the web editor, pull `main` afterwards and run `make test`, or resolve
conflicts locally so the hook runs.
