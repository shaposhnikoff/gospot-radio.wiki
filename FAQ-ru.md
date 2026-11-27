[English](FAQ) | **Русский**

# Вопросы и ответы

**GoSpot совместим с Pi-Star?**
Совместима раскладка системы: конфигурации без `.ini` (`/etc/mmdvmhost`, `/etc/dmrgateway`, …), бинарники в `/usr/local/bin`, скрипты в `/usr/local/sbin`, справочники и базы ID в `/usr/local/etc`, маркеры контроллера `/etc/dstar-radio.*`. GoSpot читает и пишет те же файлы, поэтому настройка радиочасти продолжает работать, а Backup/Restore принимает классический `Pi-Star_Config_*.zip`. Имена отличаются намеренно: пакеты `gospot` и `gospot-radio`, настройки в `/etc/gospot/gospot.conf`, журналы в `/var/log/gospot`. См. [README.ru.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/README.ru.md).

**Это Pi-Star или форк его панели?**
Нет. Панель написана заново на Go и Svelte, классическая панель служила эталоном поведения. Проект Pi-Star не имеет к GoSpot отношения и не поддерживает его.

**Есть ли PHP?**
Нет — ни в исходниках, ни в пакетах, ни во время работы: ни PHP-FPM, ни nginx, ни `/var/www/dashboard`. Всё отдаёт один бинарник на Go.

**Можно ли обновить плату Pi-Star на месте?**
Нет. Сделайте классическую резервную копию, запишите образ GoSpot или поставьте пакеты на чистую Raspberry Pi OS и восстановите копию. См. [Установка](Installation-ru).

**Какой логин в админке?**
Пользователь `gospot` (в классическом Pi-Star был `pi-star`). В образе заводской пароль `raspberry`, его нужно сменить; после установки пакетов пароль случайный: `sudo cat /etc/gospot/wizard/admin-password`. Configuration → Remote Access Password меняет и веб-пароль, и пароль учётной записи `gospot`.

**Какие порты?**
`8789` — панель оператора и `/kiosk` (HTTP, только чтение), `8788` — админка (HTTPS, самоподписанный сертификат), `8787` — внутренний API данных, к которому обращаются две другие службы.

**Где настройки?**
Собственные настройки GoSpot (пути, порты, юниты, монитор, Hoseline, источники журналов) — в `/etc/gospot/gospot.conf`. Это conffile dpkg, ваши правки переживают обновления; после ручной правки перезапустите `gospot-panel`, `gospot-wizard` и `gospot-stage`. Настройки радиочасти остаются в файлах Pi-Star (`/etc/mmdvmhost`, `/etc/dmrgateway`, …) и меняются через Configuration и Expert.

**Почему после установки ничего не выходит в эфир?**
Радиоюниты намеренно ставятся выключенными. Настройте позывной, ID, частоту и модем, затем `sudo systemctl enable --now mmdvmhost.service` (и нужные шлюзы).

**Что делает монитор сетевого статуса?**
Каждые 10 секунд проверяет ячейки Network Status включённых режимов. Режим, который 3 проверки подряд красный или жёлтый, показывается как упавший, а его демон перезапускается — не больше 3 раз в час. `MONITOR_ACTION=notify` — только сообщать; `MONITOR_ENABLE=0` — выключить. См. [OPERATION.ru.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.ru.md#монитор-сетевого-статуса).

**Откуда берутся справочники?**
Из [gospot-hostfiles](https://github.com/shaposhnikoff/gospot-hostfiles): они собираются из первоисточников (RadioID.net, BrandMeister API, XLX API, DVRef, g4klx) и публикуются на GitHub Pages, а не берутся с pistar.uk. `gospot-hostfiles.timer` запускает `HostFilesUpdate.sh` через десять минут после загрузки и затем ежедневно; кнопка **Update** в админке тоже его запускает.

**Как обновлять GoSpot?**
С apt-репозиторием: `sudo apt update && sudo apt upgrade` или **Update** в админке. Без него — поставить новые `.deb` из Releases.

**Есть ли arm64?**
Пока нет, в планах.
