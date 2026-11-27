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

Классическая раскладка Pi-Star: Modes Enabled, Network Status, Radio Info, таблицы режимов, Gateway Activity (Last Heard) и Local RF Activity ([раздел 2](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.ru.md#2-панель-оператора)). На телефоне тоже работает:

![Панель на телефоне](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/dashboard-mobile.png?raw=true)

**Цвета Network Status**: зелёный — режим включён и его демон работает; красный — включён, но не работает (смотреть сюда первым делом); жёлтый — только DMR, последний вход на мастер не удался; серый — выключен.

**Монитор сетевого статуса** ([подробно](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.ru.md#монитор-сетевого-статуса)): каждые 10 с служба управления проверяет эти ячейки. Режим, красный или жёлтый 3 проверки подряд, показывается как упавший (например, `YSF Net down since 12:03, restarted 1×`), а его демон перезапускается — не больше 3 раз в час, потом в строке появляется `operator needed`. События: `journalctl -u gospot-wizard | grep monitor:`. Состояние: `/manage/api/monitor`. Настройки `MONITOR_*` — в `/etc/gospot/gospot.conf`.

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

Сведения об оборудовании, состояние служб и менеджер BrandMeister (раздел 3).

### Configuration

![Configuration](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/configuration.png?raw=true)

Все классические разделы: Control Software, MMDVMHost, General, DMR, D-Star, YSF, P25/NXDN/M17, POCSAG, Mobile GPS, Firewall, Wireless, Remote Access Password, Factory Reset. Отметили режим — его поля появились, сняли — скрылись; до применения ничего не пишется. Каждая запись проверяется, сверяется с ревизией формы и откатывается, если служба не перезапустилась (раздел 4).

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

Поставляются выключенными, а кнопок запуска и включения в панели нет: включение — по SSH (`sudo systemctl enable --now mmdvmhost.service`). Сохранение настройки перезапускает службы, которые ей принадлежат (раздел 14).
