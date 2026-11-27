**English** | [Русский](Roadmap-ru)

# Roadmap

The roadmap is the list of open [issues](https://github.com/shaposhnikoff/gospot-radio/issues). Each issue links to a fuller description with acceptance criteria in [docs/BACKLOG.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/BACKLOG.md) (Russian).

## Open

| Issue | What |
| --- | --- |
| [#11](https://github.com/shaposhnikoff/gospot-radio/issues/11) SVC-01 (critical) | Run every radio service as a real systemd unit, without the Pi-Star shell handlers |
| [#1](https://github.com/shaposhnikoff/gospot-radio/issues/1) HOST-01 | Own host-file updater from primary sources |
| [#2](https://github.com/shaposhnikoff/gospot-radio/issues/2) REPO-01 | Build the radio binaries from g4klx sources |
| [#3](https://github.com/shaposhnikoff/gospot-radio/issues/3) CLI-01 | `gospot` command-line interface with full web parity |
| [#5](https://github.com/shaposhnikoff/gospot-radio/issues/5) BM-01 | Manage BrandMeister talkgroup subscriptions |
| [#6](https://github.com/shaposhnikoff/gospot-radio/issues/6) APT-01 | Signed apt repository in gospot-repo |
| [#8](https://github.com/shaposhnikoff/gospot-radio/issues/8) PROF-01 | openSPOT-style configuration profiles |
| [#10](https://github.com/shaposhnikoff/gospot-radio/issues/10) VOICE-01 | Research transmitting voice from the web UI to BrandMeister |

Also planned (README): arm64 packages and image.

## Done in 0.5.0

[#9](https://github.com/shaposhnikoff/gospot-radio/issues/9) MON-01 network status monitor · [#4](https://github.com/shaposhnikoff/gospot-radio/issues/4) CFG-01 mode switches in Configuration · [#7](https://github.com/shaposhnikoff/gospot-radio/issues/7) LOG-01 Live Logs source selector.

## Reporting a problem

Open an issue with:

- versions: `dpkg-query -W 'gospot*'`, `cat /etc/gospot-release`, `cat /etc/os-release`, the board model;
- what you did, what you expected, what happened, the exact message, and the **UTC time**;
- the log from **Live Logs** (choose the service and day, *Download the log*); secret-looking values are masked as `<hidden>`, but read it before posting;
- for more, the report script in [TROUBLESHOOTING.md §13](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#13-collecting-a-report-for-an-issue).

Remove passwords, API keys, Wi-Fi keys and the admin password before posting.

## Where to discuss

[Discussions](https://github.com/shaposhnikoff/gospot-radio/discussions): Q&A for questions, Ideas for proposals. Bugs go to issues.
