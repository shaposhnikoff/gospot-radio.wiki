**English** | [Русский](Roadmap-ru)

# Roadmap

The roadmap is the list of open [issues](https://github.com/shaposhnikoff/gospot-radio/issues). Each issue links to a fuller description with acceptance criteria in [docs/BACKLOG.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/BACKLOG.md) (Russian).

## Open

| Issue | What |
| --- | --- |
| [#34](https://github.com/shaposhnikoff/gospot-radio/issues/34) WIZ-01 | Quick Setup wizard for the first start and for new profiles: station, modem (with a modem check), frequency, modes, password, then one Apply |
| [#33](https://github.com/shaposhnikoff/gospot-radio/issues/33) | Configuration Apply: show progress and the result instead of a blind full-page reload (in progress) |
| [#32](https://github.com/shaposhnikoff/gospot-radio/issues/32) | DMR Configuration: the Hotspot Security field appears only after Apply (in progress) |
| [#23](https://github.com/shaposhnikoff/gospot-radio/issues/23) MMDVM-01 | MMDVMHost configuration against the current upstream generation (MQTT logging, DMRGateway only, no `[Info]`/M17): comparison, template test, migration plan, then the owner's decision |
| [#20](https://github.com/shaposhnikoff/gospot-radio/issues/20) NET-01 | Disable IPv6 on boards by default, with a switch to turn it back on |
| [#21](https://github.com/shaposhnikoff/gospot-radio/issues/21) SEC-01 | Radio INI files with the Hotspot Security password readable by root and the radio services only |
| [#22](https://github.com/shaposhnikoff/gospot-radio/issues/22) BAK-01 | Complete backup: NetworkManager Wi-Fi, `gospot.conf`, profiles, optional secrets |
| [#1](https://github.com/shaposhnikoff/gospot-radio/issues/1) HOST-01 | Host-file updater of our own: checksums, `If-Modified-Since`, atomic writes, primary sources only (the mirror and its client already replace the classic script) |
| [#10](https://github.com/shaposhnikoff/gospot-radio/issues/10) VOICE-01 | Transmitting voice from the web UI to BrandMeister: researched, **deferred** |

Also planned (README): arm64 packages and image.

## Done

What shipped in each version, with links to the releases: [Changelog](Changelog).

- **After 0.12.7, on `main`:** [#30](https://github.com/shaposhnikoff/gospot-radio/issues/30) a fresh board needs a Radio/Modem Type before modes, the first Apply enables MMDVMHost, MMDVMHost failures are visible · [#31](https://github.com/shaposhnikoff/gospot-radio/issues/31) the no-modem highlight.
- **0.12.2 – 0.12.7:** [#24](https://github.com/shaposhnikoff/gospot-radio/issues/24) Controller Mode Duplex · [#25](https://github.com/shaposhnikoff/gospot-radio/issues/25) YSF calls in Last Heard · [#26](https://github.com/shaposhnikoff/gospot-radio/issues/26) radio programs log again · [#27](https://github.com/shaposhnikoff/gospot-radio/issues/27) host files after the first boot · [#28](https://github.com/shaposhnikoff/gospot-radio/issues/28) controller marker on a fresh image · [#29](https://github.com/shaposhnikoff/gospot-radio/issues/29) watchdog and install-release · [#2](https://github.com/shaposhnikoff/gospot-radio/issues/2) REPO-01 radio programs from pinned sources · the redesigned Profiles page · the OS image built in CI for every release.
- **0.4.0 – 0.12.1:** [#9](https://github.com/shaposhnikoff/gospot-radio/issues/9) MON-01 · [#4](https://github.com/shaposhnikoff/gospot-radio/issues/4) CFG-01 · [#7](https://github.com/shaposhnikoff/gospot-radio/issues/7) LOG-01 · [#11](https://github.com/shaposhnikoff/gospot-radio/issues/11) SVC-01 · [#5](https://github.com/shaposhnikoff/gospot-radio/issues/5) BM-01 · [#15](https://github.com/shaposhnikoff/gospot-radio/issues/15) MET-01 · [#16](https://github.com/shaposhnikoff/gospot-radio/issues/16) API-01 · [#8](https://github.com/shaposhnikoff/gospot-radio/issues/8) PROF-01 · [#6](https://github.com/shaposhnikoff/gospot-radio/issues/6) APT-01 · [#17](https://github.com/shaposhnikoff/gospot-radio/issues/17) [#18](https://github.com/shaposhnikoff/gospot-radio/issues/18) [#19](https://github.com/shaposhnikoff/gospot-radio/issues/19) · [#3](https://github.com/shaposhnikoff/gospot-radio/issues/3) CLI-01.

Some of these issues may still be open on GitHub until they are verified and closed there; this list follows what is merged.

## Reporting a problem

Open an issue with:

- versions: `dpkg-query -W 'gospot*'`, `cat /etc/gospot-release`, `cat /etc/os-release`, the board model;
- what you did, what you expected, what happened, the exact message, and the **UTC time**;
- the log from **Live Logs** (choose the service and day, *Download the log*); secret-looking values are masked as `<hidden>`, but read it before posting;
- for more, the report script in [TROUBLESHOOTING.md §13](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#13-collecting-a-report-for-an-issue).

Remove passwords, API keys, Wi-Fi keys and the admin password before posting.

## Where to discuss

[Discussions](https://github.com/shaposhnikoff/gospot-radio/discussions): Q&A for questions, Ideas for proposals. Bugs go to issues.
