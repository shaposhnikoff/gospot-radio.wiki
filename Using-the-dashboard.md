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

Classic Pi-Star layout: Modes Enabled, Network Status, Radio Info, per-mode tables, Gateway Activity (Last Heard) and Local RF Activity ([§2](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#2-the-operator-dashboard)). Since 0.12.3 the heard lists know every call line the shipped MMDVMHost writes, so YSF RF calls (and the other D-Star, P25, NXDN and M17 call forms) appear too ([§2.7](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#27-gateway-activity--the-last-heard-list)). It also works on a phone:

![Dashboard on a phone](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/dashboard-mobile.png?raw=true)

**Network Status colours** ([§2.4](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#24-network-status)): green — enabled and its daemon is running; red — enabled but not running (look here first); yellow — DMR only, the last master login failed; grey — off.

**Network status monitor** ([details](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#the-network-status-monitor)): every 10 s the management service checks those cells. A mode red or yellow for 3 checks in a row is shown as down (for example `YSF Net down since 12:03, restarted 1×`) and its daemon is restarted, at most 3 times per hour; then the line says `operator needed`. After 0.12.7 (on `main`) it also watches MMDVMHost itself and shows `MMDVMHost not running since …: <its last error line>`. Events: `journalctl -u gospot-wizard | grep monitor:`. State: `/manage/api/monitor`. Settings (`MONITOR_*`) are in `/etc/gospot/gospot.conf`.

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

Hardware information, service status and the BrandMeister manager ([§3](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#3-the-admin-dashboard)). The header shows `Profile: <name>`; on this page the label opens a menu of the profiles. While no modem is chosen (after 0.12.7, on `main`) a yellow `No modem selected` line above the hardware block links to Configuration. The admin menu also has **BrandMeister** (the hotspot as BrandMeister sees it, the master, static talkgroups; [§6.2](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#62-the-brandmeister-page-brandmeister)) and **Profiles** (below).

### Configuration

![Configuration](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/configuration.png?raw=true)

All the classic sections: Control Software, MMDVMHost, General, DMR, D-Star, YSF, P25/NXDN/M17, POCSAG, Mobile GPS, Firewall, Wireless, Remote Access Password, Factory Reset. Ticking a mode shows its fields, unticking hides them; nothing is written until you apply. Every write is validated, checked against a stale-form revision and rolled back if the service fails to restart ([§4](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#4-configuration)).

**First-time setup** ([§4.1](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#41-the-sections-in-page-order)). Since 0.12.7 a fresh board shows **MMDVMHost Configuration** and **Radio/Modem Type** at `--` right away (the radio package creates the controller marker). Choose the Radio/Modem Type **first**, then the modes, callsign, DMR ID and frequency, and press **Apply Changes**. After 0.12.7 (on `main`, in the next release):

- until a modem is chosen, a yellow `No modem selected` banner sits at the top (its link jumps to the row) and the Radio/Modem Type row is highlighted with `Choose your modem first`; both go as soon as you pick one;
- an Apply that would leave a mode on without a modem type is refused and writes nothing;
- the first Apply that leaves a mode on with a modem chosen enables `mmdvmhost.service` and `gospot-watchdog.service`.

| No modem selected | Phone |
| --- | --- |
| ![Configuration without a modem](https://raw.githubusercontent.com/shaposhnikoff/gospot-radio/main/docs/screenshots/configuration-no-modem.png) | ![Configuration without a modem, phone](https://raw.githubusercontent.com/shaposhnikoff/gospot-radio/main/docs/screenshots/configuration-no-modem-mobile.png) |

**Apply.** Every *Apply Changes* button posts the whole form; what you did not touch writes nothing. If the change touches a radio file the radio services restart, gateways first. A value the board rejects comes back in a red box and nothing is written ([§4.15](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#415-how-apply-works)).

**Controller Mode** decides Duplex on duplex hats: `Simplex Node` writes `Duplex=0` (since 0.12.2), and the page shows `Duplex Repeater` whenever `[General] Duplex=1` (since 0.12.7) ([§4.3](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#43-control-software)).

### Profiles

![Profiles](https://raw.githubusercontent.com/shaposhnikoff/gospot-radio/main/docs/screenshots/profiles.png)

`/manage/#profiles` (since 0.12.6 in this layout): openSPOT-style named sets of mode switches, frequencies, DMR masters, colour code and startup reflectors. Station settings (callsign, IDs, modem, passwords, Wi-Fi) are never part of a profile ([§4.17](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#417-profiles)).

- **ON AIR** card: the active profile, its mode chips and frequency, a `modified` badge after a manual change, and *Back to* the previous profile.
- **Unsaved changes**: *Update profile* (store the current values in the active profile), *Save as new…*, *Revert*.
- Mode filters and a card per profile (four in a row on a desktop, one on a phone) with **Switch**, a **☆/★ pin** (pinned first, in the admin header menu and on `/kiosk`), **quick keys 1-9** and a **…** menu (re-apply, rename, duplicate, export, delete). A 1 Hz RX/TX split is flagged as a probable typo.
- **Switch** first shows *was → will be* in a dialog; nothing is written until **Confirm switch**, and the switch goes through the same Apply path as Configuration.
- Save the current settings as a new profile (up to 32), import an exported `.json` by drag and drop. Profiles are not in Backup/Restore yet: export the ones you want to keep.

![Profiles on a phone](https://raw.githubusercontent.com/shaposhnikoff/gospot-radio/main/docs/screenshots/profiles-mobile.png)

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

They ship disabled, and the dashboard has no start/stop buttons. On 0.12.7 and older enable the controller once over SSH (`sudo systemctl enable --now mmdvmhost.service gospot-watchdog.service`); after 0.12.7 (on `main`) the first Configuration Apply with a modem type and a mode does it. `mmdvmhost.service` starts the gateways of the enabled modes. Saving a setting restarts the services it owns ([§14](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#14-the-radio-services)).

- **Host files** arrive a minute after boot while they are missing (since 0.12.7), then daily ([§14.2](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#142-the-host-files-timers)).
- **The watchdog** (`gospot-watchdog`, every five minutes) restarts a missing radio process only when its unit is meant to run — a gateway whose mode is off is left alone (since 0.12.7) ([§14.3](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#143-the-watchdog)).
- **Logs**: the radio programs write daily files to `/var/log/gospot` with `[Log] FileLevel` ≥ 1; Live Logs and `gospot doctor` say when a program in use writes none (since 0.12.5).
