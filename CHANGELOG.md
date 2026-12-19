# Changelog

## [v0.9.1-fd0cb299] - 2026-12-19

### RU
- Обновление клиента: заменен ручной бегунок списка изменений на нативный виджет `Slider` (раньше перетаскивание мышью на экране входа не работало, потому что `IsMouseButtonDown` отсутствует в Glue Lua), колесо мыши включено на всем окне и элементах прокрутки, а фоновый опрос больше не сбрасывает прокрутку.
- Невидимость мага (Vulkan и D3D11): исправлен сильный белесый туман. В `CGxDeviceVulkan::StereoGetConvergence()` возвращено `1.0f` вместо `0.0f` (раньше вершина `FFXNetherBlur` получала `w = 0`, и цель размытия оставалась залитой белым), в `FFX::Effect::Execute()` добавлен сброс полноэкранного состояния рендера (включая `GxRs_ClipPlaneMask`, `GxBlend_Opaque` и `GxRs_AlphaRef`), а в `PassNetherBlur::Execute()` исправлено чтение лишних 12 байт со стека.
- Неймплейты SarychUI: значение по умолчанию `uiTextureSampling` изменено с `1` (резкий box-фильтр) на `0` (стандартная билинейная фильтрация как в 3.3.5a), чтобы мелкие текстуры и границы плашек не выглядели пиксельными на 1440p и выше. Если в `WTF\Config.wtf` уже сохранена `1`, выполните один раз `/console uiTextureSampling 0`.
- Также в сборке работает встроенный 2x апскейлер HD-иконок интерфейса (`hdIcons 1`).

### EN
- Client updater: replaced the manual changelog scrollbar thumb with a native `Slider` widget (dragging previously failed on the login screen because `IsMouseButtonDown` is not registered in Glue Lua), enabled mouse wheel scrolling across the whole panel and scrollbar controls, and stopped the 0.2s poll from reconfiguring unchanged scroll metrics.
- Mage Invisibility (Vulkan and D3D11): fixed the overly foggy white wash. `CGxDeviceVulkan::StereoGetConvergence()` now returns `1.0f` instead of `0.0f` (preventing `w = 0` clipping in `FFXNetherBlur` that left the blur buffer white), `FFX::Effect::Execute()` now resets full-screen render state (including `GxRs_ClipPlaneMask`, `GxBlend_Opaque`, and `GxRs_AlphaRef`), and `PassNetherBlur::Execute()` now passes a full 4-float constant instead of reading 12 bytes past a stack float.
- SarychUI nameplates: changed the default of `uiTextureSampling` from `1` (sharp box) to `0` (stock 3.3.5a bilinear) so stretched nameplate textures and borders no longer look blocky at 1440p and above. If `WTF\Config.wtf` already cached `1`, run `/console uiTextureSampling 0` once.
- Also includes the built-in 2x HD UI icon upscaler (`hdIcons 1`).
