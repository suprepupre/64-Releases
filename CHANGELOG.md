# Changelog

Все заметные изменения публичных сборок WowClient64 фиксируются в этом файле.

## [v0.9.1-b5d2594c] - 2026-12-19

### RU
- Исправлена ошибка автообновления `Failed to open update archive` при расположении игры в папках с кириллицей или квадратными скобками (`u8path` для чтения и распаковки ZIP, Unicode-безопасный логгер и `apply_update.ps1` через `[IO.Directory]::CreateDirectory` / `[IO.File]::Copy` / `[System.Diagnostics.Process]::Start`).
- Добавлены повторные попытки открытия архива при кратковременной блокировке антивирусом.
- Исправлена фоновая ошибка `GlueButtons.lua:11` на кастомных HD-патчах интерфейса (заданы имена кнопкам окна обновления).

### EN
- Fixed the `Failed to open update archive` auto-updater error when the game is located in a Cyrillic/Unicode or bracketed folder path (UTF-8 `u8path` extraction, Unicode-safe logger, and `apply_update.ps1` using `[IO.Directory]::CreateDirectory`, `[IO.File]::Copy`, and `[System.Diagnostics.Process]::Start`).
- Added retries when opening the downloaded archive in case an antivirus briefly locks the file.
- Fixed a background `GlueButtons.lua:11` error seen with custom HD GlueXML patches by naming the updater modal buttons.

## [v0.9.1-36dd147a] - 2026-12-19

### RU
- Адрес репозитория обновлений по умолчанию (`updateRepo`) обновлен на `suprepupre/64-Releases` (без переадресации со старого имени).
- Включает очистку экрана входа (`cleanLoginUi 1 / 0`) из `v0.9.1-2bae9735`.

### EN
- Updated the default `updateRepo` CVar to `suprepupre/64-Releases` (no redirect from the old repository name).
- Includes the clean login screen changes (`cleanLoginUi 1 / 0`) from `v0.9.1-2bae9735`.

## [v0.9.1-2bae9735] - 2026-12-19

### RU
- С экрана входа по умолчанию убраны устаревшие элементы 2010 года: кнопки Manage Account и Community Site, галочка Show Launcher и копирайт 2004-2010 (управляется CVar `cleanLoginUi 1 / 0`).
- Кнопка Check Updates перенесена в левый нижний угол над блоком ESRB/PEGI.
- Скрытые элементы остаются скрытыми после возврата с выбора персонажа.

### EN
- Legacy 2010 retail elements on the login screen are now hidden by default: Manage Account, Community Site, Show Launcher checkbox, and the 2004-2010 copyright text (controlled by CVar `cleanLoginUi 1 / 0`).
- Repositioned Check Updates cleanly in the lower-left area above the ESRB/PEGI box.
- Hidden elements remain hidden after returning from Character Select.

## [v0.9.1-5798b532] - 2026-12-19

### RU
- Исправлен запуск скрипта самообновления (убран конфликтующий флаг DETACHED_PROCESS при вызове PowerShell), добавлено подробное логирование ошибок и очистка BOM в аргументах перезапуска.
- Включает все улучшения интерфейса автообновления из v0.9.1-17eef677: кнопка над Manage Account, слой FULLSCREEN_DIALOG без просвечивания Password, полноценная прокрутка changelog.

Важно: если у вас установлена сборка v0.9.1-477af2bf, обновитесь один раз вручную (распакуйте архив поверх папки игры). Начиная с v0.9.1-5798b532 автообновление и перезапуск работают автоматически.

### EN
- Fixed self-updater helper launch (removed conflicting DETACHED_PROCESS flag when spawning PowerShell), added top-level error logging, and removed BOM from relaunch args.
- Includes all updater UI improvements from v0.9.1-17eef677: Check Updates button above Manage Account, FULLSCREEN_DIALOG layering without Password bleed-through, and scrollable changelog.

Note: if you are on v0.9.1-477af2bf, extract this archive manually once. Starting from v0.9.1-5798b532, automatic apply and relaunch work out of the box.

## [v0.9.1-17eef677] - 2026-12-19

### RU
- Кнопка проверки обновлений перенесена в левую колонку над Manage Account в стиле WotLK (больше не перекрывает надпись ESRB).
- Исправлено просвечивание поля Password сквозь окно обновления (поднят слой FULLSCREEN_DIALOG, добавлено затемнение и сброс фокуса).
- Добавлена полноценная прокрутка changelog (ScrollFrame, колесо мыши, полоса прокрутки с кнопками и бегунком, лимит увеличен до 8192 символов).
- Окно увеличено до 500 x 380, добавлен крестик закрытия справа сверху и выровнены нижние кнопки.

### EN
- Moved the Check Updates button into the left column above Manage Account using WotLK button styling (no longer overlaps the ESRB notice).
- Fixed Password editbox bleed-through by raising the modal to FULLSCREEN_DIALOG with dimmed backdrop and clearing input focus on open.
- Added full changelog scrolling (ScrollFrame, mouse wheel, scrollbar with buttons and draggable thumb, 8192-char limit).
- Enlarged the modal to 500 x 380 with a top-right close button and evenly aligned bottom buttons.

## [v0.9.1]

### Добавлено / Added
- Встроенное автообновление клиента через GitHub Releases: кнопка проверки обновлений на экране входа, фоновый индикатор нового релиза при запуске и команда `/checkupdate` (`/checkupdate install`, `/checkupdate cancel`) в игре.
- Встроенный быстрый вход (Quick Login) на экране логина с шифрованием Windows DPAPI (`WTF\WowQuickLogin.dat`) и чтением `Interface\LoginUI.lua`.
- Фоновая предкомпиляция шейдеров D3D11 (Terrain, WMO, M2) и оптимизация кэшей пайплайна D3D11.
- Поддержка наборов API `WrathClassicAPI` (фазы 1-4) с сохранением совместимости с аддонами 3.3.5a.

### Исправлено и улучшено / Fixed & Improved
- Улучшена совместимость протокола безопасности клиента и защита сетевых обработчиков (`MSG_BATTLEGROUND_PLAYER_POSITIONS`, проверка границ и последовательности пакетов).
- Тихое выполнение серверных проверок Lua без попадания сообщений в пользовательский обработчик ошибок аддонов.
- Исправлен CLI-автовход `-login`/`-password`/`-realm`, обработка превью талантов и переиспользование слотов неймплейтов после `/reload`.
- Улучшена работа `C_UnitAuras` и отображение сокращенных чисел на юнит-фреймах (`unitFrameNumberTenths`).
