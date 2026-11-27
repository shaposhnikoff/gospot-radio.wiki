**English** | [Русский](Home-ru)

# GoSpot wiki

GoSpot is a digital-voice hotspot for the Raspberry Pi: a dashboard with a Go backend and a Svelte UI (no PHP), the Debian packages `gospot` (dashboard) and `gospot-radio` (radio binaries), and a Raspberry Pi OS image. The files on disk follow the Pi-Star layout, so an existing radio configuration keeps working. GoSpot is an independent project and is not affiliated with or endorsed by Pi-Star.

![Operator dashboard](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/dashboard.png?raw=true)

These pages are a short guide. The authoritative documentation is in the repository and is linked from every page.

## Why it is quick

- One native Go binary serves the operator page, the admin service and the data API. No PHP, nginx or PHP-FPM.
- The Svelte page polls one JSON endpoint once a second and updates in place, without page reloads.
- The server rebuilds that JSON at most every 500 ms, however many browsers are open; Last Heard comes from one log follower, not a log scan per request.
- `/kiosk` turns a TV next to the hotspot into a live call display.

## Screenshots

| Phone, 390 px | /kiosk wall screen |
| --- | --- |
| ![Phone, 390 px](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/dashboard-mobile.png?raw=true) | ![/kiosk wall screen](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/kiosk.png?raw=true) |

| Admin | Configuration |
| --- | --- |
| ![Admin](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/admin.png?raw=true) | ![Configuration](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/configuration.png?raw=true) |

| Live Logs | BrandMeister Hoseline |
| --- | --- |
| ![Live Logs](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/live-logs.png?raw=true) | ![BrandMeister Hoseline](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/hoseline.png?raw=true) |

| Expert | Backup/Restore |
| --- | --- |
| ![Expert](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/expert.png?raw=true) | ![Backup/Restore](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/backup-restore.png?raw=true) |

More in [Using the dashboard](Using-the-dashboard).

## Pages

- [Installation](Installation) — the image, the packages, the apt repository
- [Hardware and OS support](Hardware-and-OS-support)
- [Using the dashboard](Using-the-dashboard) — a short tour
- [Troubleshooting](Troubleshooting) — common problems
- [HTTP API](API) — the APIs, curl + jq recipes
- [Metrics](Metrics) — Prometheus and Grafana (optional)
- [FAQ](FAQ)
- [Roadmap](Roadmap) — open issues

## Documentation in the repository

| Document | English | Russian |
| --- | --- | --- |
| Overview | [README.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/README.md) | [README.ru.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/README.ru.md) |
| Installation | [INSTALL.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/INSTALL.md) | [INSTALL.ru.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/INSTALL.ru.md) |
| Operator guide | [OPERATION.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md) | [OPERATION.ru.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.ru.md) |
| Troubleshooting | [TROUBLESHOOTING.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md) | [TROUBLESHOOTING.ru.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.ru.md) |
| Architecture | [ARCHITECTURE.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/ARCHITECTURE.md) | [ARCHITECTURE.ru.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/ARCHITECTURE.ru.md) |
| Building | [BUILD.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/BUILD.md) | [BUILD.ru.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/BUILD.ru.md) |

## Elsewhere

- Releases: <https://github.com/shaposhnikoff/gospot-radio/releases>
- Signed apt repository: <https://shaposhnikoff.github.io/gospot-repo/> ([gospot-repo](https://github.com/shaposhnikoff/gospot-repo))
- Host files from primary sources: [gospot-hostfiles](https://github.com/shaposhnikoff/gospot-hostfiles)
- Issues: <https://github.com/shaposhnikoff/gospot-radio/issues> · Discussions: <https://github.com/shaposhnikoff/gospot-radio/discussions>
