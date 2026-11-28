**English** | [Русский](Hardware-and-OS-support-ru)

# Hardware and OS support

| | Supported |
| --- | --- |
| Boards | Raspberry Pi 2 Model B and newer |
| Architecture | armhf (ARMv7+) today; arm64 is planned |
| OS image | Raspberry Pi OS Lite Trixie (Debian 13), armhf |
| Existing boards | Raspberry Pi OS Bookworm and Trixie |

Source: [README.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/README.md#hardware-and-os-support).

## Packages per OS

| Suite in the apt repository | `gospot` | `gospot-radio` |
| --- | --- | --- |
| `bookworm` | yes | yes |
| `trixie` | yes | yes, its own `…+trixie` build |

`gospot` is a static Go binary plus Python helpers and is the same file in both suites. `gospot-radio` is built separately for each: the Bookworm build is never offered on Trixie because its D-Star daemons link wxWidgets and ALSA, whose armhf ABI changed in Trixie. The radio programs are built from pinned upstream sources in a container of each release. Details: [gospot-repo, Suites](https://github.com/shaposhnikoff/gospot-repo#suites).

## Modems

- **GPIO hats** (for example MMDVM_HS or ZUMspot): `/dev/ttyAMA0`. The serial console must be off and `enable_uart=1` set. The GoSpot image does this already; on an existing system the commands are in [INSTALL.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/INSTALL.md#modem-and-uart-on-an-existing-system).
- **USB modems**: `/dev/ttyUSB0` or `/dev/ttyACM0`, no boot changes needed.
- Choose **Radio/Modem Type** in Configuration → General Configuration; it sets the port and speed. `sudo gospot-findmodem` reports what it finds.
- Modem firmware can be flashed from Expert → **FW**, with a live log.
- Calibration (MMDVMCal, live graph, BER, *Save Offset*) is on the **Calibration** page.

## Displays

Configuration → MMDVMHost Configuration → **MMDVM Display Type**: `None`, `OLED Type 3`, `OLED Type 6`, `Nextion`, `HD44780`, `TFT Serial`, `LCDproc`; the port (`modem` or a `/dev/tty*` the board has) and the Nextion layout. See [OPERATION.md §4.4](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#44-mmdvmhost-configuration).

## Wi-Fi

Wi-Fi status, scan, profiles and country code work over NetworkManager or classic `wpa_supplicant`, selected by one setting. See [OPERATION.md §7](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#7-wi-fi).
