[English](Changelog) | **Русский**

# Журнал изменений

Что изменилось в каждой версии GoSpot, коротко. Полный список со всеми issues — [CHANGELOG.ru.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/CHANGELOG.ru.md) в репозитории; у каждого релиза своё описание на английском и русском.

- С **0.12.1** каждая версия — релиз `v<major>.<minor>.<patch>` с обоими пакетами `.deb` и `SHA256SUMS`, и она попадает в apt-репозиторий (`bookworm` и `trixie`).
- С **0.12.3** к каждому релизу приложен и образ Raspberry Pi OS Trixie armhf, собранный из его пакетов.
- Версии с 0.3.0 по 0.12.0 были пре-релизами CI `deb-<запуск>-<коммит>`.
- Новейшая: <https://github.com/shaposhnikoff/gospot-radio/releases/latest>. На вашей плате: `gospot version`.

## Не выпущено (main)

- **Сначала Radio/Modem Type**: Configuration отклоняет Apply, после которого режим остался бы включён без типа модема, а первый рабочий Apply включает `mmdvmhost.service` и `gospot-watchdog.service` ([#30](https://github.com/shaposhnikoff/gospot-radio/issues/30)).
- **Отказ MMDVMHost виден**: он работает в юните на переднем плане, поэтому сбой при запуске — юнит `failed` с причиной, перезапуск каждые 5 с; монитор и `gospot doctor` показывают последнюю строку ошибки ([#30](https://github.com/shaposhnikoff/gospot-radio/issues/30)).
- **Модем не выбран**: жёлтая полоса в Configuration и на главной странице админки, строка Radio/Modem Type подсвечена ([#31](https://github.com/shaposhnikoff/gospot-radio/issues/31)).

## Версии

| Версия | Дата | Что изменилось |
| --- | --- | --- |
| [0.12.7](https://github.com/shaposhnikoff/gospot-radio/releases/tag/v0.12.7) | 2026-11-28 | Маркер контроллера на новой установке, поэтому Configuration показывает переключатели режимов ([#28](https://github.com/shaposhnikoff/gospot-radio/issues/28)); справочники через минуту после загрузки ([#27](https://github.com/shaposhnikoff/gospot-radio/issues/27)); Controller Mode показывает Duplex при `Duplex=1` ([#24](https://github.com/shaposhnikoff/gospot-radio/issues/24)); сторож перезапускает только юниты, которым положено работать ([#29](https://github.com/shaposhnikoff/gospot-radio/issues/29)); радиопрограммы собраны из закреплённых исходников апстрима (REPO-01) |
| [0.12.6](https://github.com/shaposhnikoff/gospot-radio/releases/tag/v0.12.6) | 2026-11-28 | Новая страница Profiles: карточка ON AIR, полоса несохранённых изменений, карточки с закреплением, быстрые клавиши 1-9, диалог переключения, импорт перетаскиванием |
| [0.12.5](https://github.com/shaposhnikoff/gospot-radio/releases/tag/v0.12.5) | 2026-11-28 | Радиопрограммы снова пишут журналы в файлы; `gospot doctor` и Live Logs сообщают, если программа журнала не пишет ([#26](https://github.com/shaposhnikoff/gospot-radio/issues/26)) |
| [0.12.4](https://github.com/shaposhnikoff/gospot-radio/releases/tag/v0.12.4) | 2026-11-28 | Profiles: кнопка Activate, вид на телефоне; образ ОС собирается в CI для каждого релиза |
| [0.12.3](https://github.com/shaposhnikoff/gospot-radio/releases/tag/v0.12.3) | 2026-11-28 | Форматы вызовов YSF (и других режимов) в списках услышанных ([#25](https://github.com/shaposhnikoff/gospot-radio/issues/25)); первый релиз с образом |
| [0.12.2](https://github.com/shaposhnikoff/gospot-radio/releases/tag/v0.12.2) | 2026-11-28 | Controller Mode решает Duplex на дуплексных платах; релизы `v<версия>` со сгенерированным описанием; лицензия и файлы сообщества |
| [0.12.1](https://github.com/shaposhnikoff/gospot-radio/releases/tag/v0.12.1) | 2026-11-28 | Состояние мастера DMR при прямом подключении; сообщения CLI целиком; первый релиз версии |
| 0.12.0 | 2026-11-28 | Командная строка `gospot`, CLI-01 ([#3](https://github.com/shaposhnikoff/gospot-radio/issues/3)) |
| 0.11.0 | 2026-11-28 | Панель состояния только на loopback ([#17](https://github.com/shaposhnikoff/gospot-radio/issues/17)), загрузка журнала модема ([#18](https://github.com/shaposhnikoff/gospot-radio/issues/18)), убраны остатки ([#19](https://github.com/shaposhnikoff/gospot-radio/issues/19)), `gospot-radio` для Trixie |
| 0.10.0 | 2026-11-28 | apt-репозиторий на каждой плате, APT-01 ([#6](https://github.com/shaposhnikoff/gospot-radio/issues/6)) |
| 0.9.0 | 2026-11-28 | Профили конфигурации, PROF-01 ([#8](https://github.com/shaposhnikoff/gospot-radio/issues/8)) |
| 0.8.0 | 2026-11-28 | Метрики Prometheus по желанию, MET-01 ([#15](https://github.com/shaposhnikoff/gospot-radio/issues/15)); справочник HTTP API, API-01 ([#16](https://github.com/shaposhnikoff/gospot-radio/issues/16)) |
| 0.7.0 | 2026-11-28 | Страница BrandMeister, BM-01 ([#5](https://github.com/shaposhnikoff/gospot-radio/issues/5)) |
| 0.6.0, 0.6.1 | 2026-11-28 | systemd сам запускает каждый радиодемон, SVC-01 ([#11](https://github.com/shaposhnikoff/gospot-radio/issues/11)) |
| 0.5.0 | 2026-11-28 | Раздел режима появляется сразу после включения, CFG-01 ([#4](https://github.com/shaposhnikoff/gospot-radio/issues/4)); выбор журнала в Live Logs, LOG-01 ([#7](https://github.com/shaposhnikoff/gospot-radio/issues/7)) |
| 0.4.0 | 2026-11-28 | Монитор состояния сети, MON-01 ([#9](https://github.com/shaposhnikoff/gospot-radio/issues/9)) |
| 0.3.1 – 0.3.4 | 2026-11-27 | Оба пакета выпускаются вместе, загрузчик справочников GoSpot, Hoseline со всеми группами BrandMeister |
| 0.3.0 | 2026-11-27 | Первая линия GoSpot: дашборд на Go и Svelte без PHP, пакеты `gospot` и `gospot-radio`, образ Trixie |
