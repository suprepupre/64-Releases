# Changelog

## [v0.9.1-74c5f59c] - 2026-12-19

RU
- WardenWorker32: исправлена редкая ошибка (1 из 256 входов), из-за которой при нулевом первом байте потока RC4 воркер возвращал зашифрованный ответ на HASH_REQUEST вместо открытого и вызывал срабатывание Anti-Cheat Safety Gate.
- Клиент: добавлено криптографически проверяемое восстановление такого ответа при работе со старым WardenWorker32.exe (при обновлении рекомендуется заменить и WowClient64.exe, и WardenWorker32.exe).
- Интерфейс входа: переведены на русский язык (для локали ruRU) окно аварийного закрытия Safety Gate и все экраны блокировки входа (LOGIN_BLOCKED.lock, отсутствие Wow.exe/WardenWorker32.exe и ручная блокировка); буфер текста расширен до 1024 байт.

EN
- WardenWorker32: fixed a 1-in-256 login bug where a zero first byte in the initial outbound RC4 keystream caused the worker to return encrypted bytes instead of the plaintext HASH_REQUEST reply, triggering the Anti-Cheat Safety Gate.
- Client: added cryptographically verified recovery if paired with an older WardenWorker32.exe (updating both WowClient64.exe and WardenWorker32.exe is still recommended).
- Login UI: localized the Anti-Cheat Safety Gate shutdown dialog and all Login Blocked screens to Russian when running on the ruRU locale, and increased the dialog message buffer to 1024 bytes.
