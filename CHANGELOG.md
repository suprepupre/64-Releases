# Changelog

## [v0.9.1-0642d098] - 2026-12-20

- Login screen: moved realm name button above Options so it no longer sits right below Quit.
- Chat: fixed stack buffer overflow crash on large addon messages (CHAT_MSG_ADDON).
- Talents / Addons: added GetPrimaryTalentTree() Lua API (fixes Warrior DispelBorder / XPerl error).
- Vulkan: fixed startup background FPS cap locking the active window at maxFPSBk until Alt-Tab.
- Combat log / Raids: prevented CombatLogClearEntries() from dropping pending deferred combat log events and fixed IsInRaid() for cross-realm PvE raids (fixes missed fights in Skada).
- Fonts: changed default MSDFMode from 1 to 2 so custom TTF fonts render with vector MSDF instead of pixelated bitmap scaling.
