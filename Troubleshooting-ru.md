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

1. Радиослужбы поставляются **выключенными**. Включите нужные: `systemctl enable --now`.
2. Панель не умеет запускать и останавливать службы — только перезапускает их после сохранения настройки.
3. Обработчик службы может «успешно» завершиться, ничего не запустив (следующий пункт).

## Проблемы

| Симптом | Вероятная причина и что делать | Раздел |
| --- | --- | --- |
| Юнит `active`, а демона нет; ячейка Network Status красная | В конфигурации остался заглушечный позывной Pi-Star `M1ABC` / `1234567`. Укажите позывной и DMR ID в Configuration → General Configuration и примените | 1 |
| `Trx` показывает `OFFLINE`, нет `FW`/`TCXO` | Неверный Radio/Modem Type, UART занят консолью, порт держит калибровка, не та прошивка | 2 |
| `DMR Net` жёлтый, мастер закрывает соединение | Неверный пароль Hotspot Security (это не пароль панели и не ключ API), повтор ID без разных ESSID, не тот мастер, старый справочник | 3 |
| Шлюз YSF/P25/NXDN/M17 молчит или нет его менеджера | Режим выключен в MMDVMHost, служба не включена, защита от заглушек, выключен `[Remote Commands]`, нет справочника | 4 |
| Не пускает в админку | Прочитайте или задайте заново `/etc/gospot/wizard/admin-password`, перезапустите `gospot-wizard` | 6 |
| Нет строк Last Heard | MMDVMHost не пишет в `/var/log/gospot`, не совпадает источник журнала, или просто не было вызовов после перезапуска / полуночи UTC | 7 |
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
