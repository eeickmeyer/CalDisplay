# CalDisplay

[![Get it from the Snap Store](https://snapcraft.io/en/dark/install.svg)](https://snapcraft.io/caldisplay)

CalDisplay is a versatile Qt/QML calendar, weather, and clock display system designed for wall-mounted screens, kiosks, and low-power Linux hardware. It's ideal for homes, offices, schools, corporate environments, conference rooms, reception areas, and public venues.

It runs in two modes:
- **Windowed mode** for setup, configuration, and testing
- **Full-screen kiosk mode** for dedicated display installations

Both modes support multiple calendar views and the Weather tab, with full customization of which views to display and in what order. An optional Weather Alerts tab appears when an advisory or warning is active.

**Use Cases:**
- Family calendar dashboards in shared spaces
- Corporate event calendars for meeting rooms and reception areas
- School/university class schedules and event displays
- Conference room availability and booking displays
- Library or community center event calendars
- Venue/attraction event schedules
- Team availability and project milestone tracking

## Features

- Day, Week, Two-Week, Month, and Two-Month views
- Weather tab
- Optional Weather Alerts tab for active advisories and warnings
- Shared calendar feed support via ICS/webcal URLs
- Direct local `.ics` file import by path or `file://` URL
- Multiple feed entries with optional custom calendar names
- Automatic feed refresh with configurable interval
- Automatic weather refresh with configurable interval
- Resume-aware stale-data checks for both calendar and weather updates
- Manual refresh from the UI
- 12-hour / 24-hour / host-default time format selection
- Sunday-first week option
- All-day event handling
- Tentative event styling (`STATUS:TENTATIVE`)
- Nextcloud public share URL conversion to ICS export URLs

## Calendar Feed Setup

1. Launch CalDisplay in windowed mode.
2. Open Settings.
3. Under Calendar Sources, add entries as Name + URL rows.
4. Click Save to persist settings.
5. Click Refresh Feeds to fetch events now.

Notes:
- Local `.ics` files can be added directly using an absolute path like `/home/user/calendar.ics` or a `file:///home/user/calendar.ics` URL.
- `webcal://` URLs are automatically converted to `https://`.
- Nextcloud public share links like `https://<host>/index.php/apps/calendar/p/<token>` are automatically converted to `https://<host>/remote.php/dav/public-calendars/<token>?export`.
- Parser support currently focuses on VEVENT fields: `SUMMARY`, `DTSTART`, `DTEND`, and `STATUS`.
- Events are filtered to a display window from the start of the previous month through 365 days ahead.

## Tab Cycling

Settings > Calendar has an **Auto-cycle tabs** switch and a **View cycle** interval (5–300 seconds, default 20). Both are saved to the settings file and apply to kiosk mode too, so configure them once in windowed mode.

With auto-cycle off, kiosk mode stays on the current tab. Switch tabs manually by touching/clicking a tab, or with the Left/Right (or PgUp/PgDown) keys.

## Snap Build and Install

Build:

```bash
sudo snap install snapcraft --classic
snapcraft pack
```

Install local snap:

```bash
sudo snap install --dangerous ./caldisplay_1.1.0_amd64.snap
```

Allow browsing removable media with the native file picker:

```bash
sudo snap connect caldisplay:removable-media
```

Run windowed mode (default app command):

```bash
caldisplay
```

Run kiosk/full-screen mode:

```bash
caldisplay-kiosk
```

## Build from Source

```bash
sudo apt install -y build-essential cmake qt6-base-dev qt6-declarative-dev
cmake -S . -B build
cmake --build build -j"$(nproc)"
./build/CalDisplay --windowed
./build/CalDisplay
```

## License

This project is licensed under GPL-3.0-or-later. See the `LICENSE` file for the full text.
