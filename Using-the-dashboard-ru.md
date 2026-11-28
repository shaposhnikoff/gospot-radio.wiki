[English](Using-the-dashboard) | **Русский**

# Работа с панелью

Короткий обзор. Подробно каждая страница описана в [docs/OPERATION.ru.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.ru.md).

| Что | Адрес | Вход |
| --- | --- | --- |
| Панель оператора | `http://<плата>:8789/` | без входа, только чтение (GET/HEAD) |
| Табло | `http://<плата>:8789/kiosk` | без входа |
| Админка | `https://<плата>:8788/manage/` | `gospot` |

Старые закладки Pi-Star (`/admin/`, `/admin/configure.php`, `/admin/live_modem_log.php`, …) перенаправляются на соответствующие страницы GoSpot.

## Почему быстро

- Один нативный бинарник на Go (`/usr/lib/gospot/panel`) отдаёт страницу оператора, админку и API данных. Ни PHP, ни nginx, ни PHP-FPM.
- Страница на Svelte раз в секунду запрашивает один JSON (`/api/dashboard`) и обновляется на месте, без перезагрузки.
- Сервер пересобирает этот снимок не чаще раза в 500 мс, сколько бы браузеров ни смотрело. Last Heard берётся из одного следящего чтения журнала, а не из разбора журнала на каждый запрос (раздел 2.11 руководства).

## Панель оператора

![Панель оператора](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/dashboard.png?raw=true)

