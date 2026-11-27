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

1. The radio services ship **disabled**. Enable the ones you use with `systemctl enable --now`.
2. The dashboard cannot start or stop services; it only restarts them after saving a setting.
3. A service handler can "succeed" without starting anything (next item).

## Problems

| Symptom | Likely cause and fix | Details |
| --- | --- | --- |
| Unit is `active` but the daemon is not running; Network Status cell is red | The config still holds the Pi-Star placeholder `M1ABC` / `1234567`. Set your callsign and DMR ID in Configuration → General Configuration and apply | [§1](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#1-a-service-does-not-start--the-m1abc-default-callsign-guard) |
| `Trx` shows `OFFLINE`, no `FW`/`TCXO` | Wrong Radio/Modem Type, UART still used by the serial console, port held by calibration, or wrong firmware | [§2](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#2-the-modem-does-not-answer) |
| `DMR Net` yellow, master closes the connection | Wrong Hotspot Security password (not the dashboard password, not the API key), duplicate ID without distinct ESSID, wrong master, stale host list | [§3](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#3-dmr-does-not-log-in-to-the-master) |
| YSF/P25/NXDN/M17 gateway silent or its link manager missing | Mode off in MMDVMHost, service not enabled, placeholder guard, `[Remote Commands]` off, missing host list | [§4](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#4-the-ysf-p25-nxdn-or-m17-gateway-is-silent) |
| Cannot log in to the admin page | Read or reset `/etc/gospot/wizard/admin-password`, restart `gospot-wizard` | [§6](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#6-the-admin-password-and-the-tls-certificate) |
| No Last Heard rows | MMDVMHost not logging to `/var/log/gospot`, log source mismatch, or simply no call since restart / UTC midnight | [§7](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md#7-the-dashboard-shows-no-last-heard) |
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
