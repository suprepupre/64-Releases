# Changelog

Все заметные изменения публичных сборок WowClient64 фиксируются в этом файле.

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
