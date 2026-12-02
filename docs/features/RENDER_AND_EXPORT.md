# Render dan Export
> **Status:** Spesifikasi produk; bukan bukti bahwa fitur sudah diimplementasikan.
> **Sumber fitur:** [VIDEO_EDITOR_MASTER_SPEC.md](../../VIDEO_EDITOR_MASTER_SPEC.md).
> **Scope:** Pengaturan output, render queue, dan hasil export.

## 20. Render, Export, dan Hasil Akhir

| ID | Fitur | Persyaratan |
|---|---|---|
| EXP-01 | Export Settings | Pengaturan export lengkap. |
| EXP-02 | Resolution | Resolusi custom. |
| EXP-03 | Aspect Ratio | Rasio custom/preset. |
| EXP-04 | Frame Rate | FPS output. |
| EXP-05 | Video Codec | H.264, H.265, AV1, dan format lain sesuai dukungan platform. |
| EXP-06 | Audio Codec | AAC, PCM, dan codec lain yang didukung. |
| EXP-07 | Container | MP4, MOV, MKV, dan format sesuai dukungan. |
| EXP-08 | Bitrate Control | Target/max bitrate dan quality mode sesuai encoder. |
| EXP-09 | Quality Presets | Preset kualitas. |
| EXP-10 | Hardware Encoding | Hardware encoder bila tersedia. |
| EXP-11 | Software Encoding | CPU fallback. |
| EXP-12 | Render Queue | Antrean render. |
| EXP-13 | Batch Export | Banyak job/output. |
| EXP-14 | Export Range | Entire timeline, In/Out, selected range. |
| EXP-15 | Custom Presets | Menyimpan konfigurasi. |
| EXP-16 | Platform Presets | Preset output untuk kebutuhan publikasi umum. |
| EXP-17 | Background Rendering | Render tanpa membekukan UI. |
| EXP-18 | Progress | Progress, ETA bila dapat dihitung secara jujur, status. |
| EXP-19 | Cancel/Pause/Resume | Kontrol job sesuai kemampuan engine. |
| EXP-20 | Error Details | Alasan kegagalan yang dapat dipahami. |
| EXP-21 | Audio-only Export | Export hanya audio. |
| EXP-22 | Still Export | Export frame gambar. |
| EXP-23 | Multiple Resolutions | Beberapa output dari satu project/job. |
| EXP-24 | Cache Reuse | Menggunakan cache yang masih valid. |
| EXP-25 | Export Validation | Memeriksa setting dan media offline sebelum render. |
---

---
