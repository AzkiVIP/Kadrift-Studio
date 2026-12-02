# Roadmap Pengembangan — Kadrift Studio

> **Peran dokumen:** Urutan fase pengembangan tingkat tinggi. Status aktual, blocker, dan task aktif tetap berada di [PROJECT_STATUS.md](PROJECT_STATUS.md).
> **Catatan:** Urutan dapat disesuaikan berdasarkan hasil technical spike dan bukti pengujian, tetapi prasyarat teknis tidak boleh dilewati tanpa alasan.

| Phase | Fokus | Hasil yang harus tersedia |
|---|---|---|
| P0 | Product/UI validation | UI prototype interaktif; workspace tabs, docking, timeline interaction, inspector, mask/warp/shape/keyframe prototype, responsive. |
| P1 | Desktop shell & project model | App shell Rust, workspace persistence, project save/load, media browser, source preview. |
| P2 | Core media & timeline | Decode/playback, universal track model, clip operations, linked A/V, group/compound, audio sync. |
| P3 | Render pipeline & performance | Proxy, cache, preview quality, render queue, export, hardware paths. |
| P4 | Effects, generators & 2D VFX | Effect stack, built-in effects, mask, Corner Pin, Mesh/Freeform Warp, adjustment layer, procedural generators, 2D Visual Composition. |
| P5 | Animation, color & 2.5D | Keyframe, Graph Editor, color correction/grading, scopes, shapes, text animations, 2.5D motion graphics. |
| P6 | Audio, custom creation & presets | Audio mixing, custom effect builder, custom transition builder, generator presets, composition templates, universal preset library. |
| P7 | Plugin ecosystem & documentation | Plugin API/SDK, plugin creator, docs, sample plugins. |
| P8 | Hardening & release | Stability, regression tests, Windows packaging, GitHub Actions, updater, release notes. |
| P9 | Future mobile exploration | Shared core/API review and platform-specific UX research. Not part of first desktop release. |
