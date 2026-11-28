**English** | [Русский](FAQ-ru)

# FAQ

**Is GoSpot compatible with Pi-Star?**
The system layout is: configuration files without `.ini` (`/etc/mmdvmhost`, `/etc/dmrgateway`, …), binaries in `/usr/local/bin`, scripts in `/usr/local/sbin`, host files and ID databases in `/usr/local/etc`, controller markers `/etc/dstar-radio.*`. GoSpot reads and writes the same files, so a radio configuration keeps working, and Backup/Restore accepts a classic `Pi-Star_Config_*.zip`. Names are different on purpose: packages `gospot` and `gospot-radio`, settings in `/etc/gospot/gospot.conf`, logs in `/var/log/gospot`. See [README](https://github.com/shaposhnikoff/gospot-radio/blob/main/README.md#pi-star-compatibility).

**Is it Pi-Star or a fork of its dashboard?**
No. The dashboard was rewritten in Go and Svelte, with the classic dashboard as a behavioural reference. GoSpot is not affiliated with or endorsed by the Pi-Star project.

**Is there PHP?**
No PHP in the sources, the packages or at runtime: no PHP-FPM, no nginx, no `/var/www/dashboard`. One Go binary serves everything.

**Image or apt — which should I use?**
The **image** for a new card: Raspberry Pi OS Lite Trixie armhf with both packages installed, the serial port already prepared for a GPIO hat, and per-board secrets created on the first boot. Download `gospot-trixie-armhf-<version>.img.xz` from the [latest release](https://github.com/shaposhnikoff/gospot-radio/releases/latest) (every release since 0.12.3 has one). **apt** for a Raspberry Pi OS Bookworm or Trixie you already run and want to keep (your users, network setup and other software): add the GoSpot source and `sudo apt install gospot gospot-radio`. Both end up updating the same way, from the apt repository. See [Installation](Installation).

**Can I upgrade a Pi-Star board in place?**
No. Take a classic backup, flash the GoSpot image or install the packages on a clean Raspberry Pi OS, then restore the backup. See [Installation](Installation).

**What is the admin login?**
User `gospot` (classic Pi-Star used `pi-star`). On the image the factory password is `raspberry` and you must change it; after a package install it is random: `sudo cat /etc/gospot/wizard/admin-password`. Configuration → Remote Access Password changes the web password and the `gospot` Linux account together.

**Which password is which?**
- **Admin web password** (user `gospot`): Configuration → Remote Access Password; on the image it also is the SSH password of the `gospot` account. Factory `raspberry` on the image, random after a package install.
- **SSH**: on the image the account `gospot`, the same password as above. On your own Raspberry Pi OS your own account; the packages create no login account.
- **Hotspot Security** (DMR Configuration): the password your DMR master (for example BrandMeister) expects for this hotspot. Not the admin password, not your BrandMeister account password, not the API key.
- **BrandMeister API key** (Expert → API Keys): only for managing talkgroups from the dashboard.
- **Auto AP PSK** (Wireless Configuration): the Wi-Fi key of the board's own access point.
Where each one is stored: [Settings and secrets](Settings-and-secrets).

**Which ports?**
`8789` operator panel and `/kiosk` (HTTP, read-only), `8788` admin (HTTPS, self-signed certificate), `8787` internal data API used by the other two (the operator port proxies `/api/dashboard` to it).

**Where are the settings?**
GoSpot's own settings (paths, ports, unit names, monitor, Hoseline, log sources) are in `/etc/gospot/gospot.conf`. It is a dpkg conffile, so your edits survive upgrades; restart `gospot-panel`, `gospot-wizard` and `gospot-stage` after editing. Radio settings stay in the Pi-Star files (`/etc/mmdvmhost`, `/etc/dmrgateway`, …) and are edited from Configuration and Expert.

**Why is the radio off on a fresh image?**
On purpose: a hotspot that nobody configured must not transmit, so the radio units are installed disabled. In Configuration choose the **Radio/Modem Type** first, then the modes, callsign, DMR ID and frequency, and apply. On 0.12.7 and older then enable the controller once, `sudo systemctl enable --now mmdvmhost.service gospot-watchdog.service`; it starts the gateways of the modes you switched on. After 0.12.7 (on `main`, in the next release) the first Apply with a modem type and a mode does that itself, and an Apply without a modem type is refused, because MMDVMHost cannot start without the modem port.

**What does the network status monitor do?**
Every 10 seconds it checks the Network Status cells of the enabled modes. A mode that stays red or yellow for 3 checks is shown as down and its daemon is restarted, at most 3 times per hour. `MONITOR_ACTION=notify` only reports; `MONITOR_ENABLE=0` turns it off. See [OPERATION.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#the-network-status-monitor).

**Where do the host files come from?**
From [gospot-hostfiles](https://github.com/shaposhnikoff/gospot-hostfiles): built from primary sources (RadioID.net, BrandMeister API, XLX API, DVRef, g4klx) and published on GitHub Pages, not from pistar.uk. `gospot-hostfiles.timer` runs `HostFilesUpdate.sh` daily (with up to two hours of random delay); since 0.12.7 `gospot-hostfiles-missing.timer` also fetches them a minute after boot while they are missing, so a fresh image has them within minutes. **Update** in the admin dashboard runs it too.

**Where do the radio programs come from?**
Since 0.12.7 MMDVMHost, DMRGateway, the YSF/P25/NXDN/M17/DAPNET/APRS gateways, MMDVMCal, the cross-mode bridges and the D-Star daemons are built from pinned upstream sources (g4klx and the other upstreams), at the revisions the earlier builds came from, so configuration formats and log lines are unchanged. Only the `sbin` tools, `platformDetect.sh`, modem firmware and the clean default configuration still come from the Pi-Star trees, renamed for the GoSpot layout.

**How do I update GoSpot?**
With the apt repository: `sudo apt update && sudo apt upgrade`, or **Update** in the admin dashboard. Without it: install newer `.deb` files from Releases. Your settings and radio configuration are kept. What changed: [Changelog](Changelog); your version: `gospot version`.

**Is there arm64 support?**
Not yet; it is planned.
