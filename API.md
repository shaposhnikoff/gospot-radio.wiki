**English** | [Русский](API-ru)

# HTTP API

Everything the dashboard shows comes from JSON the board serves, and the same JSON works from `curl`, scripts and monitoring. This page is a short guide; every route, its parameters, status codes and fields are in [docs/API.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/API.md).

| Listener | Address | Login | Use it for |
| --- | --- | --- | --- |
| Operator page | `http://<board>:8789/` | none, read-only (GET/HEAD only) | dashboard JSON, last heard, Hoseline talkgroups, `/health` |
| Admin (management) | `https://<board>:8788/manage/api/…` | HTTP Basic, user `gospot` | system health, monitor, logs, BrandMeister, every change |
| Status panel | `http://127.0.0.1:8787/` on the board | none | internal; the operator page proxies it |

The ports are `OPERATOR_PORT`, `MANAGEMENT_PORT` and `PANEL_PORT` in `/etc/gospot/gospot.conf`.

## Connecting

The admin port uses the board's own self-signed certificate. Copy it once and let `curl` check it; do not turn checking off with `-k`.

```sh
ssh gospot@gospot.local cat /etc/gospot/wizard/tls-cert.pem > gospot.pem
openssl x509 -in gospot.pem -noout -fingerprint -sha256     # compare with the board
read -rs GOSPOT_PASSWORD; export GOSPOT_PASSWORD             # the admin password, not on the command line
export GOSPOT=gospot.local
gs_op() { local p=$1; shift; curl -fsS "$@" "http://$GOSPOT:8789$p"; }
gs_admin() { local p=$1; shift; curl -fsS --cacert gospot.pem -u "gospot:$GOSPOT_PASSWORD" "$@" "https://$GOSPOT:8788$p"; }
```

A netrc file (`--netrc-file`) keeps the password out of `curl`'s arguments altogether ([§2](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/API.md#2-connecting-certificate-password-placeholders)).

## Recipes

```sh
# Mode states in one line
gs_op /api/dashboard | jq -r '[.Modes[]? | "\(.label)=\(.state)"] | join(" ")'

# Who is on the air now
gs_op /api/dashboard | jq -r '.TRX.label as $t | [.Heard[] | select(.live)] |
  if length == 0 then $t else .[] | "\($t): \(.callsign) \(.name) -> \(.target) \(.targetName) (\(.source))" end'

# The last 10 callsigns (the classic Pi-Star API)
gs_op '/api/last_heard.php?num_transmissions=10' | jq -r '.[] | [.time_utc, .callsign, .target, .src] | @tsv'

# CPU temperature and load
gs_admin /manage/api/system | jq -r '"CPU \(.cpuTempC // "n/a") °C, load \(.loadAverage // [] | map(tostring) | join(" "))"'

# Modes the network monitor reports down
gs_admin /manage/api/monitor | jq -r '.modes[]? | select(.down) | "\(.mode) down since \(.since): \(.process)"'

# The last 64 KB of a service log (ids: gs_admin /manage/api/livelog/sources)
gs_admin '/manage/api/livelog?source=dmrgateway' | jq -j .data

# Current BrandMeister subscriptions
gs_admin /manage/api/bm/profile | jq -r '(.static[] | "static  TS\(.slot) TG\(.talkgroup)"), (.dynamic[] | "dynamic TS\(.slot) TG\(.talkgroup)")'
```

With `METRICS_ENABLE=1` in `/etc/gospot/gospot.conf` the status panel also serves Prometheus metrics on port 8787 (off by default, no password):

```sh
# Network Status cells that are not green, and modes the monitor reports down
curl -fsS http://$GOSPOT:8787/metrics | grep -E '^gospot_(network_state|monitor_down)\{' | grep -v ' 0$'
```

`gospot_network_state` is 0 off, 1 ok, 2 amber, 3 red. Prometheus and Grafana set-up: [OPERATION.md §15](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md#15-metrics-prometheus-and-grafana).

More, with sample output and a follow loop for logs: [§9 Recipes](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/API.md#9-recipes).

## Changing things

Every `POST` on the admin port changes the board (configuration, restarts, reboot, firmware, BrandMeister). Writes need a CSRF token: the cookie `__Host-gospot-csrf` from any admin `GET` that returns `csrf`, the same value in the `X-GoSpot-CSRF` header, and `Origin: https://<board>:8788`. How to do it with `curl`, and which routes are safe to script: [§4 Writes](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/API.md#4-writes-the-csrf-token) and [§8](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/API.md#8-management-changing-the-board).

## What is stable

`/api/dashboard`, `/api/last_heard.php`, `/api/hoseline/groups`, `/health` and the read routes `/manage/api/system`, `/manage/api/monitor`, `/manage/api/livelog*`, `/manage/api/bm/profile`, `/manage/api/bm/talkgroup` (and `/metrics` when enabled) are public: they change only with a note in the reference. The rest follows the admin page and can change with it ([§10](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/API.md#10-stability)).
