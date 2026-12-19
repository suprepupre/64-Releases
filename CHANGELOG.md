# Changelog

## [v0.9.1-b5d2594c] - 2026-12-19

### RU
- Исправлено автообновление в папках с русскими буквами и скобками в пути (ошибка `Failed to open update archive`).
- Добавлены повторные попытки распаковки, если архив на секунду занял антивирус.
- Исправлена ошибка `GlueButtons.lua:11` на кастомных HD-патчах экрана входа.

### EN
- Fixed auto-updater in folders with Cyrillic/Unicode characters or brackets in the path (`Failed to open update archive`).
- Added retries when opening the archive if antivirus briefly locks it.
- Fixed `GlueButtons.lua:11` error on custom HD login screen patches.
