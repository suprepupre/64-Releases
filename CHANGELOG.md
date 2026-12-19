# Changelog

## [v0.9.1-c6dd5abe] - 2026-12-19

### RU
- Добавлен встроенный апскейл штатных UI-иконок `64x64 -> 128x128` на лету (EASU с учетом направления краев + аккуратный RCAS с защитой альфа-краев): работает по умолчанию у всех, весит `0 МБ` и ничего не докачивает.
- Обрабатываются только текстуры `Interface\Icons\*` размером ровно `64x64` (в фоновых потоках загрузки с генерацией 8 уровней мипмапов); уже готовые пользовательские HD-иконки (`128x128` и выше) автоматически пропускаются без изменений.
- Управление: `/console hdIcons 1` (по умолчанию) или `/console hdIcons 0` (действует на вновь загружаемые иконки или после перезапуска).

### EN
- Added built-in real-time `64x64 -> 128x128` upscaling for stock UI icons (edge-directed EASU + conservative RCAS with alpha-edge guard): enabled by default, `0 MB` extra download.
- Applies only to `64x64` textures under `Interface\Icons\*` (runs on background worker threads with full 8-level mipmap generation); custom HD icon packs (`128x128` and larger) are skipped automatically.
- Toggle via `/console hdIcons 1` (default) or `/console hdIcons 0` (applies to newly loaded icons or after restart).
