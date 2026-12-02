# Documentation Standards — Kadrift Studio

> **Peran dokumen:** Standar deliverable dokumentasi pengguna, developer, referensi, Shift Help, dan sinkronisasi dokumentasi dengan implementasi.

## 1. Dokumentasi adalah Bagian Produk

Dokumentasi adalah deliverable produk, bukan tugas opsional. Dokumentasi harus mengikuti perilaku aplikasi yang benar-benar tersedia, bukan fitur yang baru direncanakan.

## 2. Dokumentasi Pengguna

Dokumentasi pengguna harus mencakup panduan yang relevan dengan fitur yang tersedia, antara lain:

- Quick Start dan interface overview.
- Workspace tabs dan cara custom/reset.
- Editor areas, docking, split, floating windows.
- Project creation/settings.
- Import dan media browser.
- Media preview/source monitor.
- Timeline dan universal tracks.
- Linked audio-video, unlink/relink.
- Group vs Compound Clip.
- Selection, Razor, Split at Playhead, snapping, Alt behavior.
- Inspector dan Transform.
- Effects dan effect stack.
- Custom Effect Builder.
- Transitions dan Custom Transition Builder.
- Mask editor dan brush/feather.
- Corners/Corner Pin dan Mesh/Freeform Warp.
- Shape creation dan path editing.
- 2D Visual Composition dan procedural generators.
- 2.5D motion graphics.
- Universal Preset Library dan semua jenis preset.
- Keyframe lanes dan Graph Editor.
- Color correction/grading dan scopes.
- Audio editing/mixer.
- Text, titles, Typewriter dan text animation.
- Export/render queue.
- Proxy/cache/performance settings.
- Plugin Manager dan Plugin Creator.
- Troubleshooting dan recovery.

## 3. Dokumentasi Referensi

- Semua parameter dan rentang nilai.
- Daftar shortcut default.
- Daftar format/codec yang didukung per platform.
- Daftar efek, transisi, generator, dan kategori visual bawaan.
- Daftar jenis preset, metadata, format import/export, dan dependency.
- Plugin compatibility matrix.
- Project file schema/version.
- Update/release notes.
- Known limitations.

## 4. Dokumentasi Developer

- Architecture overview.
- Build instructions.
- Module boundaries.
- Media pipeline.
- Timeline data model.
- Render graph/pipeline (bukan UI Fusion node editor).
- Cache/memory model.
- GPU abstraction.
- Plugin SDK/API.
- Plugin packaging/signing/permissions.
- Testing strategy.
- Release workflow.
- Update system.
- Contribution guidelines.

## 5. Sinkronisasi Dokumentasi

- Setiap fitur baru wajib memperbarui dokumentasi terkait.
- Dokumen harus diberi versi yang sesuai dengan rilis aplikasi.
- Fitur eksperimental harus diberi label experimental.
- Fitur yang belum tersedia tidak boleh didokumentasikan seolah sudah tersedia.
- Perubahan UI harus memperbarui panduan terkait.
- Perubahan shortcut harus memperbarui referensi shortcut.
- Perubahan parameter efek harus memperbarui Shift Help dan referensi efek.
- Perubahan format project harus memperbarui dokumentasi migrasi.
- Perubahan API plugin harus memperbarui versi SDK dan migration guide.
- Setiap rilis harus memiliki release notes.

## 6. Standar Bantuan Kontekstual Shift

Setiap kontrol penting harus mempunyai dokumentasi singkat yang bisa dibuka dengan Shift + Hover/Focus.

Konten minimal:

- Nama fitur.
- Ringkasan fungsi.
- Kapan digunakan.
- Cara penggunaan.
- Penjelasan setiap parameter.
- Satuan dan rentang nilai bila ada.
- Shortcut terkait.
- Keterbatasan/format yang didukung.
- Tautan ke panduan lengkap.

Bantuan kontekstual tidak boleh menjanjikan kemampuan yang belum tersedia pada versi aplikasi pengguna.

## 7. Standar Penulisan

- Tulis dalam Bahasa Indonesia yang jelas dan konsisten.
- Istilah teknis yang sudah umum boleh dipertahankan dalam bahasa Inggris.
- Jelaskan istilah teknis saat pertama kali digunakan.
- Gunakan langkah bernomor untuk prosedur.
- Sertakan gambar/screenshot yang sesuai versi aplikasi.
- Sertakan contoh input/output bila membantu.
- Catat platform, versi, dan batasan yang relevan.
- Jangan menulis “akan” pada panduan pengguna seolah fitur sudah tersedia.
- Tandai fitur eksperimental/beta dengan jelas.

## 8. Dokumentasi di Dalam Aplikasi

Aplikasi sebaiknya memiliki pusat bantuan yang dapat dicari. Hasil pencarian harus dapat membuka topik yang tepat. Bila pengguna memilih kontrol lalu menekan Shift, bantuan harus mengarah ke dokumentasi kontrol tersebut, bukan hanya halaman umum.
