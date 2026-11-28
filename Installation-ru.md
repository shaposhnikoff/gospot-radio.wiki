[English](Installation) | **Русский**

# Установка

Три способа. Полная процедура со списком всего, что создают пакеты, — в [docs/INSTALL.ru.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/INSTALL.ru.md).

## 1. Записать образ

Raspberry Pi OS Lite Trixie (Debian 13), armhf, с `gospot` и `gospot-radio`, установленными через `apt`. CI собирает его для каждого релиза из собственных пакетов релиза и прикладывает к релизу, начиная с 0.12.3. Скачайте из *Assets* [последнего релиза](https://github.com/shaposhnikoff/gospot-radio/releases/latest):

```
gospot-trixie-armhf-<версия>.img.xz            # образ
gospot-trixie-armhf-<версия>.img.xz.sha256     # его контрольная сумма
gospot-trixie-armhf-<версия>.manifest          # коммиты исходников, версии пакетов
```

Перед записью проверьте сумму:

```sh
sha256sum -c gospot-trixie-armhf-<версия>.img.xz.sha256
```

У релиза, опубликованного несколько минут назад, образа может ещё не быть: сборка образа занимает около четверти часа. Образ можно собрать и самому из [`image/`](https://github.com/shaposhnikoff/gospot-radio/blob/main/image/README.md) командой `./image/build.sh`.

Запись — через Raspberry Pi Imager (*Choose OS → Use custom*) или `dd` (см. [INSTALL.ru.md, раздел 1](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/INSTALL.ru.md#1-запись-образа)). Экран настройки Imager (имя хоста, пользователь, Wi-Fi, ключ SSH) работает.

### Первая загрузка

При первой загрузке `gospot-firstboot.service` создаёт TLS-ключ и самоподписанный сертификат этой платы и ставит заводской пароль админки; ключи SSH создаёт сама Raspberry Pi OS. Платы, записанные из одного образа, не делят никаких секретов. Через минуту после загрузки `gospot-hostfiles-missing.timer` скачивает списки хостов и `DMRIds.dat`: при наличии сети они появляются за несколько минут (без сети попытки повторяются каждые 10 минут около шести часов).

| Что | Адрес | Пользователь | Пароль |
| --- | --- | --- | --- |
| SSH | `gospot.local` | `gospot` | `raspberry` |
| Панель оператора | `http://gospot.local:8789/` | — | — |
| Табло | `http://gospot.local:8789/kiosk` | — | — |
| Админка | `https://gospot.local:8788/manage/` | `gospot` | `raspberry` |

Если `gospot.local` не находится, используйте IP-адрес платы. Сертификат админки самоподписанный: перед тем как ему доверять, сверьте отпечаток (`openssl x509 -in /etc/gospot/wizard/tls-cert.pem -noout -fingerprint -sha256` на плате).

**Сразу смените пароль**: Configuration → Remote Access Password. Это меняет и пароль веб-админки, и пароль учётной записи `gospot` (SSH); заводской `raspberry` не принимается.

**На свежем образе радио выключено** намеренно: ничего не передаётся, пока вы его не настроите (см. [Первую настройку](#первая-настройка)).

## 2. Установка из apt-репозитория

На уже работающую Raspberry Pi OS Bookworm или Trixie (armhf, Raspberry Pi 2 и новее). Подписанный репозиторий — <https://shaposhnikoff.github.io/gospot-repo/>:

```sh
sudo curl -fsSL https://shaposhnikoff.github.io/gospot-repo/gospot.gpg \
  -o /usr/share/keyrings/gospot.gpg
. /etc/os-release
cat <<SRC | sudo tee /etc/apt/sources.list.d/gospot.sources
Types: deb
URIs: https://shaposhnikoff.github.io/gospot-repo
Suites: $VERSION_CODENAME
Components: main
Signed-By: /usr/share/keyrings/gospot.gpg
SRC
sudo apt update
sudo apt install gospot gospot-radio
```

Отпечаток ключа подписи: `BAE2 BDB8 5D5A A85A CC6C 174F 94D8 D3BA 03C7 0201` (`gpg --show-keys /usr/share/keyrings/gospot.gpg`). Сверьте его с указанным на сайте.

- В **Bookworm** и **Trixie** есть оба пакета; в выпуске `trixie` — своя сборка `gospot-radio` `…+trixie`. Сборку для Bookworm на Trixie не предлагают никогда: её D-Star-демоны не совпадают с библиотеками Trixie с 64-битным `time_t`.
- Пакет `gospot` сам ведёт источник, поэтому плата, установленная из файлов `.deb` или из образа, тоже обновляется из репозитория. Чтобы это прекратить, удалите файл источника; обновления его не вернут.
- **Откат**: каждый релиз хранится как подписанный снимок выпуска ([INSTALL.ru.md, Откат](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/INSTALL.ru.md#откат)).

## 3. Установка файлов .deb из Releases

Скачайте оба файла `.deb` для своего выпуска и `SHA256SUMS` из [релиза](https://github.com/shaposhnikoff/gospot-radio/releases/latest), проверьте и поставьте **одной командой**, чтобы `apt` разрешил зависимости. Точные команды есть в описании релиза:

```sh
sha256sum -c --ignore-missing SHA256SUMS
sudo apt update
sudo apt install ./gospot_<версия>_armhf.deb ./gospot-radio_<версия>_armhf.deb           # bookworm
sudo apt install ./gospot_<версия>_armhf.deb ./gospot-radio_<версия>+trixie_armhf.deb    # trixie
```

## После установки пакетов

- Пароль админки на свежей установке **случайный**: `sudo cat /etc/gospot/wizard/admin-password`, затем смените его в Configuration.
- На вашей собственной Raspberry Pi OS пакеты не создают учётной записи `gospot` для входа; остаётся ваш пользователь SSH.
- Модему-«шапке» на GPIO нужен свободный последовательный порт (без последовательной консоли, `enable_uart=1`); пакеты загрузочные файлы не трогают. Команды — в [INSTALL.ru.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/INSTALL.ru.md#модем-и-uart-на-готовой-системе). В образе это уже сделано.
- Переход с Pi-Star: обновления «на месте» нет. Сделайте классическую резервную копию (Backup/Restore), поставьте GoSpot на чистую систему или запишите образ и восстановите копию.

## Первая настройка

В `https://<плата>:8788/manage/` → **Configuration** ([INSTALL.ru.md, первая настройка](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/INSTALL.ru.md#первая-настройка)):

1. Пароль — Remote Access Password.
2. **Сначала Radio/Modem Type** — General Configuration. Он записывает порт модема, без которого MMDVMHost не работает. После 0.12.7 (в `main`, в следующем релизе) страница показывает жёлтую полосу `No modem selected`, пока тип не выбран, а Apply, который включает режим без него, отклоняется. `sudo gospot-findmodem` сообщит, какой модем найден.
3. Позывной, DMR ID и частота — General Configuration.
4. Контроллер и режимы — Control Software (MMDVMHost, симплекс или дуплекс) и переключатели режимов в MMDVMHost Configuration. Включённый режим сразу показывает свой раздел.
5. Мастер DMR — DMR Configuration, с паролем **Hotspot Security**, который ждёт ваш мастер (это не пароль админки и не ключ API). Для управления группами BrandMeister добавьте ключ API в Expert → API Keys.
6. **Apply Changes**, затем включите радио. После 0.12.7 (в `main`, в следующем релизе) первый Apply, после которого включён режим и выбран модем, сам включает `mmdvmhost.service` и `gospot-watchdog.service`. В 0.12.7 и старше включите их один раз вручную; дальше MMDVMHost сам запускает шлюзы включённых режимов:

   ```sh
   sudo systemctl enable --now mmdvmhost.service gospot-watchdog.service
   ```
7. Посмотрите Live Logs и панель оператора, затем сделайте резервную копию (и экспортируйте созданные профили).

## Обновление

- **apt** (платы с образом и все платы с источником GoSpot): `sudo apt update && sudo apt upgrade` или **Update** в админке. `gospot.conf` и конфигурация радиочасти сохраняются. Если релизу нужна новая зависимость, он остаётся `kept back` до `sudo apt install gospot gospot-radio`.
- **Файлы .deb**: поставьте оба новых файла одной командой, как в разделе 3.
- **Новый образ**: резервная копия, прошивка, смена пароля, восстановление. SSH после этого предупредит о сменившемся ключе хоста: `ssh-keygen -R gospot.local` на вашем компьютере.
- **Пилотная плата с машины разработчика**: `dashboard/scripts/install-release v<версия>` или `install-release --apt` ([INSTALL.ru.md, раздел 4](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/INSTALL.ru.md#4-обновление)).

Что изменилось в каждой версии — [Журнал изменений](Changelog-ru).
