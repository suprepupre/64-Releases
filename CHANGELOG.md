# Changelog

## [v0.9.1-7240b33d] - 2026-12-20

RU
- Vulkan: переведен MSAA-резолв в один отложенный вызов vkCmdResolveImage вместо резолва на каждом подпроходе рендера, что снижает нагрузку на GPU при включенном сглаживании (2x/4x/8x).
- Vulkan: по умолчанию отключен промежуточный мост DXGI (gxDxgiPresent 0) в пользу нативного VkSwapchainKHR. Это снижает время Present (в том числе на ноутбуках с Optimus и с активным RTSS); при необходимости старый режим можно вернуть через /console gxDxgiPresent 1.
- Vulkan: добавлена поддержка VK_EXT_extended_dynamic_state (динамические cull/depth/topology без лишней перекомпиляции пайплайнов) и уточнены пороги многопоточной записи команд (MtSecWorkers) под плотные сцены.
- Vulkan: добавлена диагностика топ-5 источников загрузки текстур в лог для поиска всплесков загрузок.
- UI и шрифты: добавлены временные пороги кэширования мешей интерфейса и текста (меньше лишних пересборок кэша на высоком FPS) и построчная заливка измененных строк шрифтового атласа.
- Мир, аддоны и звук: ограничена частота фонового обновления освещения облаков, включено предварительное кэширование байткода для LoadOnDemand-аддонов и ускорено закрытие клиента при остановке FMOD.

EN
- Vulkan: deferred MSAA resolve to a single vkCmdResolveImage pass instead of resolving on every intermediate render pass, reducing GPU cost with 2x/4x/8x MSAA enabled.
- Vulkan: switched gxDxgiPresent default to 0 (native VkSwapchainKHR) instead of the DXGI bridge, reducing Present latency on both hybrid Optimus laptops and single-GPU setups with RTSS active. Use /console gxDxgiPresent 1 to opt back in if needed.
- Vulkan: enabled VK_EXT_extended_dynamic_state for dynamic cull, depth, and topology states to reduce pipeline churn, and tuned multi-threaded command replay (MtSecWorkers) thresholds for dense scenes.
- Vulkan: added top-5 texture upload source diagnostics to the client log.
- UI and fonts: added time-based promotion thresholds for retained UI and font caches to avoid cache thrashing at high FPS, and restricted font atlas uploads to modified dirty row spans.
- World, addons, and audio: throttled idle cloud lighting refreshes, enabled bytecode pre-caching for LoadOnDemand addons, and sped up FMOD audio shutdown when exiting the client.
