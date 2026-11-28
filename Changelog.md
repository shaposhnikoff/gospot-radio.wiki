**English** | [Русский](Changelog-ru)

# Changelog

What changed in each GoSpot version, in short. The full list, with every issue, is [CHANGELOG.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/CHANGELOG.md) in the repository; each release has its own notes in English and Russian.

- Since **0.12.1** every version is a release `v<major>.<minor>.<patch>` with both `.deb` packages and `SHA256SUMS`, and reaches the apt repository (`bookworm` and `trixie`).
- Since **0.12.3** every release also carries the Raspberry Pi OS Trixie armhf image built from its packages.
- Versions 0.3.0 to 0.12.0 were CI pre-releases `deb-<run>-<commit>`.
- The newest: <https://github.com/shaposhnikoff/gospot-radio/releases/latest>. Your board: `gospot version`.

## Unreleased (main)

- **Radio/Modem Type first**: Configuration refuses an Apply that would leave a mode on without a modem type, and the first working Apply enables `mmdvmhost.service` and `gospot-watchdog.service` ([#30](https://github.com/shaposhnikoff/gospot-radio/issues/30)).
- **A failing MMDVMHost is visible**: it runs in the foreground of its unit, so a start failure is a `failed` unit with the reason, restarted every 5 s; the monitor and `gospot doctor` show its last error line ([#30](https://github.com/shaposhnikoff/gospot-radio/issues/30)).
- **No modem selected**: a yellow banner in Configuration and on the admin page, the Radio/Modem Type row highlighted ([#31](https://github.com/shaposhnikoff/gospot-radio/issues/31)).

## Versions

| Version | Date | What changed |
| --- | --- | --- |
| [0.12.7](https://github.com/shaposhnikoff/gospot-radio/releases/tag/v0.12.7) | 2026-11-28 | Controller marker on a fresh install, so Configuration shows the mode switches ([#28](https://github.com/shaposhnikoff/gospot-radio/issues/28)); host files a minute after boot ([#27](https://github.com/shaposhnikoff/gospot-radio/issues/27)); Controller Mode shows Duplex when `Duplex=1` ([#24](https://github.com/shaposhnikoff/gospot-radio/issues/24)); the watchdog restarts only units meant to run ([#29](https://github.com/shaposhnikoff/gospot-radio/issues/29)); radio programs built from pinned upstream sources (REPO-01) |
| [0.12.6](https://github.com/shaposhnikoff/gospot-radio/releases/tag/v0.12.6) | 2026-11-28 | The redesigned Profiles page: ON AIR card, unsaved-changes banner, cards with pins, quick keys 1-9, switch dialog, import by drag and drop |
| [0.12.5](https://github.com/shaposhnikoff/gospot-radio/releases/tag/v0.12.5) | 2026-11-28 | Radio programs log to files again; `gospot doctor` and Live Logs say when one writes no log ([#26](https://github.com/shaposhnikoff/gospot-radio/issues/26)) |
| [0.12.4](https://github.com/shaposhnikoff/gospot-radio/releases/tag/v0.12.4) | 2026-11-28 | Profiles: Activate button, phone layout; the OS image built in CI for every release |
| [0.12.3](https://github.com/shaposhnikoff/gospot-radio/releases/tag/v0.12.3) | 2026-11-28 | YSF (and other) call formats in the heard lists ([#25](https://github.com/shaposhnikoff/gospot-radio/issues/25)); the first release with an image |
| [0.12.2](https://github.com/shaposhnikoff/gospot-radio/releases/tag/v0.12.2) | 2026-11-28 | Controller Mode decides Duplex on duplex hats; releases as `v<version>` with generated notes; licence and community files |
| [0.12.1](https://github.com/shaposhnikoff/gospot-radio/releases/tag/v0.12.1) | 2026-11-28 | DMR master state with a direct connection; whole CLI messages; the first version release |
| 0.12.0 | 2026-11-28 | The `gospot` command line, CLI-01 ([#3](https://github.com/shaposhnikoff/gospot-radio/issues/3)) |
| 0.11.0 | 2026-11-28 | Status panel on the loopback only ([#17](https://github.com/shaposhnikoff/gospot-radio/issues/17)), modem log download ([#18](https://github.com/shaposhnikoff/gospot-radio/issues/18)), leftovers removed ([#19](https://github.com/shaposhnikoff/gospot-radio/issues/19)), `gospot-radio` for Trixie |
| 0.10.0 | 2026-11-28 | The apt repository on every board, APT-01 ([#6](https://github.com/shaposhnikoff/gospot-radio/issues/6)) |
| 0.9.0 | 2026-11-28 | Configuration profiles, PROF-01 ([#8](https://github.com/shaposhnikoff/gospot-radio/issues/8)) |
| 0.8.0 | 2026-11-28 | Optional Prometheus metrics, MET-01 ([#15](https://github.com/shaposhnikoff/gospot-radio/issues/15)); the HTTP API reference, API-01 ([#16](https://github.com/shaposhnikoff/gospot-radio/issues/16)) |
| 0.7.0 | 2026-11-28 | The BrandMeister page, BM-01 ([#5](https://github.com/shaposhnikoff/gospot-radio/issues/5)) |
| 0.6.0, 0.6.1 | 2026-11-28 | systemd runs every radio daemon itself, SVC-01 ([#11](https://github.com/shaposhnikoff/gospot-radio/issues/11)) |
| 0.5.0 | 2026-11-28 | A mode's section appears as soon as it is switched on, CFG-01 ([#4](https://github.com/shaposhnikoff/gospot-radio/issues/4)); Live Logs log selector, LOG-01 ([#7](https://github.com/shaposhnikoff/gospot-radio/issues/7)) |
| 0.4.0 | 2026-11-28 | The network status monitor, MON-01 ([#9](https://github.com/shaposhnikoff/gospot-radio/issues/9)) |
| 0.3.1 – 0.3.4 | 2026-11-27 | Both packages released together, the GoSpot host-files updater, Hoseline with every BrandMeister talkgroup |
| 0.3.0 | 2026-11-27 | The first GoSpot line: Go and Svelte dashboard without PHP, `gospot` and `gospot-radio` packages, the Trixie image |
