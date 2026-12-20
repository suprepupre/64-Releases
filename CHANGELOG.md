# Changelog

## [v0.9.1-b0184082] - 2026-12-20

- Vulkan: deferred GPU slot fence wait until staging/stream writes actually happen, so WorldUpdate/Cull/M2Anim stop stalling behind the previous frame's GPU work.
- Vulkan: enabled layer-safe opaque state sorting (gxOpaqueStateSort 1) preserving material layer order, strict Opaque-before-AlphaKey, and GPU-culled batch grouping to cut pipeline flushes.
- Vulkan: enabled zero-copy worker capture page handoff (gxVkCapturePages 1).
- Vulkan: enabled conservative camera-stable GPU Hi-Z occlusion culling by default (gxHiZCulling 1, readback stays off), excluded translucent draws, and allowed gxWorldRenderScale to coexist cleanly.
- NamePlates: pruned non-overlapping distant pair checks in crowds and skipped relinking when draw order is unchanged.
