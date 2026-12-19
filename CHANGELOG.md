# Changelog

## [v0.9.1-e8233ef3] - 2026-12-19

### RU
- Выбор версии в клиенте: окно обновления разделено на две колонки. Слева список версий с отдельным ползунком прокрутки, колесом мыши и отметками `текущая`/`новая`, справа список изменений. Можно установить любую прошлую версию прямо из клиента или через `/checkupdate versions` и `/checkupdate install <tag>`.
- Кнопка обновления на экране входа расширена и использует короткую подпись (`Обновить (хэш)`), чтобы текст не обрезался. Если локальная сборка новее последнего релиза на GitHub, апдейтер больше не показывает ложное сообщение о доступном обновлении.
- Исправлена кодировка русских названий и подсказок в настройках интерфейса (`Скрывать шлемы всех игроков`, `Небо и освещение по локальному времени`, `Боевой текст поверх неймплейтов`), а также в командах `/skytime` и `/checkupdate`.
- Боевой текст поверх неймплейтов: добавлен подъем текста выше над полоской здоровья и иконками эффектов, плюс ползунок настройки высоты `Высота текста` (`0..200`, по умолчанию `75`, CVar `combatTextAboveNameplatesOffset`).

### EN
- In-client version picker: split the updater window into two columns with a scrollable version list on the left (native slider, mouse wheel, `current`/`latest` badges) and the changelog on the right. Any previous release can be installed directly or via `/checkupdate versions` and `/checkupdate install <tag>`.
- Widened the login screen update button with a shorter label (`Update (hash)`) to prevent clipping, and stopped treating newer local builds as having an available update.
- Fixed Russian text encoding in Interface Options (`Hide all player helms`, `Use local time for sky & lighting`, `Combat text above nameplates`) and in `/skytime` and `/checkupdate` chat messages.
- Combat text above nameplates: lifts combat text higher above the bar and aura icons, with a configurable height slider (`Combat text height`, `0..200`, default `75`, CVar `combatTextAboveNameplatesOffset`).
