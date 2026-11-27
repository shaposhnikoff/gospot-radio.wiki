**English** | [Русский](Using-the-dashboard-ru)

# Using the dashboard

A short tour. Every page is described in detail in [docs/OPERATION.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md).

| What | Address | Login |
| --- | --- | --- |
| Operator panel | `http://<board>:8789/` | none, read-only (GET/HEAD only) |
| Wall screen | `http://<board>:8789/kiosk` | none |
| Admin | `https://<board>:8788/manage/` | `gospot` |

Old Pi-Star bookmarks (`/admin/`, `/admin/configure.php`, `/admin/live_modem_log.php`, …) are redirected to the matching GoSpot page ([§1](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#classic-pi-star-addresses-still-work)).

## How it stays quick

- One native Go binary (`/usr/lib/gospot/panel`) serves the operator page, the admin service and the data API. No PHP, nginx or PHP-FPM.
- The Svelte page polls one JSON endpoint, `/api/dashboard`, once a second and updates in place, with no page reloads.
- The server rebuilds that snapshot at most every 500 ms however many browsers are watching. Last Heard comes from one log follower, not a scan per request ([§2.11](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#211-how-often-it-refreshes)).

## Operator panel

![Operator dashboard](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/dashboard.png?raw=true)

Classic Pi-Star layout: Modes Enabled, Network Status, Radio Info, per-mode tables, Gateway Activity (Last Heard) and Local RF Activity ([§2](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#2-the-operator-dashboard)). It also works on a phone:

![Dashboard on a phone](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/dashboard-mobile.png?raw=true)

**Network Status colours** ([§2.4](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#24-network-status)): green — enabled and its daemon is running; red — enabled but not running (look here first); yellow — DMR only, the last master login failed; grey — off.

**Network status monitor** ([details](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#the-network-status-monitor)): every 10 s the management service checks those cells. A mode red or yellow for 3 checks in a row is shown as down (for example `YSF Net down since 12:03, restarted 1×`) and its daemon is restarted, at most 3 times per hour; then the line says `operator needed`. Events: `journalctl -u gospot-wizard | grep monitor:`. State: `/manage/api/monitor`. Settings (`MONITOR_*`) are in `/etc/gospot/gospot.conf`.

### BrandMeister Hoseline

![Hoseline player](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/hoseline.png?raw=true)

Listen-only player under Local RF Activity: favourites first, then every BrandMeister talkgroup from the host files, with a search field. The board relays the audio; no API key is needed ([§2.9](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#29-the-brandmeister-hoseline-player)).

### Link managers

BrandMeister (TS1/TS2 subscriptions, static talkgroups, drop dynamic, end QSO — needs a BM API key), TGIF, YSF, P25, NXDN, M17 and D-Star ([§6](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#6-link-managers)).

## /kiosk wall screen

![Kiosk at 1280×720](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/kiosk.png?raw=true)

Full-screen, read-only view for a TV next to the hotspot (1920×1080, 1280×720, portrait 1080×1920): the current call with operator and talkgroup names, or `Listening` with the time since the last call, plus recent calls and BER/signal. It says `Connection lost` when the board stops answering ([§13](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#13-the-kiosk-wall-screen)).

## Admin dashboard

![Admin dashboard](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/admin.png?raw=true)

Hardware information, service status and the BrandMeister manager ([§3](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#3-the-admin-dashboard)).

### Configuration

![Configuration](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/configuration.png?raw=true)

All the classic sections: Control Software, MMDVMHost, General, DMR, D-Star, YSF, P25/NXDN/M17, POCSAG, Mobile GPS, Firewall, Wireless, Remote Access Password, Factory Reset. Ticking a mode shows its fields, unticking hides them; nothing is written until you apply. Every write is validated, checked against a stale-form revision and rolled back if the service fails to restart ([§4](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#4-configuration)).

### Expert

![Expert](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/expert.png?raw=true)

Quick Edit and Full Edit of the radio files, API Keys (BrandMeister, DAPNET, TGIF), CSS Tool, modem firmware (FW), SSH Access and the jitter test ([§5](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#5-expert)).

### Live Logs

![Live Logs](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/live-logs.png?raw=true)

The `Log:` selector shows any radio service's daily log or a GoSpot service journal; `Day:`, Pause, Filter and download. Secret-looking values are shown as `<hidden>` ([§9](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#9-live-logs)).

### Power, Update, Backup/Restore

![Power](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/power.png?raw=true)

![Backup/Restore](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/backup-restore.png?raw=true)

**Update** refreshes the host files and runs `apt-get update` and `upgrade` (keeping your config edits) in the background ([§11](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#11-update)). **Backup/Restore** writes a ZIP of the configuration and also restores a classic `Pi-Star_Config_*.zip` ([§12](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#12-backup-and-restore)).

## Radio services

They ship disabled, and the dashboard has no start/stop/enable buttons: enabling is done over SSH (`sudo systemctl enable --now mmdvmhost.service`). Saving a setting restarts the services it owns ([§14](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#14-the-radio-services)).
