**English** | [Русский](Metrics-ru)

# Metrics

GoSpot can publish its state for Prometheus and Grafana: board health, the Modes and Network Status cells of the dashboard, the network status monitor, call counts and durations, and the radio units. The endpoint is `GET /metrics` in the Prometheus text format on the status panel, read-only and without secrets (no passwords, keys, addresses or heard callsigns). Full details: [docs/OPERATION.md, section 15](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#15-metrics-prometheus-and-grafana).

## Turning them on

Metrics are **off by default**: with `METRICS_ENABLE=0` there is no `/metrics` at all (`404`) and nothing is collected.

```sh
sudo sed -i 's/^METRICS_ENABLE=.*/METRICS_ENABLE=1/' /etc/gospot/gospot.conf
sudo systemctl restart gospot-panel
curl -s http://127.0.0.1:8787/metrics | head
```

`METRICS_LISTEN=panel` (the default) serves them on the status panel port, `http://<PANEL_LISTEN_ADDRESS>:8787/metrics`. The panel listens on the **loopback only** (`PANEL_LISTEN_ADDRESS=127.0.0.1`, also after an upgrade from an older release), so by default only the board itself can scrape. For a Prometheus on another machine choose one:

```sh
# Only /metrics on the network (port 9101), the panel stays on the loopback:
sudo sed -i 's/^METRICS_LISTEN=.*/METRICS_LISTEN=0.0.0.0:9101/' /etc/gospot/gospot.conf
# or the whole status panel, /metrics included, on 8787 (also opens /api/dashboard and /api/status without a login):
sudo sed -i 's/^PANEL_LISTEN_ADDRESS=.*/PANEL_LISTEN_ADDRESS=0.0.0.0/' /etc/gospot/gospot.conf
sudo systemctl restart gospot-panel
```

A separate `METRICS_LISTEN` (`0.0.0.0:9101`, `:9101` or `127.0.0.1:9101`) serves only `/metrics`, and the panel port then answers `404` for it. The operator port (8789) never serves `/metrics`. There is no password, so scrape from a network you trust.

## Prometheus

```yaml
scrape_configs:
  - job_name: gospot
    scrape_interval: 15s
    static_configs:
      - targets: ['192.168.1.50:9101']   # your board: METRICS_LISTEN, or 8787 with PANEL_LISTEN_ADDRESS opened
```

## The metrics

| Metric | Meaning |
| --- | --- |
| `gospot_info{version,hostname,controller}` | Always 1; the labels carry the information |
| `gospot_heard_ready` | 1 when the radio logs are readable |
| `gospot_cpu_temperature_celsius` | CPU temperature |
| `gospot_load1`, `gospot_load5`, `gospot_load15` | Load averages |
| `gospot_memory_total_bytes`, `gospot_memory_available_bytes` | Memory |
| `gospot_root_disk_total_bytes`, `gospot_root_disk_available_bytes` | Root file system |
| `gospot_uptime_seconds` | Time since boot |
| `gospot_mode_enabled{mode}` | 1 when the mode is on in MMDVMHost |
| `gospot_network_state{mode}` | Network Status cell: 0 off, 1 ok, 2 amber, 3 red |
| `gospot_monitor_active` | 1 when the network status monitor runs |
| `gospot_monitor_down{mode}` | 1 when the monitor reports the mode down |
| `gospot_monitor_restarts{mode}` | Monitor restarts within `MONITOR_RESTART_WINDOW` (a gauge, not a counter) |
| `gospot_calls_total{mode,source}` | Finished calls since `gospot-panel` started, `source` RF or Net |
| `gospot_call_duration_seconds{mode,source}` | Histogram of call durations |
| `gospot_call_last_ber_percent{mode,source}` | BER of the last call |
| `gospot_call_last_loss_percent{mode}` | Packet loss of the last network call |
| `gospot_call_last_rssi_dbm{mode}` | RSSI of the last RF call |
| `gospot_call_last_timestamp_seconds{mode,source}` | When the last call started |
| `gospot_unit_active{unit}` | 1 when the radio unit is active |
| `gospot_unit_restarts_total{unit}` | systemd `NRestarts` of the radio unit |

## PromQL examples

```promql
# A mode is down: Network Status amber or red, or the monitor says so
gospot_network_state >= 2
gospot_monitor_down == 1

# Restarts in the last hour: by systemd, and the most by the monitor
increase(gospot_unit_restarts_total[1h]) > 0
max_over_time(gospot_monitor_restarts[1h])

# Temperature: now, and the peak over the last day
gospot_cpu_temperature_celsius
max_over_time(gospot_cpu_temperature_celsius[1d])

# Calls per mode in the last hour
sum by (mode) (increase(gospot_calls_total[1h]))
```

## Grafana dashboard

Download [docs/grafana/gospot.json](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/grafana/gospot.json), then in Grafana open **Dashboards → New → Import**, upload the file and choose your Prometheus data source. It shows temperature, load, memory, disk and uptime, Network Status as a coloured timeline, calls and call durations by mode, last BER, RSSI and loss, restarts and the radio units. The **Board** selector picks boards by their `instance` label.

More: [docs/OPERATION.md §15](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#15-metrics-prometheus-and-grafana) (operation) · [docs/ARCHITECTURE.md §3.1](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/ARCHITECTURE.md#31-the-status-listener-8787) (how they are collected).
