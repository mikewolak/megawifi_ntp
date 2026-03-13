# MegaWiFi NTP Clock (SGDK)

Realtime US + UTC wall clock for Sega Genesis / Mega Drive using SGDK and the MegaWiFi ESP32-C3 module. Highlights Central Time and UTC, handles US DST automatically, and renders dual 12h/24h readouts for NOC-style monitoring.

## Demo
Video walkthrough: https://www.youtube.com/watch?v=zyNe8utVBOc

## Features
- Dual clock on the top row: 12h with AM/PM (green) plus 24h (white).
- Zone table (ET, CT, MT, PT, AK, HI, UTC) updated every second; CT/UTC highlighted in green.
- US daylight‑saving time calculation (second Sunday in March → first Sunday in November).
- “Syncing NTP…” / “Time synced” status line; separator for quick visual scanning.
- Minimal log area for debug/status messages.

## Build Requirements
- SGDK installed at `~/sgdk`
- m68k-elf GCC toolchain in `PATH`
- MegaWiFi module firmware with SNTP support

## Build & Run
```sh
make            # builds out/megawifi_ntp.bin
make run        # optional: launches in MAME (if installed)
```

## Flash / Use
1) Flash `out/megawifi_ntp.bin` to your MegaWiFi cartridge.
2) Power on; module associates using its stored AP slot (slot 0 by default in code).
3) Wait for “Time synced” then confirm the zone table and clocks advance every second.

## Configuration Notes
- NTP servers: `0.pool.ntp.org`, `1.pool.ntp.org`, `2.pool.ntp.org` (set at boot).
- Timezone base: CST6CDT; ET auto-derives from CT offset.
- Colors: green = callouts (CT/UTC + 12h clock), white = info, red reserved for errors, blue reserved for warnings.

## Repo Layout
- `Makefile`           — build rules and outputs (`out/megawifi_ntp.bin`)
- `src/config.h`       — SGDK config override enabling MegaWiFi
- `src/megawifi_ntp.c` — main application
- `out/`               — build artifacts (git-ignored)