Классическая раскладка Pi-Star: Modes Enabled, Network Status, Radio Info, таблицы режимов, Gateway Activity (Last Heard) и Local RF Activity ([раздел 2](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.ru.md#2-панель-оператора)). С 0.12.3 списки услышанных знают все строки вызовов, которые пишет поставляемый MMDVMHost, поэтому в них попадают и RF-вызовы YSF (и другие формы вызовов D-Star, P25, NXDN и M17) ([раздел 2.7](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.ru.md#27-gateway-activity--список-последних-станций)). На телефоне тоже работает:

![Панель на телефоне](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/dashboard-mobile.png?raw=true)

**Цвета Network Status**: зелёный — режим включён и его демон работает; красный — включён, но не работает (смотреть сюда первым делом); жёлтый — только DMR, последний вход на мастер не удался; серый — выключен.

**Монитор сетевого статуса** ([подробно](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.ru.md#монитор-сетевого-статуса)): каждые 10 с служба управления проверяет эти ячейки. Режим, красный или жёлтый 3 проверки подряд, показывается как упавший (например, `YSF Net down since 12:03, restarted 1×`), а его демон перезапускается — не больше 3 раз в час, потом в строке появляется `operator needed`. После 0.12.7 (в `main`) он следит и за самим MMDVMHost и показывает `MMDVMHost not running since …: <последняя строка ошибки>`. События: `journalctl -u gospot-wizard | grep monitor:`. Состояние: `/manage/api/monitor`. Настройки `MONITOR_*` — в `/etc/gospot/gospot.conf`.

### BrandMeister Hoseline

![Плеер Hoseline](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/hoseline.png?raw=true)

Плеер только для прослушивания под Local RF Activity: сначала избранные группы, затем все разговорные группы BrandMeister из справочников, с поиском. Звук ретранслирует плата, ключ API не нужен ([2.9](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.ru.md#29-плеер-brandmeister-hoseline)).

### Менеджеры соединений

BrandMeister (подписки TS1/TS2, статические группы, сброс динамических, завершение QSO — нужен ключ API BM), TGIF, YSF, P25, NXDN, M17 и D-Star (раздел 6).

## Табло /kiosk

![Kiosk 1280×720](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/kiosk.png?raw=true)

Полноэкранный вид только для чтения для телевизора рядом с хотспотом (1920×1080, 1280×720, портрет 1080×1920): текущий вызов с именем оператора и названием группы или `Listening` со временем с последнего вызова, ниже последние вызовы, BER и сигнал. Если плата перестала отвечать, табло пишет `Connection lost` (раздел 13).

## Админка

![Админка](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/admin.png?raw=true)

Сведения об оборудовании, состояние служб и менеджер BrandMeister (раздел 3). В шапке — `Profile: <имя>`; на этой странице надпись открывает меню профилей. Пока модем не выбран (после 0.12.7, в `main`), над блоком оборудования стоит жёлтая строка `No modem selected` со ссылкой на Configuration. В меню админки есть также **BrandMeister** (хотспот так, как его видит BrandMeister, мастер, статические группы; [раздел 6.2](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.ru.md#62-страница-brandmeister-brandmeister)) и **Profiles** (ниже).

### Configuration

![Configuration](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/configuration.png?raw=true)

Все классические разделы: Control Software, MMDVMHost, General, DMR, D-Star, YSF, P25/NXDN/M17, POCSAG, Mobile GPS, Firewall, Wireless, Remote Access Password, Factory Reset. Отметили режим — его поля появились, сняли — скрылись; до применения ничего не пишется. Каждая запись проверяется, сверяется с ревизией формы и откатывается, если служба не перезапустилась (раздел 4).

**Первая настройка** ([раздел 4.1](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.ru.md#41-разделы-в-порядке-страницы)). С 0.12.7 новая плата сразу показывает **MMDVMHost Configuration** и **Radio/Modem Type** со значением `--` (радиопакет создаёт маркер контроллера). Выберите Radio/Modem Type **первым**, затем режимы, позывной, DMR ID и частоту и нажмите **Apply Changes**. После 0.12.7 (в `main`, в следующем релизе):

- пока модем не выбран, сверху стоит жёлтая полоса `No modem selected` (её ссылка ведёт к строке), а строка Radio/Modem Type подсвечена с подписью `Choose your modem first`; обе пропадают, как только модем выбран;
- Apply, после которого режим остался бы включён без типа модема, отклоняется и ничего не пишет;
- первый Apply, после которого включён режим и выбран модем, включает `mmdvmhost.service` и `gospot-watchdog.service`.

| Модем не выбран | Телефон |
| --- | --- |
| ![Configuration без модема](https://raw.githubusercontent.com/shaposhnikoff/gospot-radio/main/docs/screenshots/configuration-no-modem.png) | ![Configuration без модема, телефон](https://raw.githubusercontent.com/shaposhnikoff/gospot-radio/main/docs/screenshots/configuration-no-modem-mobile.png) |

**Apply.** Каждая кнопка *Apply Changes* отправляет всю форму; то, чего вы не трогали, ничего не пишет. Если изменение касается файла радиочасти, радиослужбы перезапускаются, шлюзы первыми. Значение, которое плата отвергает, возвращается в красной рамке, и ничего не пишется ([раздел 4.15](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.ru.md#415-как-работает-apply)).

**Controller Mode** решает Duplex на дуплексных платах: `Simplex Node` пишет `Duplex=0` (с 0.12.2), а страница показывает `Duplex Repeater` всякий раз, когда `[General] Duplex=1` (с 0.12.7) ([раздел 4.3](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.ru.md#43-control-software)).

### Profiles

![Profiles](https://raw.githubusercontent.com/shaposhnikoff/gospot-radio/main/docs/screenshots/profiles.png)

`/manage/#profiles` (в этом виде с 0.12.6): именованные наборы переключателей режимов, частот, мастеров DMR, цветового кода и стартовых рефлекторов, как в openSPOT. Настройки станции (позывной, ID, модем, пароли, Wi-Fi) в профиль не входят никогда ([раздел 4.17](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.ru.md#417-профили)).

- Карточка **ON AIR**: активный профиль, метки его режимов и частота, отметка `modified` после ручного изменения и *Back to* — к предыдущему профилю.
- **Unsaved changes**: *Update profile* (записать текущие значения в активный профиль), *Save as new…*, *Revert*.
- Фильтры по режимам и карточка на каждый профиль (четыре в ряд на компьютере, одна на телефоне) с **Switch**, **☆/★ закреплением** (закреплённые идут первыми, есть в меню шапки админки и на `/kiosk`), **быстрыми клавишами 1-9** и меню **…** (re-apply, rename, duplicate, export, delete). Разнос RX/TX в 1 Гц помечается как вероятная опечатка.
- **Switch** сначала показывает *was → will be* в диалоге; ничего не пишется до **Confirm switch**, а само переключение идёт тем же путём Apply, что и Configuration.
- Сохранение текущих настроек как нового профиля (до 32), импорт экспортированного `.json` перетаскиванием. В Backup/Restore профилей пока нет: экспортируйте те, что хотите сохранить.

![Profiles на телефоне](https://raw.githubusercontent.com/shaposhnikoff/gospot-radio/main/docs/screenshots/profiles-mobile.png)

### Expert

![Expert](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/expert.png?raw=true)

Quick Edit и Full Edit радиофайлов, API Keys (BrandMeister, DAPNET, TGIF), CSS Tool, прошивка модема (FW), SSH Access и тест джиттера (раздел 5).

### Live Logs

![Live Logs](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/live-logs.png?raw=true)

Селектор `Log:` показывает дневной журнал любой радиослужбы или журнал службы GoSpot; `Day:`, пауза, фильтр, скачивание. Похожие на секреты значения заменяются на `<hidden>` ([раздел 9](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.ru.md#9-live-logs)).

### Power, Update, Backup/Restore

![Power](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/power.png?raw=true)

![Backup/Restore](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/backup-restore.png?raw=true)

**Update** обновляет справочники и выполняет `apt-get update` и `upgrade` (ваши правки конфигураций сохраняются) в фоне (раздел 11). **Backup/Restore** пишет ZIP с конфигурацией и восстанавливает классический `Pi-Star_Config_*.zip` (раздел 12).

## Радиослужбы

Поставляются выключенными, а кнопок запуска и остановки в панели нет. В 0.12.7 и старше включите контроллер один раз по SSH (`sudo systemctl enable --now mmdvmhost.service gospot-watchdog.service`); после 0.12.7 (в `main`) это делает первый Apply в Configuration с типом модема и режимом. `mmdvmhost.service` запускает шлюзы включённых режимов. Сохранение настройки перезапускает службы, которые ей принадлежат (раздел 14).

- **Справочники** приходят через минуту после загрузки, пока их нет (с 0.12.7), затем ежедневно ([раздел 14.2](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.ru.md#142-таймеры-справочников)).
- **Сторож** (`gospot-watchdog`, каждые пять минут) перезапускает пропавший радиопроцесс, только если его юниту положено работать, — шлюз выключенного режима не трогается (с 0.12.7) ([раздел 14.3](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.ru.md#143-watchdog)).
- **Журналы**: радиопрограммы пишут ежедневные файлы в `/var/log/gospot` при `[Log] FileLevel` ≥ 1; Live Logs и `gospot doctor` сообщают, если используемая программа их не пишет (с 0.12.5).
