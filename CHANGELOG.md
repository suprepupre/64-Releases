# Changelog

## [v0.9.1-55a18a92] - 2026-12-19

### RU
- Исправлено разрастание папки `Cache\Bytecode`: `SavedVariables` больше не кешируются в байткод, отдельные файлы `*.luac` больше не создаются.
- Добавлен единый компактный `Cache\Bytecode\bytecode.pak` v2 только для статических Lua-скриптов `Interface\` (лимит 64 МБ, замена записей по пути, дедупликация одинаковых файлов).
- Старые файлы `*.luac` и раздутый v1 `bytecode.pak` автоматически удаляются при первом запуске клиента. Добавлен переключатель `/console luaBytecodeCache 0 / 1` (при `0` кэш выключается и папка `Cache\Bytecode` очищается).
- Исправлена опция `combatTextAboveNameplates`: при серии ударов и критах новые цифры раскладываются только вверх и в стороны и больше не сдвигаются вниз на неймплейты и иконки эффектов.
- Убрано завышение высоты коллизии текста примерно в 2 раза и выровнена нижняя граница крупных критов, чтобы они росли вверх от заданной линии.
- Диапазон ползунка высоты боевого текста расширен до `0..300`, изменение применяется сразу без релога.

### EN
- Fixed unbounded growth in `Cache\Bytecode`: `SavedVariables` are no longer bytecode-cached and loose `*.luac` files are no longer created.
- Switched to a single compact `Cache\Bytecode\bytecode.pak` v2 for static `Interface\` Lua scripts only (64 MB cap, in-place replacement by path, payload deduplication).
- Legacy loose `*.luac` files and oversized v1 `bytecode.pak` files are removed automatically on startup. Added `/console luaBytecodeCache 0 / 1` (setting `0` disables caching and clears `Cache\Bytecode`).
- Fixed `combatTextAboveNameplates` stacking: overlapping hits and crits now fan out only up, left, or right and no longer drop down onto nameplates or aura icons.
- Fixed ~2x vertical collision box inflation and bottom-aligned large crits so they grow upward from the lifted baseline.
- Expanded the combat text height slider range to `0..300` with immediate live CVar updates without relogging.
