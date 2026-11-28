[English](Troubleshooting) | **Русский**

# Неполадки

Частые проблемы коротко. Проверки и нужные строки журналов — в [docs/TROUBLESHOOTING.ru.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.ru.md) (номера разделов указаны в таблице).

## Первые пять минут

```sh
systemctl status gospot-stage gospot-panel gospot-wizard --no-pager
ls -l /etc/dstar-radio.*          # должен быть ровно один маркер контроллера
systemctl list-units 'mmdvmhost*' 'dmrgateway*' '*gateway*' 'gospot-*' --all --no-pager
sudo tail -n 50 /var/log/gospot/MMDVM-$(date -u +%F).log
```

Три факта объясняют большинство жалоб «ничего не работает» (раздел 0):

1. Радиослужбы поставляются **выключенными**. В 0.12.7 и старше включите контроллер один раз: `sudo systemctl enable --now mmdvmhost.service gospot-watchdog.service` (он запускает шлюзы включённых режимов). После 0.12.7 (в `main`) это делает первый Apply в Configuration с выбранным Radio/Modem Type и режимом.
2. Панель не умеет запускать и останавливать службы — только перезапускает их после сохранения настройки (и один раз включает контроллер, как выше).
3. Обработчик службы может «успешно» завершиться, ничего не запустив (следующий пункт).

## Проблемы

| Симптом | Вероятная причина и что делать | Раздел |
| --- | --- | --- |
| В Configuration нет MMDVMHost Configuration, переключателей режимов и Radio/Modem Type | Нет маркера контроллера: образы и пакеты до 0.12.7 его не создавали. Обновите `gospot-radio` или примените Configuration с Control Software на MMDVMHost | [0](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.ru.md#в-configuration-нет-раздела-mmdvmhost) |
| Новая плата: режимы включены, MMDVMHost не работает (в журнале — assertion `!device.empty()`) | Не выбран **Radio/Modem Type**, поэтому в `/etc/mmdvmhost` нет `[Modem] UARTPort`. Выберите модем в General Configuration и примените. После 0.12.7 такой Apply отклоняется, а юнит показывает `failed` с причиной | [0](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.ru.md#mmdvmhost-не-запускается) |
| Сразу после первой загрузки нет списков хостов и `DMRIds.dat` | С 0.12.7 они скачиваются через минуту после загрузки и повторяются каждые 10 минут; проверьте сеть или `sudo systemctl start gospot-hostfiles.service`. Старые образы ждали ежедневного таймера (до ~2 ч) | [8](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.ru.md#нет-сразу-после-первой-загрузки) |
| SSH: `Permission denied` или `REMOTE HOST IDENTIFICATION HAS CHANGED` после перепрошивки | Учётная запись образа — `gospot` (заводской пароль `raspberry`, меняется вместе с паролем админки). После перепрошивки: `ssh-keygen -R gospot.local` | [0](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.ru.md#не-удаётся-войти-по-ssh) |
| Юнит `active`, а демона нет; ячейка Network Status красная | В конфигурации остался заглушечный позывной Pi-Star `M1ABC` / `1234567`. Укажите позывной и DMR ID в Configuration → General Configuration и примените | 1 |
| `Trx` показывает `OFFLINE`, нет `FW`/`TCXO` | Неверный Radio/Modem Type, UART занят консолью, порт держит калибровка, не та прошивка | 2 |
| Модем отвечает (`FW` есть), но ничего не слышит или BER высокий | Радиостанция не на частоте RX хотспота (разнос в 1 Гц — опечатка), не совпадает режим или цветовой код DMR, на симплексном хотспоте — второй тайм-слот, смещение RX (Calibration → Save Offset), антенна, перегрузка от слишком близкой радиостанции | [2](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.ru.md#отвечает-но-ничего-не-слышит) |
| `DMR Net` жёлтый, мастер закрывает соединение | Неверный пароль Hotspot Security (это не пароль панели и не ключ API), повтор ID без разных ESSID, не тот мастер, старый справочник | 3 |
| Шлюз YSF/P25/NXDN/M17 молчит или нет его менеджера | Режим выключен в MMDVMHost, служба не включена, защита от заглушек, выключен `[Remote Commands]`, нет справочника | 4 |
| Не пускает в админку | Прочитайте или задайте заново `/etc/gospot/wizard/admin-password`, перезапустите `gospot-wizard` | 6 |
| Нет строк Last Heard | MMDVMHost не пишет в `/var/log/gospot`, не совпадает источник журнала, или просто не было вызовов после перезапуска / полуночи UTC | 7 |
| В Last Heard нет RF-вызовов YSF, `Trx` при передаче YSF показывает DMR | Исправлено в 0.12.3 (разбор не знал строк вызовов YSF): обновитесь | [7](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.ru.md#варианты-отказа) |
| Шлюз работает, но журнала нет (Live Logs: `file logging is off`) | `[Log] FileLevel=0` или `FilePath` вне `/var/log/gospot`; `gospot doctor` пишет `radio logging WARN`. Задайте `FileLevel=1` и `FilePath=/var/log/gospot` | [5](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.ru.md#у-шлюза-нет-журнала) |
| Нет мастера или рефлектора в списке, пустые имена | Устарели справочники: `sudo systemctl start gospot-hostfiles.service` | 8 |
| Закончилось место | Старые журналы, журнал systemd, кэш apt | 9 |
| Изменение что-то сломало | Восстановить резервную копию, вернуть старое значение или откатить вручную | 11 |
| После калибровки узел не в эфире | Остался сеанс калибровки | 12 |

Важно: если запросы к плате не проходят, страница оператора держит последние данные и **ничего не сообщает**. Если цифры замерли, откройте `/kiosk` — там будет `Connection lost`.

## Где журналы

- Радиослужбы: `/var/log/gospot/<Имя>-<дата UTC>.log` (например, `MMDVM-…`, `DMRGateway-…`).
- Службы GoSpot: `journalctl -u gospot-panel -u gospot-wizard -u gospot-stage -u gospot-hostfiles -u gospot-watchdog`.
- Монитор сетевого статуса: `journalctl -u gospot-wizard | grep monitor:`.
- В браузере: **Live Logs**, `/manage/#logs` ([OPERATION.ru.md, раздел 9](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.ru.md#9-live-logs)).

## Как сообщить о проблеме

Соберите версии и журналы сценарием из раздела 13, уберите пароли, ключи и секреты Wi-Fi и откройте issue: <https://github.com/shaposhnikoff/gospot-radio/issues>. См. также [Планы](Roadmap-ru).
