**English** | [Русский](Troubleshooting-ru)

# Troubleshooting

Common problems in short. Each links to the full section of [docs/TROUBLESHOOTING.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md), which has the checks and the log lines to look for.

## First five minutes

```sh
systemctl status gospot-stage gospot-panel gospot-wizard --no-pager
ls -l /etc/dstar-radio.*          # exactly one controller marker should exist
systemctl list-units 'mmdvmhost*' 'dmrgateway*' '*gateway*' 'gospot-*' --all --no-pager
sudo tail -n 50 /var/log/gospot/MMDVM-$(date -u +%F).log
```

Three facts explain most "nothing works" reports ([§0](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#0-the-first-five-minutes)):

1. The radio services ship **disabled**. On 0.12.7 and older enable the controller once: `sudo systemctl enable --now mmdvmhost.service gospot-watchdog.service` (it starts the gateways of the enabled modes). After 0.12.7 (on `main`) the first Configuration Apply with a Radio/Modem Type and a mode does it.
2. The dashboard cannot start or stop services; it only restarts them after saving a setting (and enables the controller once, as above).
3. A service handler can "succeed" without starting anything (next item).

## Problems

| Symptom | Likely cause and fix | Details |
| --- | --- | --- |
| Configuration has no MMDVMHost Configuration, no mode switches, no Radio/Modem Type | No controller marker: images and packages before 0.12.7 did not create it. Upgrade `gospot-radio`, or apply Configuration with Control Software at MMDVMHost | [§0](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#configuration-shows-no-mmdvmhost-section) |
| Fresh board: modes on, MMDVMHost does not run (an `!device.empty()` assertion in its journal) | No **Radio/Modem Type** was chosen, so `/etc/mmdvmhost` has no `[Modem] UARTPort`. Choose the modem in General Configuration and apply. After 0.12.7 such an Apply is refused and the unit shows `failed` with the reason | [§0](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#mmdvmhost-does-not-start) |
| Host lists, `DMRIds.dat` missing right after the first boot | Since 0.12.7 they are fetched a minute after boot and retried every 10 minutes; check the network, or `sudo systemctl start gospot-hostfiles.service`. Older images waited for the daily timer (up to ~2 h) | [§8](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#missing-right-after-the-first-boot) |
| SSH `Permission denied`, or `REMOTE HOST IDENTIFICATION HAS CHANGED` after reflashing | The image's account is `gospot` (factory password `raspberry`, changed together with the admin password). After a reflash: `ssh-keygen -R gospot.local` | [§0](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#cannot-log-in-over-ssh) |
| Unit is `active` but the daemon is not running; Network Status cell is red | The config still holds the Pi-Star placeholder `M1ABC` / `1234567`. Set your callsign and DMR ID in Configuration → General Configuration and apply | [§1](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#1-a-service-does-not-start--the-m1abc-default-callsign-guard) |
| `Trx` shows `OFFLINE`, no `FW`/`TCXO` | Wrong Radio/Modem Type, UART still used by the serial console, port held by calibration, or wrong firmware | [§2](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#2-the-modem-does-not-answer) |
| Modem answers (`FW` shown) but nothing is heard, or high BER | Radio not on the hotspot's RX frequency (a 1 Hz split is a typo), mode or DMR colour code differs, time slot 2 on a simplex hotspot, RX offset (Calibration → Save Offset), antenna, overload from a radio too close | [§2](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#it-answers-but-nothing-is-heard) |
| `DMR Net` yellow, master closes the connection | Wrong Hotspot Security password (not the dashboard password, not the API key), duplicate ID without distinct ESSID, wrong master, stale host list | [§3](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#3-dmr-does-not-log-in-to-the-master) |
| YSF/P25/NXDN/M17 gateway silent or its link manager missing | Mode off in MMDVMHost, service not enabled, placeholder guard, `[Remote Commands]` off, missing host list | [§4](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#4-the-ysf-p25-nxdn-or-m17-gateway-is-silent) |
| Cannot log in to the admin page | Read or reset `/etc/gospot/wizard/admin-password`, restart `gospot-wizard` | [§6](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#6-the-admin-password-and-the-tls-certificate) |
| No Last Heard rows | MMDVMHost not logging to `/var/log/gospot`, log source mismatch, or simply no call since restart / UTC midnight | [§7](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#7-the-dashboard-shows-no-last-heard) |
| YSF RF calls missing from Last Heard, `Trx` keeps showing DMR while you transmit YSF | Fixed in 0.12.3 (the parser did not know the YSF call lines): upgrade | [§7](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#the-failure-modes) |
| A gateway runs but has no log (Live Logs: `file logging is off`) | `[Log] FileLevel=0` or a `FilePath` outside `/var/log/gospot`; `gospot doctor` says `radio logging WARN`. Set `FileLevel=1` and `FilePath=/var/log/gospot` | [§5](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#a-gateway-has-no-log) |
| Master or reflector missing from a drop-down, names blank | Host files out of date: `sudo systemctl start gospot-hostfiles.service` | [§8](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#8-host-files-are-out-of-date) |
| Disk full | Old logs, journal, apt cache | [§9](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#9-no-space-left-on-the-device) |
| A change broke something | Restore a backup, re-apply the old value, or roll back by hand | [§11](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#11-the-safe-way-to-undo-a-change) |
| Node off the air after calibration | Calibration session left behind | [§12](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#12-a-calibration-session-left-the-node-off-the-air) |

Note: when polling fails, the operator page keeps the last good data and shows **no warning**. If the numbers look frozen, open `/kiosk`, which says `Connection lost`.

## Where the logs are

- Radio services: `/var/log/gospot/<Name>-<UTC date>.log` (for example `MMDVM-…`, `DMRGateway-…`).
- GoSpot services: `journalctl -u gospot-panel -u gospot-wizard -u gospot-stage -u gospot-hostfiles -u gospot-watchdog`.
- Network status monitor: `journalctl -u gospot-wizard | grep monitor:`.
- In the browser: **Live Logs**, `/manage/#logs` ([OPERATION.md §9](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#9-live-logs)).

More: [§5](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#5-where-the-logs-are).

## Reporting a problem

Collect versions and logs with the script in [§13](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#13-collecting-a-report-for-an-issue), remove passwords, keys and Wi-Fi secrets, and open an issue: <https://github.com/shaposhnikoff/gospot-radio/issues>. See also [Roadmap](Roadmap#reporting-a-problem).
