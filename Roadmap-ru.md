[English](Roadmap) | **Русский**

# Планы

Планы — это открытые [issues](https://github.com/shaposhnikoff/gospot-radio/issues). В каждом есть ссылка на подробное описание с критериями приёмки в [docs/BACKLOG.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/BACKLOG.md).

## Открытые задачи

| Issue | Что |
| --- | --- |
| [#11](https://github.com/shaposhnikoff/gospot-radio/issues/11) SVC-01 (критично) | Все радиослужбы — настоящие юниты systemd, без shell-обработчиков Pi-Star |
| [#1](https://github.com/shaposhnikoff/gospot-radio/issues/1) HOST-01 | Свой загрузчик справочников из первоисточников |
| [#2](https://github.com/shaposhnikoff/gospot-radio/issues/2) REPO-01 | Сборка радиобинарников из исходников g4klx |
| [#3](https://github.com/shaposhnikoff/gospot-radio/issues/3) CLI-01 | Командная строка `gospot` с теми же действиями, что и веб |
| [#5](https://github.com/shaposhnikoff/gospot-radio/issues/5) BM-01 | Управление подписками на группы BrandMeister |
| [#6](https://github.com/shaposhnikoff/gospot-radio/issues/6) APT-01 | Подписанный apt-репозиторий в gospot-repo |
| [#8](https://github.com/shaposhnikoff/gospot-radio/issues/8) PROF-01 | Профили настроек, как в openSPOT |
| [#10](https://github.com/shaposhnikoff/gospot-radio/issues/10) VOICE-01 | Исследование: передача голоса из веб-интерфейса в BrandMeister |

Также в планах (README): пакеты и образ для arm64.

## Сделано в 0.5.0

[#9](https://github.com/shaposhnikoff/gospot-radio/issues/9) MON-01 — монитор сетевого статуса · [#4](https://github.com/shaposhnikoff/gospot-radio/issues/4) CFG-01 — переключатели режимов в Configuration · [#7](https://github.com/shaposhnikoff/gospot-radio/issues/7) LOG-01 — выбор источника в Live Logs.

## Как сообщить о проблеме

Откройте issue и приложите:

- версии: `dpkg-query -W 'gospot*'`, `cat /etc/gospot-release`, `cat /etc/os-release`, модель платы;
- что делали, что ждали, что получили, точный текст сообщения и **время по UTC**;
- журнал из **Live Logs** (выберите службу и день, *Download the log*); похожие на секреты значения заменены на `<hidden>`, но перед публикацией файл всё равно прочитайте;
- при необходимости — вывод сценария из раздела 13 [TROUBLESHOOTING.ru.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.ru.md).

Перед публикацией уберите пароли, ключи API, ключи Wi-Fi и пароль админки.

## Где обсуждать

[Обсуждения](https://github.com/shaposhnikoff/gospot-radio/discussions): Q&A — вопросы, Ideas — предложения. Ошибки — в issues.
