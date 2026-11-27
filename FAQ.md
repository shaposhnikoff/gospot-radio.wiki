**English** | [Русский](FAQ-ru)

# FAQ

**Is GoSpot compatible with Pi-Star?**
The system layout is: configuration files without `.ini` (`/etc/mmdvmhost`, `/etc/dmrgateway`, …), binaries in `/usr/local/bin`, scripts in `/usr/local/sbin`, host files and ID databases in `/usr/local/etc`, controller markers `/etc/dstar-radio.*`. GoSpot reads and writes the same files, so a radio configuration keeps working, and Backup/Restore accepts a classic `Pi-Star_Config_*.zip`. Names are different on purpose: packages `gospot` and `gospot-radio`, settings in `/etc/gospot/gospot.conf`, logs in `/var/log/gospot`. See [README](https://github.com/shaposhnikoff/gospot-radio/blob/main/README.md#pi-star-compatibility).

**Is it Pi-Star or a fork of its dashboard?**
No. The dashboard was rewritten in Go and Svelte, with the classic dashboard as a behavioural reference. GoSpot is not affiliated with or endorsed by the Pi-Star project.

**Is there PHP?**
No PHP in the sources, the packages or at runtime: no PHP-FPM, no nginx, no `/var/www/dashboard`. One Go binary serves everything.

**Can I upgrade a Pi-Star board in place?**
No. Take a classic backup, flash the GoSpot image or install the packages on a clean Raspberry Pi OS, then restore the backup. See [Installation](Installation).

**What is the admin login?**
User `gospot` (classic Pi-Star used `pi-star`). On the image the factory password is `raspberry` and you must change it; after a package install it is random: `sudo cat /etc/gospot/wizard/admin-password`. Configuration → Remote Access Password changes the web password and the `gospot` Linux account together.

**Which ports?**
`8789` operator panel and `/kiosk` (HTTP, read-only), `8788` admin (HTTPS, self-signed certificate), `8787` internal data API used by the other two (the operator port proxies `/api/dashboard` to it).

**Where are the settings?**
GoSpot's own settings (paths, ports, unit names, monitor, Hoseline, log sources) are in `/etc/gospot/gospot.conf`. It is a dpkg conffile, so your edits survive upgrades; restart `gospot-panel`, `gospot-wizard` and `gospot-stage` after editing. Radio settings stay in the Pi-Star files (`/etc/mmdvmhost`, `/etc/dmrgateway`, …) and are edited from Configuration and Expert.

**Why does nothing transmit after installation?**
Radio units are installed disabled on purpose. Configure callsign, ID, frequency and modem, then `sudo systemctl enable --now mmdvmhost.service` (and the gateways you use).

**What does the network status monitor do?**
Every 10 seconds it checks the Network Status cells of the enabled modes. A mode that stays red or yellow for 3 checks is shown as down and its daemon is restarted, at most 3 times per hour. `MONITOR_ACTION=notify` only reports; `MONITOR_ENABLE=0` turns it off. See [OPERATION.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#the-network-status-monitor).

**Where do the host files come from?**
From [gospot-hostfiles](https://github.com/shaposhnikoff/gospot-hostfiles): built from primary sources (RadioID.net, BrandMeister API, XLX API, DVRef, g4klx) and published on GitHub Pages, not from pistar.uk. `gospot-hostfiles.timer` runs `HostFilesUpdate.sh` ten minutes after boot and then daily; **Update** in the admin dashboard runs it too.

**How do I update GoSpot?**
With the apt repository: `sudo apt update && sudo apt upgrade`, or **Update** in the admin dashboard. Without it: install newer `.deb` files from Releases.

**Is there arm64 support?**
Not yet; it is planned.
