# Changelog

## [v0.9.1-00f56ec0] - 2026-12-19

### RU
- Улучшена кнопка списка аккаунтов `QuickLogin` на экране входа: размер увеличен до `30x30` (адаптивно под высоту поля логина), выровнена по вертикальному центру и прижата вплотную к полю ввода без зазора.
- Добавлено смещение области клика (`SetHitRectInsets(4, 4, 4, 4)`), чтобы нажатие на правый край поля логина не открывало список аккаунтов.
- Выпадающая панель `QuickLogin` выровнена вплотную под кнопкой.
- Добавлен режим `/console quickLoginUi 2` (или `SET quickLoginUi "2"` в `WTF\Config.wtf`): скрывает список аккаунтов сторонних патчей (`AccountListDropDown`, например из `patch-c`) и включает встроенный `QuickLogin` с галочкой входа в 1 клик, не трогая фоны и экраны загрузки патча. По умолчанию (`1`) встроенный список по-прежнему уступает патчу, а `0` полностью его выключает.

### EN
- Improved the `QuickLogin` account dropdown button on the login screen: resized to `30x30` (scaled to match the login edit box height), vertically centered, and placed flush against the input box without a gap.
- Added `SetHitRectInsets(4, 4, 4, 4)` so clicking the right edge of the login box does not accidentally open the dropdown.
- Aligned the `QuickLogin` popup panel directly underneath the button.
- Added `/console quickLoginUi 2` (or `SET quickLoginUi "2"` in `WTF\Config.wtf`) to hide custom patch account dropdowns (`AccountListDropDown`, e.g. from `patch-c`) and use the built-in `QuickLogin` with 1-click login while keeping the patch's backgrounds and loading screens intact. Mode `1` (default) still yields to custom patches, and `0` disables it completely.
