# Changelog

## [v0.9.1-e17cf356] - 2026-12-19

### RU
- Исправлено пропадание звуков обратного отсчета DBM (`5to1.mp3`, `3to1.mp3` и других коротких MP3 с крупным ID3v2-заголовком): возвращен флаг `FMOD_MPEGSEARCH` для кэшируемых MP3.
- Для `.ogg` убран жесткий фильтр кодека (возвращено автоопределение как в оригинальном 3.3.5a), чтобы работали переименованные пользовательские голосовые паки.
- Исправлена гонка блокировок при очистке кэша звуков и добавлена запись ошибок загрузки звука с тегом `[SOUND]` в `wow_client_*.log`.

### EN
- Fixed silent DBM countdown sounds (`5to1.mp3`, `3to1.mp3`, and other short MP3 clips with large ID3v2 headers) by restoring `FMOD_MPEGSEARCH` for cached MP3 loads.
- Removed the strict OGG codec filter to restore stock 3.3.5a auto-detection for misnamed custom voice packs.
- Fixed a wave-cache eviction lock race and added `[SOUND]` load failure diagnostics to `wow_client_*.log`.
