# Product Overview — Kadrift Studio

> **Peran dokumen:** Visi, sasaran pengguna, platform, batas produk, dan batas lingkup. Ini bukan daftar fitur terperinci.
> **Inventaris fitur:** [VIDEO_EDITOR_MASTER_SPEC.md](VIDEO_EDITOR_MASTER_SPEC.md).
> **Status:** Arah produk dan batas scope; bukan bukti fitur telah diimplementasikan.

## 1. Visi Produk

Membangun **professional non-linear video editor desktop** berbasis Rust yang menyediakan workflow editing dan produksi video yang luas, dengan UI/UX yang lebih mudah dipelajari dibanding editor profesional yang sangat kompleks.

Kapabilitas editing profesional tidak sengaja dibatasi menjadi workflow sederhana. Kompleksitas dikelola melalui pengelompokan fitur dan desain interaksi yang mudah ditemukan—bukan dengan menghilangkan kemampuan advanced.

## 2. Sasaran Pengguna

- Pemula yang membutuhkan interface mudah dipahami.
- Content creator yang membuat video panjang maupun pendek.
- Editor yang membutuhkan multi-track editing, color, audio, keyframe, mask, titles, dan efek.
- Pengguna advanced yang ingin mengatur workspace, parameter, kurva, preset, dan plugin sendiri.

## 3. Platform dan Teknologi

| Area | Arah / batas saat ini |
|---|---|
| Platform pertama | Windows desktop 64-bit |
| Paket aplikasi | Installer EXE dan/atau portable package; release disertai ZIP |
| Bahasa inti | Rust |
| UI framework | Belum final; dipilih setelah technical spike |
| Media engine | Evaluasi FFmpeg dan/atau GStreamer; gunakan komponen matang, jangan menulis codec dari nol |
| GPU | Abstraksi lintas vendor; evaluasi wgpu dan jalur native hardware decoding sesuai GPU/driver |
| Mobile | Roadmap masa depan; bukan cakupan rilis desktop pertama |
| Fitur AI internal | Tidak ada |

Kandidat teknologi bukan keputusan final sampai technical spike, lisensi, kompatibilitas, dan hasil benchmark diperiksa. Rancangan teknis berada di [ARCHITECTURE.md](ARCHITECTURE.md), sedangkan keputusan terbuka dan keputusan yang disetujui berada di [DECISIONS.md](DECISIONS.md).

## 4. Batas Lingkup Produk

### Termasuk dalam scope

- Professional non-linear desktop video editor.
- Editing, media management, timeline, audio, color, effects, transitions, titles, animation, presets, dan plugin ecosystem sesuai inventaris fitur.
- Workspace modular yang dapat dikustomisasi.
- 2D Visual Composition dan procedural 2D generators.
- 2.5D motion graphics terbatas: XYZ/depth, extrusion/bevel text dan shape, perspective camera, serta lighting/shadow sederhana.
- Pengembangan desktop Windows lebih dahulu.

### Tidak termasuk dalam scope awal

- Fitur AI yang berjalan di dalam aplikasi.
- Fusion-style node compositor.
- Full 3D scene compositing/modeling, arbitrary 3D mesh authoring, atau simulasi 3D umum.
- Implementasi versi mobile pada tahap desktop pertama.

Batas 2.5D dan 3D harus dibaca sesuai [Effects, Generators, Mask, Warp, dan 2D/2.5D VFX](docs/features/EFFECTS_AND_2D_VFX.md).

## 5. Prinsip Batasan Pengguna

Hindari batasan produk arbitrer yang tidak diperlukan—misalnya membatasi jumlah track atau preset tanpa alasan teknis. Namun, ini bukan berarti hardware, RAM, GPU, codec, format media, storage, dan stabilitas tidak memiliki batas fisik.

Aplikasi harus menangani batas perangkat secara bertahap dan transparan, bukan menjanjikan semua project dapat diproses secara real-time pada semua komputer.

## 6. Referensi Produk

[DaVinci Resolve — halaman produk resmi](https://www.blackmagicdesign.com/products/davinciresolve) dapat digunakan sebagai salah satu referensi untuk memahami kelas kapabilitas editor profesional. Referensi ini bukan instruksi untuk menyalin branding, UI, atau arsitektur internal.
