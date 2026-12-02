# Master Feature List — Kadrift Studio

> **Fungsi dokumen:** Daftar fitur utama dan indeks ke spesifikasi detail. File ini sengaja hanya berisi inventaris fitur; bukan tempat visi produk, aturan UI, desain visual, roadmap, status implementasi, keputusan, atau detail teknis.
> **Aturan pemeliharaan:** Tambahkan/ubah daftar di sini hanya saat cakupan fitur berubah. Requirement, perilaku, parameter, dan acceptance criteria tetap berada di dokumen domain masing-masing.

## Daftar Fitur

| Domain | Fitur yang tercakup | ID / spesifikasi detail |
|---|---|---|
| Workspace & Editor Areas | Workspace Tabs dan workspace custom; layout per-workspace; Editor Areas modular; split, resize, move, swap, docking, floating, maximize; Tabbed Editors; Editor Type Switcher; Shift Help. | WS / UI / HELP — [WORKSPACE_AND_EDITOR_AREAS.md](docs/features/WORKSPACE_AND_EDITOR_AREAS.md) |
| Project & Media | Project management/settings; import, bins, metadata, search/filter/sort; thumbnail dan media preview; Source Monitor; relink/offline media; proxy; replace media; media usage. | MED — [CORE_EDITING.md](docs/features/CORE_EDITING.md) |
| Viewer & Timeline | Program Viewer; playback, scrubbing, timecode, guides/overlays; universal tracks; track labels/colors; navigation, snapping, editing tools, markers, loop; linked audio/video. | PRE / TL — [CORE_EDITING.md](docs/features/CORE_EDITING.md) |
| Clip Operations | Group/Ungroup; Compound Clip/Open/Decompose; copy/paste, duplicate, replace, disable, reverse, freeze frame, speed control/ramping, markers, notes, clip colors. | CLP — [CORE_EDITING.md](docs/features/CORE_EDITING.md) |
| Inspector & Effects | Contextual Inspector; native Transform; adjustments; effect stack; built-in and custom effects; effect parameters and presets. | TRF / EFX — [EFFECTS_AND_2D_VFX.md](docs/features/EFFECTS_AND_2D_VFX.md) |
| Generators & Graphics | Procedural generators; 2D particle emitter; shape/vector creation; mask tools; Corner Pin; Mesh/Freeform Warp; 2D Visual Composition; limited 2.5D motion graphics. | GEN / SHP / MSK / WRP / VFX2D / MFX25D — [EFFECTS_AND_2D_VFX.md](docs/features/EFFECTS_AND_2D_VFX.md) |
| Keyframes & Graph Editor | Keyframe lanes; animatable parameters; interpolation/easing; editable curves; Graph Editor; keyframe/curve presets. | KF — [EFFECTS_AND_2D_VFX.md](docs/features/EFFECTS_AND_2D_VFX.md) |
| Transitions | Transition library/browser; transition parameters; custom transition builder; transition presets. | TRN — [TRANSITIONS.md](docs/features/TRANSITIONS.md) |
| Color | Color correction/grading; wheels, curves, qualifiers/windows, LUT; scopes and color presets. | COL — [COLOR_GRADING.md](docs/features/COLOR_GRADING.md) |
| Audio | Audio preview/waveform; clip volume and automation; pan/fades; multi-track mixer and track faders; master bus, EQ, compressor, limiter, gate, noise reduction, reverb, delay, de-esser, pitch, stereo; bus/submix, meters, ducking, channel control, voice-over, audio plugins. | AUD — [AUDIO.md](docs/features/AUDIO.md) |
| Titles & Motion | Text, titles, subtitles; Typewriter and other reveal/motion presets; manual text animation controls. | TXT — [TITLES_AND_MOTION.md](docs/features/TITLES_AND_MOTION.md) |
| Presets | Universal Preset Library for effects/stacks, transitions, generators, shapes, compositions, 2.5D, text, masks, warp, color, audio, curves, export, and workspace layouts; metadata, libraries, versioning, dependencies, import/export. | PST — [PRESETS.md](docs/features/PRESETS.md) |
| Performance Engineering | Playback/frame scheduling; prefetch; proxy and preview quality; effects pipeline; render cache; background preview render; CPU/GPU/memory budgets; performance monitor; benchmark and stability. | PERF — [PERFORMANCE.md](docs/features/PERFORMANCE.md) |
| Render & Export | Export settings, codecs/containers, bitrate/quality, hardware/software encoding, render queue, batch/range export, background render, progress, validation, cache reuse. | EXP — [RENDER_AND_EXPORT.md](docs/features/RENDER_AND_EXPORT.md) |
| Project Workflow & Storage | Undo/redo/history; autosave/recovery/backup/versioning; shortcuts and command search; context help; favorites/copy-paste attributes; project validation, crash-safe save, persistent project schema and migration. | SYS — [PROJECT_WORKFLOW_AND_STORAGE.md](docs/features/PROJECT_WORKFLOW_AND_STORAGE.md) |
| Build, Distribution & Release | GitHub repository workflows; CI checks/build; source and Windows packages; ZIP/EXE; SemVer; release notes/checksums; updater, verification, consent, rollback. | UPD — [BUILD_AND_RELEASE.md](docs/features/BUILD_AND_RELEASE.md) |
| Plugin Ecosystem | Plugin Manager; Plugin Creator/developer tools; SDK/API; runtime, permissions, compatibility, validation and dependency handling. | PLG — [PLUGIN_SYSTEM.md](docs/features/PLUGIN_SYSTEM.md) |
| Acceptance & Testing | Acceptance criteria, UI inventory, prototype workflows, integration/regression testing, performance and release validation. | [ACCEPTANCE_AND_TESTING.md](docs/quality/ACCEPTANCE_AND_TESTING.md) |

