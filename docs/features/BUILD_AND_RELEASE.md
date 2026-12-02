# Build, Distribusi, dan Release
> **Status:** Spesifikasi produk; bukan bukti bahwa fitur sudah diimplementasikan.
> **Sumber fitur:** [VIDEO_EDITOR_MASTER_SPEC.md](../../VIDEO_EDITOR_MASTER_SPEC.md).
> **Scope:** Build pipeline, packaging, GitHub Releases, dan updater.

## 27. Repository GitHub, CI, ZIP, EXE, dan Sistem Pembaruan

Pengembangan dilakukan melalui repository GitHub. AI coding agent mengubah project, lalu GitHub Actions menjalankan pemeriksaan dan build. Setiap handoff yang diminta harus dapat diberikan sebagai ZIP, dan release Windows menghasilkan executable/package.

### 27.1 Hasil Build yang Diharapkan

1. **Source Project ZIP:** source code, dokumentasi, config, workflow GitHub Actions, dan file build yang dibutuhkan; tidak perlu menyertakan cache/build output besar yang bisa dihasilkan ulang.
2. **Windows Release ZIP:** aplikasi portable dan resource yang diperlukan, jika mode portable disediakan.
3. **Windows Installer `.exe`:** installer yang dibuat oleh CI/release workflow.
4. **Checksums:** SHA-256 untuk setiap asset rilis.
5. **Release Notes:** changelog dan instruksi upgrade.

Pastikan artefak ZIP tidak berisi secret, token, signing key, cache pribadi, file temporary, atau media pribadi.

### 27.2 Pipeline GitHub Actions

Workflow release yang disarankan:

1. Trigger pada push tag versi, misalnya `v0.1.0`, atau manual workflow dispatch untuk testing.
2. Checkout repository.
3. Setup toolchain Rust dan target Windows.
4. Restore dependency/cache build secara aman.
5. Run formatting checks.
6. Run lint/static checks.
7. Run unit tests.
8. Run integration tests yang dapat dijalankan di CI.
9. Build release executable.
10. Package runtime resources/dependencies.
11. Create portable ZIP dan/atau installer `.exe`.
12. Generate SHA-256 checksum.
13. Upload workflow artifacts.
14. Publish GitHub Release dan attach assets ketika tag merupakan release yang disetujui.
15. Simpan logs dan kegagalan build yang dapat ditelusuri.

Jangan menerbitkan release stabil dari commit yang gagal tes. Pre-release/beta harus diberi label dengan benar.

### 27.3 Pengelolaan Versi

Gunakan Semantic Versioning:

- `MAJOR`: perubahan besar yang tidak kompatibel.
- `MINOR`: fitur baru yang kompatibel.
- `PATCH`: bug fix/perbaikan kompatibel.

Tag release harus konsisten dengan version metadata aplikasi. Jangan membuat nomor versi berbeda antara UI aplikasi, Git tag, GitHub Release, installer, dan changelog.

### 27.4 Updater di Dalam Aplikasi

Aplikasi dapat memeriksa GitHub Releases untuk mengetahui versi terbaru.

| ID | Fitur | Persyaratan |
|---|---|---|
| UPD-01 | Check for Updates | Memeriksa release terbaru di repository resmi. |
| UPD-02 | Version Comparison | Membandingkan versi menggunakan SemVer, bukan string biasa. |
| UPD-03 | Update Channel | Stable secara default; beta/prerelease opsional dan dapat dipilih. |
| UPD-04 | Release Notes | Menampilkan catatan perubahan. |
| UPD-05 | Download Update | Mengunduh asset yang sesuai platform. |
| UPD-06 | Checksum Verification | Memverifikasi SHA-256 sebelum instalasi. |
| UPD-07 | Signature Verification | Mendukung verifikasi tanda tangan jika signing tersedia. |
| UPD-08 | User Consent | Pengguna menyetujui update sebelum pemasangan. |
| UPD-09 | Restart to Update | Update diterapkan saat aplikasi ditutup/restart. |
| UPD-10 | Backup/Rollback | Memiliki strategi pemulihan jika update gagal. |
| UPD-11 | Update Error Handling | Menjelaskan kegagalan jaringan/download/verification. |
| UPD-12 | Manual Check | Pengguna dapat mengecek update dari Settings/About. |
| UPD-13 | Offline Behavior | Jika GitHub tidak dapat diakses, aplikasi tetap berfungsi dan tidak memaksa update. |
| UPD-14 | Rate-limited Checks | Jangan melakukan request berlebihan; cache informasi release sesuai kebijakan. |
| UPD-15 | No Silent Install | Jangan menginstal update tanpa persetujuan pengguna. |

**Windows implementation note:** executable yang sedang berjalan tidak dapat selalu diganti secara langsung. Gunakan updater/helper process atau mekanisme restart yang aman. Update harus atomic atau memiliki rollback path.

**Security note:** jangan mengeksekusi file unduhan sebelum checksum/signature verification. URL, repo owner, dan repo name harus dikonfigurasi secara eksplisit dan tidak dapat diganti oleh metadata tidak tepercaya.

### 27.5 Metadata Repository

Buat dan rawat:

- `README.md`
- `LICENSE`
- `CONTRIBUTING.md`
- `SECURITY.md`
- `CHANGELOG.md`
- `.github/workflows/ci.yml`
- `.github/workflows/release-windows.yml`
- `.github/ISSUE_TEMPLATE/`
- `.github/PULL_REQUEST_TEMPLATE.md`

---

## Referensi resmi

- [GitHub Actions documentation](https://docs.github.com/en/actions)
- [GitHub Releases documentation](https://docs.github.com/en/repositories/releasing-projects-on-github)
