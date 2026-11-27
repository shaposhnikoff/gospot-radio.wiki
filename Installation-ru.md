[English](Installation) | **Русский**

# Установка

Три способа. Полная процедура со списком всего, что создают пакеты, — в [docs/INSTALL.ru.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/INSTALL.ru.md).

## 1. Записать образ

Raspberry Pi OS Lite Trixie (Debian 13), armhf, с `gospot` и `gospot-radio`, установленными через `apt`. Образ собирается из [`image/`](https://github.com/shaposhnikoff/gospot-radio/blob/main/image/README.md) командой `./image/build.sh`; рядом с ним лежат контрольная сумма `.sha256` и `.manifest` (коммиты исходников, версии пакетов). Перед записью проверьте сумму:

```sh
sha256sum -c image_*-gospot-trixie-armhf.img.xz.sha256
```

Запись — через Raspberry Pi Imager (*Choose OS → Use custom*) или `dd` (см. [INSTALL.ru.md, раздел 1](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/INSTALL.ru.md)). Экран настройки Imager (имя хоста, пользователь, Wi-Fi, ключ SSH) работает.

При первой загрузке `gospot-firstboot.service` создаёт TLS-ключ и самоподписанный сертификат этой платы и ставит заводской пароль админки; ключи SSH создаёт сама Raspberry Pi OS. Платы, записанные из одного образа, не делят никаких секретов.

| Что | Адрес | Пользователь | Пароль |
| --- | --- | --- | --- |
| SSH | `gospot.local` | `gospot` | `raspberry` |
| Панель оператора | `http://gospot.local:8789/` | — | — |
| Табло | `http://gospot.local:8789/kiosk` | — | — |
| Админка | `https://gospot.local:8788/manage/` | `gospot` | `raspberry` |

**Первым делом смените пароль**: Configuration → Remote Access Password. Форма меняет и пароль админки, и пароль учётной записи `gospot`.

## 2. Установить из apt-репозитория

Подписанный репозиторий: <https://shaposhnikoff.github.io/gospot-repo/>. Команды — из [README gospot-repo](https://github.com/shaposhnikoff/gospot-repo):

```sh
sudo curl -fsSL https://shaposhnikoff.github.io/gospot-repo/gospot.gpg \
  -o /usr/share/keyrings/gospot.gpg
cat <<'SRC' | sudo tee /etc/apt/sources.list.d/gospot.sources
Types: deb
URIs: https://shaposhnikoff.github.io/gospot-repo
Suites: bookworm
Components: main
Signed-By: /usr/share/keyrings/gospot.gpg
SRC
sudo apt update
sudo apt install gospot gospot-radio
```

Отпечаток ключа подписи: `BAE2 BDB8 5D5A A85A CC6C 174F 94D8 D3BA 03C7 0201` — сверьте с тем, что на сайте. Дальше обновления — `sudo apt update && sudo apt upgrade` (или **Update** в админке).

- **Bookworm**: `Suites: bookworm` — оба пакета.
- **Trixie**: `Suites: trixie` — пока только `gospot`. Сборка `gospot-radio` под Bookworm на Trixie не предлагается: демоны D-Star связаны с wxWidgets и ALSA, у которых в Trixie сменился ABI armhf (переход на 64-битный `time_t`). Платы с образом GoSpot сохраняют тот `gospot-radio`, с которым образ собран.
- **Откат**: каждый релиз хранится как подписанный снимок; см. [Rollback](https://github.com/shaposhnikoff/gospot-repo#rollback).

## 3. Поставить .deb из Releases

Скачайте оба `.deb` и `SHA256SUMS` с <https://github.com/shaposhnikoff/gospot-radio/releases>, проверьте и поставьте **одной командой**, чтобы `apt` разрешил зависимости:

```sh
sha256sum -c SHA256SUMS
sudo apt update
sudo apt install ./gospot_<версия>_armhf.deb ./gospot-radio_<версия>_armhf.deb
```

## После установки пакетов

- Пароль админки при новой установке **случайный**: `sudo cat /etc/gospot/wizard/admin-password`, затем смените его в Configuration.
- Модему на GPIO нужен свободный последовательный порт (без консоли, `enable_uart=1`); пакеты загрузочные файлы не правят. Команды — в [INSTALL.ru.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/INSTALL.ru.md). В образе это уже сделано.
- Переход с Pi-Star: обновления «на месте» нет. Сделайте классическую резервную копию (Backup/Restore), поставьте GoSpot на чистую систему или запишите образ и восстановите копию.

## Первая настройка

В `https://<плата>:8788/manage/` (см. [INSTALL.ru.md, раздел 3](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/INSTALL.ru.md)):

1. Пароль — Configuration → Remote Access Password.
2. Позывной и DMR ID — General Configuration.
3. Частота и Radio/Modem Type — General Configuration. `sudo gospot-findmodem` покажет найденный модем.
4. Контроллер и режимы — Control Software и MMDVMHost Configuration.
5. Мастер DMR — DMR Configuration. Для управления группами BrandMeister добавьте ключ API в Expert → API Keys.
6. Включите нужные радиослужбы — они поставляются **выключенными**:

   ```sh
   sudo systemctl enable --now mmdvmhost.service dmrgateway.service
   ```
7. Посмотрите Live Logs и панель оператора, затем сделайте резервную копию.
