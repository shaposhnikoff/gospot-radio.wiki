[English](Metrics) | **Русский**

# Метрики

GoSpot умеет отдавать своё состояние в Prometheus и Grafana: здоровье платы, ячейки Modes и Network Status дашборда, монитор сетевого статуса, число и длительность вызовов, радиоюниты. Эндпоинт — `GET /metrics` в текстовом формате Prometheus на панели состояния, только чтение и без секретов (ни паролей, ни ключей, ни адресов, ни услышанных позывных). Подробно: [docs/OPERATION.ru.md, раздел 15](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.ru.md#15-метрики-prometheus-и-grafana).

## Как включить

**По умолчанию метрики выключены**: при `METRICS_ENABLE=0` эндпоинта `/metrics` нет вообще (`404`) и ничего не собирается.

```sh
sudo sed -i 's/^METRICS_ENABLE=.*/METRICS_ENABLE=1/' /etc/gospot/gospot.conf
sudo systemctl restart gospot-panel
curl -s http://127.0.0.1:8787/metrics | head
```

`METRICS_LISTEN=panel` (по умолчанию) отдаёт их на порту панели состояния, `http://<PANEL_LISTEN_ADDRESS>:8787/metrics`. Панель слушает **только loopback** (`PANEL_LISTEN_ADDRESS=127.0.0.1`, в том числе после обновления со старого релиза), поэтому по умолчанию опрашивать может только сама плата. Для Prometheus на другой машине выберите одно:

```sh
# Только /metrics в сеть (порт 9101), панель остаётся на loopback:
sudo sed -i 's/^METRICS_LISTEN=.*/METRICS_LISTEN=0.0.0.0:9101/' /etc/gospot/gospot.conf
# или вся панель состояния вместе с /metrics на 8787 (открывает и /api/dashboard и /api/status без входа):
sudo sed -i 's/^PANEL_LISTEN_ADDRESS=.*/PANEL_LISTEN_ADDRESS=0.0.0.0/' /etc/gospot/gospot.conf
sudo systemctl restart gospot-panel
```

Отдельный `METRICS_LISTEN` (`0.0.0.0:9101`, `:9101` или `127.0.0.1:9101`) отдаёт только `/metrics`, а порт панели на него отвечает `404`. Порт оператора (8789) `/metrics` не отдаёт никогда. Пароля нет, поэтому опрашивайте из доверенной сети.

## Prometheus

```yaml
scrape_configs:
  - job_name: gospot
    scrape_interval: 15s
    static_configs:
      - targets: ['192.168.1.50:9101']   # ваша плата: METRICS_LISTEN или 8787 при открытом PANEL_LISTEN_ADDRESS
```

## Метрики

| Метрика | Значение |
| --- | --- |
| `gospot_info{version,hostname,controller}` | Всегда 1; сведения — в метках |
| `gospot_heard_ready` | 1, когда журналы радио читаются |
| `gospot_cpu_temperature_celsius` | Температура процессора |
| `gospot_load1`, `gospot_load5`, `gospot_load15` | Средняя загрузка |
| `gospot_memory_total_bytes`, `gospot_memory_available_bytes` | Память |
| `gospot_root_disk_total_bytes`, `gospot_root_disk_available_bytes` | Корневая ФС |
| `gospot_uptime_seconds` | Время с загрузки |
| `gospot_mode_enabled{mode}` | 1, если режим включён в MMDVMHost |
| `gospot_network_state{mode}` | Ячейка Network Status: 0 выкл., 1 норма, 2 жёлтая, 3 красная |
| `gospot_monitor_active` | 1, когда монитор сетевого статуса работает |
| `gospot_monitor_down{mode}` | 1, когда монитор считает режим упавшим |
| `gospot_monitor_restarts{mode}` | Перезапуски монитором за `MONITOR_RESTART_WINDOW` (gauge, не счётчик) |
| `gospot_calls_total{mode,source}` | Завершённые вызовы с запуска `gospot-panel`, `source` — RF или Net |
| `gospot_call_duration_seconds{mode,source}` | Гистограмма длительности вызовов |
| `gospot_call_last_ber_percent{mode,source}` | BER последнего вызова |
| `gospot_call_last_loss_percent{mode}` | Потери пакетов последнего сетевого вызова |
| `gospot_call_last_rssi_dbm{mode}` | RSSI последнего вызова по RF |
| `gospot_call_last_timestamp_seconds{mode,source}` | Когда начался последний вызов |
| `gospot_unit_active{unit}` | 1, если радиоюнит активен |
| `gospot_unit_restarts_total{unit}` | `NRestarts` systemd для радиоюнита |

## Примеры PromQL

```promql
# Режим упал: Network Status жёлтый или красный, либо так считает монитор
gospot_network_state >= 2
gospot_monitor_down == 1

# Перезапуски за последний час: systemd и наибольшее число у монитора
increase(gospot_unit_restarts_total[1h]) > 0
max_over_time(gospot_monitor_restarts[1h])

# Температура: сейчас и пик за сутки
gospot_cpu_temperature_celsius
max_over_time(gospot_cpu_temperature_celsius[1d])

# Вызовы по режимам за последний час
sum by (mode) (increase(gospot_calls_total[1h]))
```

## Панель Grafana

Скачайте [docs/grafana/gospot.json](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/grafana/gospot.json), затем в Grafana откройте **Dashboards → New → Import**, загрузите файл и выберите источник данных Prometheus. На панели — температура, загрузка, память, диск и время работы, Network Status цветной шкалой, вызовы и их длительность по режимам, последние BER, RSSI и потери, перезапуски и радиоюниты. Переключатель **Board** выбирает платы по метке `instance`.

Подробнее: [docs/OPERATION.ru.md §15](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.ru.md#15-метрики-prometheus-и-grafana) (эксплуатация) · [docs/ARCHITECTURE.ru.md §3.1](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/ARCHITECTURE.ru.md#31-слушатель-состояния-8787) (как они собираются).
