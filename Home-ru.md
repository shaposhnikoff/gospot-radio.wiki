[English](Home) | **Русский**

# Вики GoSpot

GoSpot — хотспот цифровой голосовой связи на Raspberry Pi: панель с бэкендом на Go и интерфейсом на Svelte (без PHP), пакеты Debian `gospot` (панель) и `gospot-radio` (радиобинарники) и образ Raspberry Pi OS. Файлы на диске лежат в раскладке Pi-Star, поэтому готовая настройка радиочасти продолжает работать. GoSpot — независимый проект, с Pi-Star не связан и им не поддерживается.

![Панель оператора](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/dashboard.png?raw=true)

Здесь — краткое руководство. Основная документация лежит в репозитории, ссылки на неё есть на каждой странице.

## Почему быстро

- Один нативный бинарник на Go отдаёт страницу оператора, админку и API данных. Ни PHP, ни nginx, ни PHP-FPM.
- Страница на Svelte раз в секунду запрашивает один JSON и обновляется на месте, без перезагрузки.
- Сервер пересобирает этот JSON не чаще раза в 500 мс, сколько бы браузеров ни было открыто; Last Heard берётся из одного следящего чтения журнала, а не из разбора журнала на каждый запрос.
- `/kiosk` превращает телевизор рядом с хотспотом в табло вызовов.

## Скриншоты

| Телефон, 390 px | Табло /kiosk |
| --- | --- |
| ![Телефон, 390 px](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/dashboard-mobile.png?raw=true) | ![Табло /kiosk](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/kiosk.png?raw=true) |

| Админка | Configuration |
| --- | --- |
| ![Админка](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/admin.png?raw=true) | ![Configuration](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/configuration.png?raw=true) |

| Live Logs | BrandMeister Hoseline |
| --- | --- |
| ![Live Logs](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/live-logs.png?raw=true) | ![BrandMeister Hoseline](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/hoseline.png?raw=true) |

| Expert | Backup/Restore |
| --- | --- |
| ![Expert](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/expert.png?raw=true) | ![Backup/Restore](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/screenshots/backup-restore.png?raw=true) |

Подробнее — [Работа с панелью](Using-the-dashboard-ru).

## Страницы

- [Установка](Installation-ru) — образ, пакеты, apt-репозиторий
- [Железо и ОС](Hardware-and-OS-support-ru)
- [Работа с панелью](Using-the-dashboard-ru) — короткий обзор
- [Неполадки](Troubleshooting-ru) — частые проблемы
- [HTTP API](API-ru) — API и рецепты curl + jq
- [Метрики](Metrics-ru) — Prometheus и Grafana (по желанию)
- [Вопросы и ответы](FAQ-ru)
- [Планы](Roadmap-ru) — открытые задачи

## Документация в репозитории

| Документ | Русский | English |
| --- | --- | --- |
| Обзор | [README.ru.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/README.ru.md) | [README.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/README.md) |
| Установка | [INSTALL.ru.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/INSTALL.ru.md) | [INSTALL.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/INSTALL.md) |
| Руководство оператора | [OPERATION.ru.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.ru.md) | [OPERATION.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/OPERATION.md) |
| Неполадки | [TROUBLESHOOTING.ru.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.ru.md) | [TROUBLESHOOTING.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.md) |
| Архитектура | [ARCHITECTURE.ru.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/ARCHITECTURE.ru.md) | [ARCHITECTURE.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/ARCHITECTURE.md) |
| Сборка | [BUILD.ru.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/BUILD.ru.md) | [BUILD.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/BUILD.md) |

## Ссылки

- Релизы: <https://github.com/shaposhnikoff/gospot-radio/releases>
- Подписанный apt-репозиторий: <https://shaposhnikoff.github.io/gospot-repo/> ([gospot-repo](https://github.com/shaposhnikoff/gospot-repo))
- Справочники из первоисточников: [gospot-hostfiles](https://github.com/shaposhnikoff/gospot-hostfiles)
- Issues: <https://github.com/shaposhnikoff/gospot-radio/issues> · Обсуждения: <https://github.com/shaposhnikoff/gospot-radio/discussions>
