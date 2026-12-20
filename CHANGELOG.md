# Changelog

## [v0.9.1-83676d3f] - 2026-12-20

RU
- Обновление клиента: время публикации релизов в списке версий и заголовке Changelog теперь переводится из UTC в локальный часовой пояс ОС.
- Экран входа: скрыты устаревшие кнопки Cinematics, Credits и Terms of Use (можно вернуть через /console cleanLoginUi 0); кнопка Options перенесена над Quit, а подпись названия сервера перепривязана к AccountLoginUI, чтобы оставаться видимой.

EN
- Client Updater: release timestamps in the version list and Changelog header are now converted from UTC to the local OS timezone.
- Login screen: hid legacy Cinematics, Credits, and Terms of Use buttons (reversible via /console cleanLoginUi 0), moved Options directly above Quit, and reparented AccountLoginRealmName to AccountLoginUI so the realm name stays visible.
