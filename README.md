# WowClient64 Releases

Официальный публичный репозиторий релизов, истории изменений и баг-репортов для 64-битного клиента WoW 3.3.5a (build 12340).

Official public repository for compiled releases, changelog, and issue tracking for the 64-bit WoW 3.3.5a (build 12340) client.

---

## Установка (RU)

1. Откройте раздел **Releases** и скачайте последний архив `WowClient64-v*-Update.zip`.
2. Распакуйте **все** файлы архива в корневую папку WoW 3.3.5a (рядом с папкой `Data\` и оригинальным 32-битным `Wow.exe`).
   - Не удаляйте и не переименовывайте папку `VulkanShaders\`, файлы `XvidDecoder.dll` и `WardenWorker32.exe`.
   - Оригинальный 32-битный `Wow.exe` должен оставаться в папке игры.
3. Запускайте клиент через ярлык нужного рендерера:
   - `Launch-Vulkan.cmd` (Native Vulkan)
   - `Launch-D3D11.cmd` (Direct3D 11)
   - `Launch-D3D9.cmd` (Direct3D 9)

### Автообновление

- На экране входа есть кнопка **Проверить обновления** (также при запуске выполняется фоновая проверка и появляется пометка о новом релизе).
- В игре доступна команда `/checkupdate` (проверка), `/checkupdate install` (скачивание и установка с перезапуском) и `/checkupdate cancel` (отмена).
- Обновление скачивается только по HTTPS с GitHub, проверяется по SHA-256 и обновляет только исполняемые файлы клиента, лаунчеры и `VulkanShaders\`. Ваши папки `Data\`, `WTF\`, `Interface\`, `Cache\`, `Logs\` и оригинальный `Wow.exe` не затрагиваются.
- Для отключения фоновой проверки при запуске: `/console updateAutoCheck 0`.

### Как сообщить об ошибке

Создайте задачу в разделе **Issues** и выберите подходящий шаблон (`Bug Report`, `Performance Report` или `Feature Request`).
При падении или баге **до перезапуска клиента** приложите:
- `Logs\wow_client_*.log` (последний датированный файл)
- `WowClient_crash.log` (если появился)
- свежий файл `Errors\*.dmp` (если появился)
- версию и хэш сборки (указаны на экране входа и в начале лога: `version=... source=...`)

---

## Installation (EN)

1. Open **Releases** and download the latest `WowClient64-v*-Update.zip`.
2. Extract **all** files into your WoW 3.3.5a root directory (next to `Data\` and the original 32-bit `Wow.exe`).
   - Keep `VulkanShaders\`, `XvidDecoder.dll`, and `WardenWorker32.exe` beside `WowClient64.exe`.
   - Keep the original 32-bit `Wow.exe` in the game folder.
3. Launch using one of the provided scripts:
   - `Launch-Vulkan.cmd` (Native Vulkan)
   - `Launch-D3D11.cmd` (Direct3D 11)
   - `Launch-D3D9.cmd` (Direct3D 9)

### Auto-updater

- Click **Check Updates** on the login screen (a background check runs once at startup and highlights the button when a newer build is available).
- In-game chat commands: `/checkupdate` (check), `/checkupdate install` (download, verify, and restart), `/checkupdate cancel` (abort).
- Downloads are restricted to GitHub HTTPS hosts, verified with SHA-256, and only replace client binaries, launch scripts, and `VulkanShaders\`. `Data\`, `WTF\`, `Interface\`, `Cache\`, `Logs\`, and `Wow.exe` are never modified.
- Disable startup checks with `/console updateAutoCheck 0`.

### Reporting issues

Open an issue under **Issues** using the `Bug Report`, `Performance Report`, or `Feature Request` template.
Before restarting after a crash or bug, attach:
- latest dated `Logs\wow_client_*.log`
- `WowClient_crash.log` (if present)
- latest `Errors\*.dmp` (if present)
- build version and revision from the login screen or log header (`version=... source=...`)
