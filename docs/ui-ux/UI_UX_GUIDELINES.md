# UI/UX Guidelines — Kadrift Studio

> **Peran dokumen:** Sumber utama untuk prinsip UI/UX global, hierarki antarmuka, dan penempatan komponen utama.
> **Batas dokumen:** Dokumen ini mengatur presentasi dan layout. Perilaku fungsional serta requirement editor tetap berada di dokumen fitur domain.
> **Sumber kebenaran visual:** Desain, wireframe, screenshot, atau HTML prototype yang diberikan/disetujui pemilik proyek mengungguli contoh layout tekstual di sini.

## 1. Aturan Sumber Desain

Desain visual, layout, komponen, spacing, warna, tipografi, ikon, dan detail tampilannya mengikuti desain/wireframe/HTML prototype yang diberikan atau disetujui pemilik proyek.

Jangan mengarang arah visual baru, melakukan redesign tanpa diminta, atau menulis spesifikasi estetika panjang yang menduplikasi desain tersebut. Dokumen ini menyimpan batasan dan susunan konseptual yang harus tetap dipenuhi; bukan pengganti desain visual konkret.

Bila belum ada desain untuk bagian tertentu, gunakan susunan baseline di bawah sebagai referensi sementara. Jika desain baru disetujui, perbarui bagian relevan di file ini tanpa mengubah requirement fungsional yang tidak terdampak.

## 2. Prinsip Kualitas UI/UX

1. Professional, clean, modern, and discoverable. Hindari UI berantakan yang menampilkan semua kontrol sekaligus.
2. Fitur advanced tersedia, tetapi dikelompokkan secara logis dan dapat dilipat.
3. Jangan mengurangi kapabilitas fitur hanya demi UI tampak sederhana. Sederhanakan akses, bukan kemampuan.
4. Gunakan istilah yang konsisten; jangan mengganti nama perintah yang sama antar-workspace.
5. Kontrol penting harus mempunyai tooltip dan Shift Help.
6. Tidak boleh ada tombol dekoratif yang tidak berfungsi.
7. Setiap operasi destruktif harus dapat di-undo; operasi berisiko tinggi memerlukan konfirmasi yang proporsional.
8. Jangan mengunci pengguna pada satu layout.
9. Jangan membuat panel penting hilang tanpa cara untuk menemukannya kembali.
10. Semua editor harus punya cara untuk close, hide, restore, atau reset.
11. Responsive layout harus menjaga usability dan tidak hanya mengecilkan semua panel.
12. Dark dan Light theme harus sama-sama terbaca dan konsisten.
13. Jangan menggunakan warna status sebagai satu-satunya penanda; tambahkan label/icon.
14. Gunakan virtualization/efficient rendering untuk timeline dan list besar.
15. Jangan mengorbankan frame accuracy untuk animasi UI dekoratif.

## 3. Hierarki Navigasi dan Penempatan Kontrol

Terdapat tiga konsep berbeda yang tidak boleh dicampur.

### 3.1 Workspace Tabs — navigasi tingkat aplikasi

- Workspace Tabs berada pada bar paling atas aplikasi.
- Tab berpindah di antara workspace utama seperti Edit, Effects, Color, Audio, Titles & Motion, dan Export.
- Workspace custom dapat ditambahkan dan diatur sesuai requirement pada [WORKSPACE_AND_EDITOR_AREAS.md](../features/WORKSPACE_AND_EDITOR_AREAS.md).
- Setiap Workspace Tab memiliki layout tersendiri yang disimpan secara independen.

### 3.2 Editor Type Switcher — pemilih jenis editor per area

- Setiap Editor Area memiliki Editor Type Switcher pada header area tersebut.
- Switcher mengganti jenis editor di area yang sama; tidak berpindah workspace dan tidak membuat area baru.
- Contoh: Program Viewer → Graph Editor, Timeline → Audio Mixer, atau Media Browser → Effects Browser.
- Switcher bukan Workspace Tabs dan bukan tindakan menambahkan editor sebagai tab.

### 3.3 Tabbed Editors — beberapa editor dalam satu area

- Satu Editor Area dapat menampung beberapa editor dalam bentuk tab internal.
- Memilih tab internal menampilkan editor lain yang sudah ditempatkan di area tersebut.
- Menambah/menghapus editor dari kumpulan tab adalah tindakan berbeda dari mengganti jenis editor melalui Editor Type Switcher.
- Detail operasi tabbed editor tetap berada pada requirement Editor Areas.

### 3.4 Gambaran konseptual

