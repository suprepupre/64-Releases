# Changelog

## [v0.9.1-eb47f33e] - 2026-12-19

### RU
- D3D11: исправлено полное отсутствие теней. Клиент больше не объявляет аппаратный `D24X8` PCF на D3D11 (где транслятор шейдеров не генерирует `SampleCmp` и теряет координату глубины), и автоматически переводит тени на штатный путь `R32F` с 8-точечным PCF в шейдерах (как на Native Vulkan).
- Тени (`extShadowQuality=5` / Ultra, все рендереры, включая D3D9Ex): исправлено рваное обновление дальних каскадов (раньше Band 0 обновлялся раз в 12 кадров, Band 1 раз в 60 кадров / ~1 Гц при 60 FPS, а при фазовом сдвиге до 119 кадров, Band 2 вообще не обновлялся до перемещения на 16 ярдов). Теперь Band 0 (40 ярдов) обновляется каждый кадр, Band 1 (160 ярдов) каждые 4 кадра без фазовой задержки, а Band 2 (640 ярдов) и все каскады сразу сбрасываются при повороте камеры, смене солнца или пересоздании текстур.

### EN
- D3D11: fixed completely missing shadows. The D3D11 backend no longer advertises `D24X8` hardware PCF (since the shader translator emits plain `Sample()` without `SampleCmp`, dropping depth), so shadows automatically use the `R32F` color-target path with 8-tap shader PCF (matching Native Vulkan).
- Shadows (`extShadowQuality=5` / Ultra, all backends including D3D9Ex): fixed sluggish cascade updates (Band 0 previously refreshed every 12 frames, Band 1 every 60 frames / ~1 Hz at 60 FPS or up to 119 frames with phase gating, and Band 2 never refreshed until moving 16 yd). Band 0 (40 yd) now updates every frame, Band 1 (160 yd) every 4 frames without phase stalls, and Band 2 (640 yd) plus all cascades immediately invalidate on camera rotation, sun change, or texture recreation.
