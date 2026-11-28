[English](Roadmap) | **Русский**

# Планы

Планы — это открытые [issues](https://github.com/shaposhnikoff/gospot-radio/issues). В каждом есть ссылка на подробное описание с критериями приёмки в [docs/BACKLOG.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/BACKLOG.md).

## Открытые задачи

| Issue | Что |
| --- | --- |
| [#34](https://github.com/shaposhnikoff/gospot-radio/issues/34) WIZ-01 | Мастер быстрой настройки для первого запуска и новых профилей: станция, модем (с проверкой модема), частота, режимы, пароль, затем один Apply |
| [#33](https://github.com/shaposhnikoff/gospot-radio/issues/33) | Apply в Configuration: показывать ход и результат вместо слепой перезагрузки страницы (в работе) |
| [#32](https://github.com/shaposhnikoff/gospot-radio/issues/32) | DMR Configuration: поле Hotspot Security появляется только после Apply (в работе) |
| [#23](https://github.com/shaposhnikoff/gospot-radio/issues/23) MMDVM-01 | Конфигурация MMDVMHost против нынешнего поколения апстрима (журнал в MQTT, только через DMRGateway, без `[Info]`/M17): сравнение, тест шаблона, план перехода, затем решение владельца |
| [#20](https://github.com/shaposhnikoff/gospot-radio/issues/20) NET-01 | По умолчанию выключать IPv6 на платах, с переключателем для включения |
| [#21](https://github.com/shaposhnikoff/gospot-radio/issues/21) SEC-01 | INI радиочасти с паролем Hotspot Security читаются только root и радиослужбами |
| [#22](https://github.com/shaposhnikoff/gospot-radio/issues/22) BAK-01 | Полная резервная копия: Wi-Fi из NetworkManager, `gospot.conf`, профили, секреты по желанию |
| [#1](https://github.com/shaposhnikoff/gospot-radio/issues/1) HOST-01 | Собственный загрузчик справочников: контрольные суммы, `If-Modified-Since`, атомарная запись, только первоисточники (зеркало и его клиент уже заменили классический скрипт) |
| [#10](https://github.com/shaposhnikoff/gospot-radio/issues/10) VOICE-01 | Передача голоса из веб-интерфейса в BrandMeister: исследовано, **отложено** |

Также в планах (README): пакеты и образ для arm64.

## Сделано

Что вошло в каждую версию, со ссылками на релизы, — [Журнал изменений](Changelog-ru).

- **После 0.12.7, в `main`:** [#30](https://github.com/shaposhnikoff/gospot-radio/issues/30) новой плате нужен Radio/Modem Type до режимов, первый Apply включает MMDVMHost, отказы MMDVMHost видны · [#31](https://github.com/shaposhnikoff/gospot-radio/issues/31) подсветка «модем не выбран».
- **0.12.2 – 0.12.7:** [#24](https://github.com/shaposhnikoff/gospot-radio/issues/24) Duplex в Controller Mode · [#25](https://github.com/shaposhnikoff/gospot-radio/issues/25) вызовы YSF в Last Heard · [#26](https://github.com/shaposhnikoff/gospot-radio/issues/26) радиопрограммы снова пишут журналы · [#27](https://github.com/shaposhnikoff/gospot-radio/issues/27) справочники после первой загрузки · [#28](https://github.com/shaposhnikoff/gospot-radio/issues/28) маркер контроллера на свежем образе · [#29](https://github.com/shaposhnikoff/gospot-radio/issues/29) сторож и install-release · [#2](https://github.com/shaposhnikoff/gospot-radio/issues/2) REPO-01 — радиопрограммы из закреплённых исходников · новая страница Profiles · образ ОС из CI для каждого релиза.
- **0.4.0 – 0.12.1:** [#9](https://github.com/shaposhnikoff/gospot-radio/issues/9) MON-01 · [#4](https://github.com/shaposhnikoff/gospot-radio/issues/4) CFG-01 · [#7](https://github.com/shaposhnikoff/gospot-radio/issues/7) LOG-01 · [#11](https://github.com/shaposhnikoff/gospot-radio/issues/11) SVC-01 · [#5](https://github.com/shaposhnikoff/gospot-radio/issues/5) BM-01 · [#15](https://github.com/shaposhnikoff/gospot-radio/issues/15) MET-01 · [#16](https://github.com/shaposhnikoff/gospot-radio/issues/16) API-01 · [#8](https://github.com/shaposhnikoff/gospot-radio/issues/8) PROF-01 · [#6](https://github.com/shaposhnikoff/gospot-radio/issues/6) APT-01 · [#17](https://github.com/shaposhnikoff/gospot-radio/issues/17) [#18](https://github.com/shaposhnikoff/gospot-radio/issues/18) [#19](https://github.com/shaposhnikoff/gospot-radio/issues/19) · [#3](https://github.com/shaposhnikoff/gospot-radio/issues/3) CLI-01.

Часть этих issues может оставаться открытой на GitHub, пока их не проверят и не закроют там; этот список следует тому, что влито.

## Как сообщить о проблеме

Откройте issue и приложите:

- версии: `dpkg-query -W 'gospot*'`, `cat /etc/gospot-release`, `cat /etc/os-release`, модель платы;
- что делали, что ждали, что получили, точный текст сообщения и **время по UTC**;
- журнал из **Live Logs** (выберите службу и день, *Download the log*); похожие на секреты значения заменены на `<hidden>`, но перед публикацией файл всё равно прочитайте;
- при необходимости — вывод сценария из раздела 13 [TROUBLESHOOTING.ru.md](https://github.com/shaposhnikoff/gospot-radio/blob/main/docs/TROUBLESHOOTING.ru.md).

Перед публикацией уберите пароли, ключи API, ключи Wi-Fi и пароль админки.

## Где обсуждать

[Обсуждения](https://github.com/shaposhnikoff/gospot-radio/discussions): Q&A — вопросы, Ideas — предложения. Ошибки — в issues.
