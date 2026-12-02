# Project Workflow dan Storage
> **Status:** Spesifikasi produk; bukan bukti bahwa fitur sudah diimplementasikan.
> **Sumber fitur:** [VIDEO_EDITOR_MASTER_SPEC.md](../../VIDEO_EDITOR_MASTER_SPEC.md).
> **Scope:** Produktivitas project, undo/redo, autosave/recovery, dan penyimpanan persisten.

## 23. Alur Kerja, Stabilitas, dan Produktivitas

| ID | Fitur | Persyaratan |
|---|---|---|
| SYS-01 | Undo | Undo actions. |
| SYS-02 | Redo | Redo actions. |
| SYS-03 | History Panel | Riwayat tindakan. |
| SYS-04 | Autosave | Simpan otomatis. |
| SYS-05 | Crash Recovery | Memulihkan sesi setelah crash. |
| SYS-06 | Project Backup | Backup project berkala. |
| SYS-07 | Project Versioning | Menyimpan versi. |
| SYS-08 | Custom Shortcuts | Shortcut custom. |
| SYS-09 | Shortcut Search | Cari shortcut. |
| SYS-10 | Command Search | Cari perintah aplikasi. |
| SYS-11 | Context Menus | Menu sesuai konteks. |
| SYS-12 | Tooltips/Shift Help | Bantuan kontrol. |
| SYS-13 | Preset Manager | Mengelola preset. |
| SYS-14 | Favorites | Favorite effects/tools/transitions. |
| SYS-15 | Copy Attributes | Menyalin parameter. |
| SYS-16 | Paste Attributes | Menerapkan parameter. |
| SYS-17 | Project Notes | Catatan project. |
| SYS-18 | Workspace Save | Simpan layout custom. |
| SYS-19 | Media Usage | Menemukan penggunaan aset. |
| SYS-20 | Project Validation | Memeriksa media/settings. |
| SYS-21 | Clear Error Messages | Error harus actionable. |
| SYS-22 | Crash-safe Save | Mencegah kerusakan project. |
| SYS-23 | Keyboard-first Workflow | Operasi utama dapat dilakukan dengan keyboard. |
| SYS-24 | Accessibility Basics | Fokus keyboard, contrast, label, scaling. |

---

---

---

## 26. File Proyek, Penyimpanan Persisten, dan Keamanan Data

- Project harus disimpan otomatis sesuai interval yang dapat dikonfigurasi.
- Autosave tidak boleh menimpa file utama secara tidak aman; gunakan temporary write/atomic replace bila memungkinkan.
- Buat backup atau recovery journal untuk mengurangi kehilangan pekerjaan.
- Project menyimpan referensi media, timeline, clip relationships, tracks, effects, masks, shapes, text, keyframes, workspaces, settings yang relevan, dan plugin dependencies.
- Project tidak boleh mengandalkan absolute paths saja; sediakan relink/recovery.
- Schema project memiliki version number.
- Setiap perubahan schema memerlukan migration atau penjelasan kompatibilitas.
- Project dari versi lebih baru tidak boleh dibuka lalu disimpan ulang secara diam-diam dengan hilangnya data.
- Export preset, effect preset, transition preset, plugin, dan workspace layout dikelola sebagai aset terpisah sesuai kebutuhan.
- Reset workspace tidak boleh menghapus data project atau user presets.

---

---
