[English](API) | **Русский**

# HTTP API

Всё, что показывает панель, берётся из JSON, который отдаёт плата, и этот же JSON годится для `curl`, скриптов и мониторинга. Здесь — короткий обзор; все пути, параметры, коды ответов и поля — в [docs/API.ru.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/API.ru.md).

| Слушатель | Адрес | Вход | Для чего |
| --- | --- | --- | --- |
| Страница оператора | `http://<board>:8789/` | нет, только чтение (только GET/HEAD) | JSON панели, последние вызовы, группы Hoseline, `/health` |
| Админка (управление) | `https://<board>:8788/manage/api/…` | HTTP Basic, пользователь `gospot` | состояние платы, монитор, журналы, BrandMeister, любые изменения |
| Панель состояния | `http://127.0.0.1:8787/` на плате | нет | внутренняя; страница оператора её проксирует |

Порты — `OPERATOR_PORT`, `MANAGEMENT_PORT` и `PANEL_PORT` в `/etc/gospot/gospot.conf`.

## Подключение

Порт админки использует собственный самоподписанный сертификат платы. Скопируйте его один раз и дайте `curl` проверять по нему; не отключайте проверку через `-k`.

```sh
ssh gospot@gospot.local cat /etc/gospot/wizard/tls-cert.pem > gospot.pem
openssl x509 -in gospot.pem -noout -fingerprint -sha256     # сравните с платой
read -rs GOSPOT_PASSWORD; export GOSPOT_PASSWORD             # пароль админки, не в командной строке
export GOSPOT=gospot.local
gs_op() { local p=$1; shift; curl -fsS "$@" "http://$GOSPOT:8789$p"; }
gs_admin() { local p=$1; shift; curl -fsS --cacert gospot.pem -u "gospot:$GOSPOT_PASSWORD" "$@" "https://$GOSPOT:8788$p"; }
```

Файл netrc (`--netrc-file`) вообще убирает пароль из аргументов `curl` ([§2](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/API.ru.md#2-подключение-сертификат-пароль-обозначения)).

## Рецепты

```sh
# Состояние режимов одной строкой
gs_op /api/dashboard | jq -r '[.Modes[]? | "\(.label)=\(.state)"] | join(" ")'

# Кто сейчас в эфире
gs_op /api/dashboard | jq -r '.TRX.label as $t | [.Heard[] | select(.live)] |
  if length == 0 then $t else .[] | "\($t): \(.callsign) \(.name) -> \(.target) \(.targetName) (\(.source))" end'

# Последние 10 позывных (классический API Pi-Star)
gs_op '/api/last_heard.php?num_transmissions=10' | jq -r '.[] | [.time_utc, .callsign, .target, .src] | @tsv'

# Температура и загрузка CPU
gs_admin /manage/api/system | jq -r '"CPU \(.cpuTempC // "n/a") °C, load \(.loadAverage // [] | map(tostring) | join(" "))"'

# Режимы, которые монитор сетей считает упавшими
gs_admin /manage/api/monitor | jq -r '.modes[]? | select(.down) | "\(.mode) down since \(.since): \(.process)"'

# Последние 64 КБ журнала службы (id: gs_admin /manage/api/livelog/sources)
gs_admin '/manage/api/livelog?source=dmrgateway' | jq -j .data

# Текущие подписки BrandMeister
gs_admin /manage/api/bm/profile | jq -r '(.static[] | "static  TS\(.slot) TG\(.talkgroup)"), (.dynamic[] | "dynamic TS\(.slot) TG\(.talkgroup)")'
```

При `METRICS_ENABLE=1` в `/etc/gospot/gospot.conf` панель состояния отдаёт ещё и метрики Prometheus на порту 8787 (по умолчанию выключено, пароля нет):

```sh
# Ячейки Network Status не зелёного цвета и режимы, которые монитор считает упавшими
curl -fsS http://$GOSPOT:8787/metrics | grep -E '^gospot_(network_state|monitor_down)\{' | grep -v ' 0$'
```

`gospot_network_state`: 0 выкл, 1 норма, 2 жёлтый, 3 красный. Настройка Prometheus и Grafana: [OPERATION.ru.md §15](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.ru.md#15-метрики-prometheus-и-grafana).

Ещё рецепты, с примерами вывода и циклом слежения за журналом: [§9 Рецепты](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/API.ru.md#9-рецепты).

## Изменения на плате

Каждый `POST` на порту админки меняет плату (конфигурация, перезапуски, перезагрузка, прошивка, BrandMeister). Для записи нужен CSRF-токен: cookie `__Host-gospot-csrf` из любого `GET` админки, который возвращает `csrf`, то же значение в заголовке `X-GoSpot-CSRF` и `Origin: https://<board>:8788`. Как это сделать в `curl` и какие пути можно спокойно использовать в скриптах: [§4 Запись](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/API.ru.md#4-запись-csrf-токен) и [§8](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/API.ru.md#8-управление-изменения-на-плате).

## Что стабильно

`/api/dashboard`, `/api/last_heard.php`, `/api/hoseline/groups`, `/health` и пути чтения `/manage/api/system`, `/manage/api/monitor`, `/manage/api/livelog*`, `/manage/api/bm/profile`, `/manage/api/bm/talkgroup` (и `/metrics`, если включён) — публичные: меняются только с записью в справочнике. Остальное следует странице админки и может меняться вместе с ней ([§10](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/API.ru.md#10-стабильность)).