~~~text
Aplikasi
┌──────────────────────────────────────────────────────────────┐
│ Menu / Toolbar / status aplikasi                             │
├──────────────────────────────────────────────────────────────┤
│ Workspace Tabs: Edit | Effects | Color | Audio | ...         │  ← tingkat aplikasi
├──────────────────────────────────────────────────────────────┤
│ Workspace aktif                                              │
│ ┌───────────────────────────┐  ┌────────────────────────────┐ │
│ │ Editor Area               │  │ Editor Area                │ │
│ │ Header: Editor Type       │  │ Header: Editor Type        │ │
│ │ Switcher                  │  │ Switcher                   │ │
│ │ [Editor tab A] [Tab B]    │  │ [Editor tab A]             │ │
│ │                           │  │                            │ │
│ │ Editor content            │  │ Editor content             │ │
│ └───────────────────────────┘  └────────────────────────────┘ │
└──────────────────────────────────────────────────────────────┘
~~~

Diagram ini menjelaskan hierarki, bukan spesifikasi visual final atau batasan ukuran/warna.

## 4. Baseline Workspace dan Susunan Awal

Nama dan tujuan workspace adalah bagian dari produk. Susunan panel/editor berikut adalah baseline awal yang dapat diubah melalui desain yang disetujui.

| Workspace | Tujuan | Susunan awal yang disarankan |
|---|---|---|
| Edit | Editing sehari-hari | Media Browser, Source Monitor/Viewer, Program Viewer, Inspector, Timeline |
| Effects | Mencari, menyusun, mengatur, dan membuat effects/transitions | Effects Browser, Transitions Browser, Generators Browser, Preset Library, Viewer, Effect Stack/Inspector, Timeline, Keyframe Lane |
| Color | Color correction dan grading | Viewer, Color Controls, Scopes, Timeline, Color Inspector |
| Audio | Editing dan mixing audio | Timeline, Audio Mixer, Waveform/Source Monitor, Audio Inspector |
| Titles & Motion | Text, shapes, 2D/2.5D visual composition, dan animasi | Titles/Shapes Library, 2D Visual Composition Editor, 2.5D Motion Graphics Editor, Viewer, Inspector, Timeline, Keyframe/Graph Editor |
| Export | Setup output dan render jobs | Export Settings, Render Queue, Preview, Job Details |

Plugin Development dapat disediakan sebagai workspace tambahan/opsional untuk developer, bukan workspace utama untuk editor biasa.

### 4.1 Baseline susunan workspace Edit

Susunan awal (bukan susunan permanen):

- **Left area:** Media, Effects, Transitions, Titles/Shapes dapat dibuka sebagai tab atau editor yang ditukar.
- **Center area:** Viewer/Preview utama.
- **Right area:** Inspector yang mengikuti objek terpilih.
- **Bottom area:** Timeline.
- **Opsional:** Source Monitor dapat berbagi tab dengan Viewer atau ditempatkan di area terpisah.

Susunan harus dapat di-customize tanpa memindahkan atau mengubah data project.

## 5. Aturan Visual dan Aksesibilitas

- Dark dan Light theme harus sama-sama terbaca dan konsisten pada seluruh editor, menu, popup, tooltip, dan overlay.
- Gunakan label/icon selain warna untuk membedakan status.
- Ikon harus dirender sebagai aset ikon/SVG yang benar; markup SVG mentah tidak boleh tampil sebagai teks di UI, tooltip, atau Shift Help.
- Pastikan fokus keyboard, active state, hover, disabled state, dan selection dapat dibedakan.
- Responsive layout harus mempertahankan akses ke kontrol penting melalui tab, compact mode, atau drawer; jangan sekadar mengecilkan semua kontrol.
- Floating editor dan multi-monitor layout perlu dipulihkan dengan aman ketika monitor sebelumnya tidak tersedia.

## 6. Perubahan Desain

Saat desain atau layout berubah:

1. Edit file ini untuk memperbarui baseline layout/penempatan global yang terdampak.
2. Edit desain/wireframe/HTML prototype sumber bila perubahan visual memang dilakukan di sana.
3. Perbarui dokumen fitur hanya jika perilaku atau requirement fungsionalnya berubah.
4. Perbarui DECISIONS.md hanya jika keputusan produk yang disetujui berubah; perubahan warna/spacing kecil tidak perlu menjadi keputusan produk baru.
5. Jangan mengubah requirement ID atau menghapus kemampuan karena perubahan layout.

## 7. Referensi Resmi

- [Blender Manual — Workspaces](https://docs.blender.org/manual/en/latest/interface/window_system/workspaces.html)
- [Blender Manual — Areas](https://docs.blender.org/manual/en/latest/interface/window_system/areas.html)
