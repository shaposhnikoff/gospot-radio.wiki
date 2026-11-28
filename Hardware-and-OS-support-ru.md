[English](Hardware-and-OS-support) | **Русский**

# Железо и ОС

| | Поддерживается |
| --- | --- |
| Платы | Raspberry Pi 2 Model B и новее |
| Архитектура | сейчас armhf (ARMv7+); arm64 в планах |
| Образ ОС | Raspberry Pi OS Lite Trixie (Debian 13), armhf |
| Готовые платы | Raspberry Pi OS Bookworm и Trixie |

Источник: [README.ru.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/README.ru.md).

## Пакеты по версиям ОС

| Набор в apt-репозитории | `gospot` | `gospot-radio` |
| --- | --- | --- |
| `bookworm` | да | да |
| `trixie` | да | да, своя сборка `…+trixie` |

`gospot` — статический бинарник Go и помощники на Python, в обоих выпусках это один и тот же файл. `gospot-radio` собирается отдельно для каждого: сборку для Bookworm на Trixie не предлагают никогда, потому что демоны D-Star связаны с wxWidgets и ALSA, у которых в Trixie сменился ABI armhf. Радиопрограммы собираются из закреплённых исходников апстрима в контейнере каждого выпуска. Подробно: [gospot-repo, Suites](https://github.com/shaposhnikoff/gospot-repo#suites).

## Модемы

- **Платы на GPIO** (например, MMDVM_HS или ZUMspot): `/dev/ttyAMA0`. Последовательная консоль должна быть выключена, а `enable_uart=1` — включён. В образе GoSpot это уже сделано; для готовой системы команды — в [INSTALL.ru.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/INSTALL.ru.md).
- **USB-модемы**: `/dev/ttyUSB0` или `/dev/ttyACM0`, менять загрузочные файлы не нужно.
- Выберите **Radio/Modem Type** в Configuration → General Configuration — это задаёт порт и скорость. `sudo gospot-findmodem` покажет, что найдено.
- Прошивка модема — Expert → **FW**, с живым журналом.
- Калибровка (MMDVMCal, живой график, BER, *Save Offset*) — страница **Calibration**.

## Дисплеи

Configuration → MMDVMHost Configuration → **MMDVM Display Type**: `None`, `OLED Type 3`, `OLED Type 6`, `Nextion`, `HD44780`, `TFT Serial`, `LCDproc`; порт (`modem` или `/dev/tty*` платы) и раскладка Nextion. См. [OPERATION.ru.md, 4.4](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.ru.md).

## Wi-Fi

Состояние, сканирование, профили и код страны — через NetworkManager или классический `wpa_supplicant`, выбирается одной настройкой. См. [OPERATION.ru.md, раздел 7](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.ru.md#7-wi-fi).
