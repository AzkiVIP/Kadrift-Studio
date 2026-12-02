# Performance Engineering — Playback, Effects, Cache, dan Resource Management

> **Status:** Spesifikasi dan rancangan teknis; bukan bukti bahwa fitur sudah diimplementasikan.
> **Scope:** Playback, decoding, preview, effects pipeline, cache, scheduling, memory/GPU budget, dan benchmark.
> **Sumber requirement:** Bagian 22 dan ID `PERF-*` dipertahankan di dokumen ini. Indeks global berada di [VIDEO_EDITOR_MASTER_SPEC.md](../../VIDEO_EDITOR_MASTER_SPEC.md).
> **Acuan produk:** Mengambil pelajaran workflow dari DaVinci Resolve dan Adobe Premiere Pro, tetapi target resource Kadrift tetap lebih konservatif. Ini bukan target untuk menyalin implementasi internal mereka.

---

## 22. Performa dan Pengelolaan Sumber Daya

### 22.1 Target dan prinsip

Target utama adalah pengalaman editing dasar yang responsif pada perangkat kelas menengah/rendah, termasuk konfigurasi sekitar 8 GB RAM dan integrated GPU. Ini target optimasi, bukan jaminan semua codec, efek, resolusi, atau project berjalan real-time pada setiap perangkat.

Prinsip wajib:

1. **Responsiveness first:** UI, input, timeline interaction, dan audio tidak boleh ikut macet karena pekerjaan decode/render/background.
2. **Graceful degradation:** ketika perangkat tidak sanggup real-time, turunkan kualitas preview atau gunakan cache/proxy dengan status yang jelas; jangan membuat UI freeze.
3. **Preview ≠ export:** pengurangan resolusi, decode quality, atau efek preview tidak boleh menurunkan kualitas export final secara diam-diam.
4. **Demand-driven processing:** proses frame yang diperlukan untuk playhead/scrub/playback; hindari render kontinu ketika tidak ada perubahan atau kebutuhan.
5. **Bounded resources:** RAM, GPU memory, disk cache, worker, dan antrean frame harus memiliki batas serta kebijakan eviction/cancellation.
6. **Measure before optimize:** jangan mengklaim “smooth” tanpa benchmark yang menyebut hardware, media, setting, dan hasil aktual.
7. **CPU fallback is mandatory:** GPU acceleration bersifat capability-based dan tidak boleh menjadi satu-satunya jalur pemrosesan.
8. **No feature tax without reason:** menambahkan effect atau node yang identik secara visual tidak boleh menimbulkan overhead besar jika operasi tersebut dapat dibuktikan sebagai no-op.

### 22.2 Requirement inventory

| ID | Fitur | Persyaratan |
|---|---|---|
| PERF-01 | Smart Proxy | Proxy untuk footage berat. |
| PERF-02 | Proxy Quality | Pilihan resolusi/codec proxy. |
| PERF-03 | Dynamic Preview Resolution | Full/Half/Quarter/Auto. |
| PERF-04 | Smart Render Cache | Cache hasil pemrosesan. |
| PERF-05 | Disk Cache | Cache di disk/SSD. |
| PERF-06 | Memory Cache | Cache RAM dengan batas terkontrol. |
| PERF-07 | Cache Invalidation | Hanya membangun ulang bagian yang berubah. |
| PERF-08 | GPU Acceleration | Jalankan efek GPU-friendly pada GPU jika jalur tersebut benar-benar didukung dan menguntungkan. |
| PERF-09 | Hardware Decoding | Gunakan hardware decoder bila didukung dan kompatibel. |
| PERF-10 | Hardware Encoding | Gunakan hardware encoder bila didukung dan kompatibel. |
| PERF-11 | CPU Fallback | Jalur CPU jika hardware tidak tersedia, tidak cocok, atau lebih lambat. |
| PERF-12 | Background Tasks | Thumbnail, waveform, proxy, dan tugas sekunder di background. |
| PERF-13 | Task Priority | Playback dan interaksi mendapat prioritas yang sesuai. |
| PERF-14 | Performance Monitor | CPU, RAM, GPU, cache, decoder, dan dropped frames bila datanya tersedia. |
| PERF-15 | Cache Manager | Melihat dan membersihkan cache. |
| PERF-16 | Memory Budget | Mengontrol penggunaan RAM. |
| PERF-17 | GPU Memory Awareness | Mengingat iGPU memakai shared system memory. |
| PERF-18 | Zero-copy Pipeline | Mengurangi copy GPU↔RAM yang tidak perlu jika jalur hardware mendukung. |
| PERF-19 | Timeline Virtualization | UI timeline tidak merender seluruh item di luar viewport secara sia-sia. |
| PERF-20 | Background Thumbnail Generation | Thumbnail dibuat tanpa UI freeze. |
| PERF-21 | Adaptive Processing | Kualitas preview menyesuaikan performa. |
| PERF-22 | Cache Cleanup Policy | Cache lama dapat dihapus sesuai kebijakan pengguna. |
| PERF-23 | Long-session Stability | Uji memory leak dan resource accumulation pada sesi panjang. |
| PERF-24 | Playback Frame Scheduler | Playback memiliki scheduler khusus untuk memenuhi deadline frame dan menjaga antrean tetap terbatas. |
| PERF-25 | Playback Prefetch | Decode/prefetch sejumlah kecil frame berikutnya secara adaptif, tanpa menghabiskan RAM untuk antrean panjang. |
| PERF-26 | Stale Work Cancellation | Pekerjaan frame/seek yang sudah tidak relevan dibatalkan atau hasilnya dibuang dengan aman. |
| PERF-27 | Safe Identity Bypass | Operasi effect yang terbukti identik dengan output input dapat dilewati tanpa menjalankan pipeline effect penuh. |
| PERF-28 | Native Clip Transform | Transform dasar clip diperlakukan sebagai properti compositor/clip, bukan otomatis sebagai plugin effect generik tambahan. |
| PERF-29 | Compatible Operation Fusion | Operasi geometri kompatibel dapat digabung ke satu transform/sampling pass jika hasil visual dan urutannya tetap ekuivalen. |
| PERF-30 | Timeline Preview Render | Area timeline tertentu dapat dirender di background untuk playback yang lebih stabil pada komposisi/effect berat. |
| PERF-31 | Performance Mode | Mode Auto dan Manual mengatur trade-off preview untuk perangkat yang berbeda. |
| PERF-32 | Audio Playback Policy | Kebijakan frame dropping tidak boleh membuat audio menjadi tidak stabil atau kehilangan sinkronisasi. |
| PERF-33 | Dependency-aware Cache Keys | Cache menggunakan identitas seluruh input yang memengaruhi hasil, bukan hanya nama clip atau timestamp. |
| PERF-34 | Separate Proxy and Render Cache | Proxy media, preview-resolution scaling, dan render cache adalah mekanisme berbeda dengan tujuan serta lifecycle masing-masing. |
| PERF-35 | Final-quality Isolation | Preview optimization tidak mengubah source, parameter project, atau kualitas final export. |

### 22.3 Playback pipeline dan frame scheduling

Playback tidak boleh diperlakukan sebagai loop yang memproses semua pekerjaan sekaligus. Scheduler harus mengatur frame berdasarkan kebutuhan dan deadline presentasi.

#### Paused

- Render frame pada posisi playhead ketika posisi, source, parameter, atau project state berubah.
- Setelah frame valid ditampilkan, tahan frame tersebut sampai ada perubahan atau permintaan baru.
- Jangan terus-menerus decode/render frame yang sama tanpa alasan.
- Saat pengguna mengubah parameter, prioritaskan preview terbaru; hasil render dari state lama tidak boleh menimpa hasil terbaru.

#### Scrubbing dan seeking

- Prioritaskan respons cepat terhadap posisi playhead terbaru.
- Batalkan atau abaikan permintaan seek lama ketika pengguna terus menggeser playhead.
- Gunakan proxy atau preview resolution lebih rendah bila itu mempercepat respons.
- Ketika scrub berhenti, sistem boleh meminta frame berkualitas lebih tinggi untuk posisi final.
- Jangan membiarkan antrean frame lama membuat preview tertinggal jauh dari pointer/playhead.

#### Playback

- Decode frame saat ini dan prefetch sejumlah kecil frame setelahnya.
- Ukuran prefetch harus adaptif terhadap frame rate, kecepatan decode, memory budget, dan pola seek; jangan mengunci angka universal sebelum benchmark.
- Prioritaskan pekerjaan yang dibutuhkan untuk frame yang akan segera ditampilkan.
- Batasi jumlah frame yang menunggu presentasi. Jika pemrosesan tertinggal, gunakan kebijakan frame drop yang menjaga audio dan timeline clock tetap stabil.
- Saat berpindah clip, siapkan decoder/resource clip berikutnya sedini mungkin jika scheduler dapat memprediksi transisi tersebut.
- Frame yang selesai terlalu lambat atau berasal dari generation/cursor lama tidak boleh dipresentasikan sebagai frame terbaru.

#### Prioritas tugas

Urutan prioritas awal:

1. UI input, event, dan presentasi frame.
2. Audio playback dan clock/synchronization.
3. Decode/render frame yang sedang dibutuhkan playback.
4. Decode/prefetch frame berikutnya.
5. Scrub/seek preview terbaru.
6. Render cache yang berpotensi segera dipakai.
7. Thumbnail/waveform/proxy generation.
8. Indexing, scan, dan housekeeping.

Prioritas dapat berubah sesuai state aplikasi. Misalnya, saat paused dan pengguna sedang scrub, permintaan scrub terbaru harus naik ke prioritas playback preview.

### 22.4 Media source, proxy, dan preview resolution

Ketiganya tidak boleh dianggap sebagai satu fitur yang sama.

| Mekanisme | Tujuan | Karakter |
|---|---|---|
| Proxy media | Mengurangi biaya membaca/decoding source footage berat. | File media alternatif yang terhubung ke original dan dapat direlink. |
| Optimized media/internal transcode | Menyediakan representasi decode-friendly yang dikelola project/aplikasi. | Dapat dibuat sekali lalu digunakan berulang; lifecycle berbeda dari proxy portable. |
| Timeline preview resolution | Mengurangi jumlah pixel yang diproses saat preview. | Penurunan resolusi sementara, tanpa membuat file proxy baru. |
| Render cache | Menyimpan hasil pemrosesan/compositing yang mahal. | Terikat pada dependency dan versi hasil; harus invalid ketika input relevan berubah. |
| Timeline preview render | Merender rentang timeline tertentu di background. | Berguna untuk bagian timeline berat yang perlu diputar berulang secara stabil. |

Ketentuan:

- Pengguna dapat memilih Full, Half, Quarter, atau Auto untuk preview.
- Auto mempertimbangkan kemampuan perangkat, resolusi timeline, codec, beban efek, dan kondisi playback.
- Proxy harus mempertahankan hubungan yang jelas ke original source.
- Pengguna dapat memilih kapan proxy digunakan dan kapan original digunakan.
- Export final memakai original source atau sumber kualitas tertinggi yang valid sesuai pengaturan project.
- Proxy tidak otomatis menyelesaikan bottleneck effect processing; jika efek tetap mahal, sistem perlu optimasi effect graph atau render cache.
- Cache preview tidak boleh disalahartikan sebagai proxy source.

### 22.5 Effect graph dan operasi no-op

Effect stack harus menghasilkan graph pemrosesan deterministik. Optimasi harus berbasis semantik effect, bukan asumsi bahwa semua nilai default pasti aman dilewati.

#### Identity/no-op bypass

- Effect boleh dilewati hanya jika implementasinya menyatakan bahwa kombinasi parameter saat ini benar-benar menghasilkan output identik dengan input.
- Contoh kandidat: Transform pada posisi netral, scale 100%, rotation 0°, opacity 100%, anchor default, dan tanpa crop/fit behavior tambahan.
- Effect yang temporal, stateful, memiliki side effect, mengubah metadata, atau memiliki perilaku tersembunyi tidak boleh dilewati hanya karena parameter terlihat default.
- Bypass harus diuji terhadap output pixel dan alpha, termasuk edge cases seperti pixel format, color space, rounding, dan boundary sampling.
- Toggle enable/disable harus tetap mempertahankan urutan effect stack.

#### Native transform dan operation fusion

- Position, scale, rotation, anchor, dan opacity dasar sebaiknya menjadi properti transform clip/compositor.
- Jangan otomatis membuat instance plugin effect generik untuk setiap clip hanya untuk menyediakan transform dasar.
- Jika beberapa operasi affine dapat digabung, engine boleh menggabungkan matriks transform dan melakukan sampling sesedikit mungkin.
- Fusion hanya boleh dilakukan jika urutan, interpolation, alpha, bounds, dan hasil visual tetap ekuivalen.
- Blur, keying, temporal effects, color transforms, mask-dependent operations, dan operasi non-linear tidak boleh dipaksa masuk ke fusion affine.
- Tidak semua effect dapat digabung; correctness lebih penting daripada mengurangi jumlah pass.

#### Parameter update dan cache

- Saat parameter berubah, update hanya node dan output turunan yang dependency-nya terdampak.
- Parameter yang sedang di-drag dapat memakai preview path yang lebih murah, lalu refine setelah interaksi berhenti.
- Hasil lama tidak boleh menggantikan preview terbaru.
- Effect disabled tidak diproses, kecuali ada alasan eksplisit untuk menyiapkan cache atau state yang diperlukan.

### 22.6 Render cache dan invalidation

Cache harus dependency-aware dan dibatasi.

Cache key perlu mencakup semua input yang memengaruhi hasil, sesuai node/pipeline, misalnya:

- Identitas media dan versi/mtime atau content fingerprint yang dipilih.
- Source frame/time dan timebase.
- Project profile, resolution, frame rate, pixel format, dan color configuration.
- Clip transform, crop, opacity, blend/compositing state.
- Effect identity, version, parameter values, enabled state, dan effect order.
- Mask, warp, generator seed, composition layers, dan dependency visual lainnya.
- Input dari track/layer lain yang memengaruhi hasil compositing.

Aturan:

- Jangan memakai cache jika dependency belum dapat diverifikasi.
- Perubahan parameter harus menginvalidasi node yang terdampak dan seluruh output downstream yang bergantung padanya.
- Perubahan yang tidak memengaruhi hasil visual tidak perlu menghapus cache yang tidak terkait.
- Cache yang tidak valid tidak boleh dipresentasikan seolah hasil terbaru.
- Cache dapat disimpan dalam chunk/rentang waktu agar satu perubahan tidak selalu memaksa render ulang seluruh timeline.
- Ukuran chunk harus diuji berdasarkan seek latency, storage overhead, dan biaya render; jangan menganggap satu ukuran cocok untuk semua project.
- Cache boleh dibangun di background dengan prioritas lebih rendah daripada playback aktif.
- Cache dapat dihapus dan dibangun ulang tanpa mengubah project atau source media.

### 22.7 Background rendering dan preview zones

- Pengguna dapat menandai rentang timeline untuk dirender di background.
- Preview zones dapat berupa satu atau beberapa rentang yang tidak harus berurutan.
- Status zona harus membedakan belum dirender, sedang dirender, valid, dan invalid.
- Perubahan clip/effect/transition yang dependency-nya berada dalam zona harus menginvalidasi hanya bagian yang terdampak.
- Pengguna tetap dapat mengedit area lain saat preview render berjalan.
- Preview render tidak boleh memblokir UI atau playback yang sedang aktif.
- Audio playback tetap menggunakan audio engine dan clock normal; cache video tidak boleh membuat audio berhenti atau bergeser.
- Sediakan kontrol untuk menghentikan render, menghapus zona, dan mengelola ruang cache.
- Render preview hanya mempercepat playback pada hasil yang telah selesai; tidak boleh diklaim mempercepat proses editing itu sendiri.

### 22.8 GPU, CPU, dan integrated graphics

- Deteksi capability GPU/driver/format secara eksplisit; jangan hanya memeriksa nama vendor.
- GPU path dipakai bila operasi didukung dan biaya transfer/synchronization tidak menghapus keuntungan performanya.
- CPU fallback wajib tersedia untuk operasi yang belum didukung GPU atau perangkat yang tidak kompatibel.
- Hindari round-trip GPU→RAM→GPU berulang untuk setiap node.
- Usahakan frame tetap berada pada memory domain yang sama sepanjang rangkaian operasi jika backend memungkinkan.
- Hardware decoding, GPU effects, GPU compositing, dan hardware encoding adalah capability terpisah; dukungan salah satunya tidak membuktikan dukungan yang lain.
- Integrated GPU berbagi system memory. GPU budget harus dihitung sebagai bagian dari tekanan RAM total.
- Ketika memory pressure tinggi, sistem dapat mengurangi cache, menurunkan preview resolution, atau mengurangi prefetch.
- Jangan menjadikan discrete GPU dengan VRAM besar sebagai asumsi minimum.

### 22.9 Threading, cancellation, dan memory management

- UI thread hanya menangani input, layout, state presentasi, dan drawing UI; jangan menjalankan decode, render, file I/O besar, atau blocking wait di sana.
- Playback scheduler memiliki jalur prioritas yang terpisah dari worker background umum.
- Worker pool harus dibatasi; jangan membuat thread baru untuk setiap frame atau setiap effect.
- Setiap job harus membawa generation/token atau identitas state yang dapat digunakan untuk mengenali hasil usang.
- Job yang tidak lagi diperlukan dapat dibatalkan; jika backend tidak dapat membatalkan pekerjaan di tengah jalan, hasilnya harus dibuang sebelum presentasi/cache commit.
- Audio callback tidak boleh menunggu lock, file I/O, alokasi besar, atau pekerjaan UI.
- Memory cache menggunakan budget dan eviction policy, misalnya LRU yang mempertimbangkan frame aktif/pinned.
- Frame yang sedang dipakai renderer tidak boleh di-evict sampai aman dilepas.
- Disk cache harus memiliki batas, lokasi yang dapat dipilih, dan cleanup policy.
- Cache cleanup tidak boleh menghapus original media, project, plugin, atau preset pengguna.

### 22.10 Performance Mode dan monitor

Sediakan pendekatan bertingkat:

- **Auto:** aplikasi menyesuaikan preview resolution, decode quality, cache pressure, dan prefetch berdasarkan kemampuan/performance feedback yang tersedia.
- **Manual:** pengguna dapat mengatur preview resolution, penggunaan proxy, cache behavior, dan opsi kualitas preview yang didukung.
- **Full-quality preview:** pengguna dapat meminta preview dengan kualitas tertinggi, dengan peringatan bila playback tidak real-time.

Performance monitor dapat menampilkan data aktual:

- Playback FPS dan target FPS.
- Dropped frames.
- Decode/render latency bila terukur.
- CPU/RAM/GPU usage jika API sistem menyediakan.
- Cache hit/miss dan cache memory/disk usage.
- Status hardware decode/encode.
- Preview resolution dan proxy/original state.

Jangan menampilkan angka perkiraan seolah metrik aktual. Jika metrik tidak tersedia, tampilkan “Tidak tersedia” atau sembunyikan indikator tersebut.

### 22.11 Timeline UI performance

- Gunakan virtualization untuk clip, keyframe, waveform, thumbnail, marker, dan item yang berada di luar viewport.
- Jangan membuat ulang seluruh timeline ketika playhead berpindah satu frame.
- Pisahkan perubahan model project dari invalidation visual UI.
- Hindari layout recalculation dan redraw seluruh panel untuk perubahan parameter lokal.
- Thumbnail/waveform hanya dibuat untuk media/rentang yang dibutuhkan atau yang mendekati viewport.
- UI tetap menerima input saat thumbnail, waveform, proxy, cache, dan export berjalan.

### 22.12 Benchmark dan acceptance

Angka FPS universal belum ditetapkan. Benchmark harus merekam hardware, driver, build, media, project profile, preview mode, dan hasil aktual.

Skenario minimum:

| Scenario | Yang diukur |
|---|---|
| 1080p H.264 30 FPS, satu track, tanpa effect | Baseline decode dan playback |
| Source yang sama dengan Transform identity/default | Overhead effect no-op |
| Source yang sama dengan Transform berubah | Biaya transform dan sampling |
| 1080p beberapa track, tanpa effect | Compositing baseline |
| 1080p beberapa track dengan effects | Effect graph dan cache |
| Satu, tiga, lalu beberapa effect berantai | Biaya per-effect dan scaling |
| 4K source dengan proxy dan preview Half/Quarter | Decode bandwidth dan preview scaling |
| Scrub cepat bolak-balik | Seek latency, stale-job cancellation |
| Playback sambil generate thumbnail/waveform/proxy | Scheduler priority dan UI responsiveness |
| Effect-heavy segment dengan preview render | Cache build dan playback setelah cache valid |
| 2D composition banyak layer/shape/particle | Composition renderer dan memory pressure |
| 2.5D text/shape dengan lighting/shadow | 2.5D renderer dan CPU/GPU fallback |
| Export sambil tetap menggunakan UI | Background render dan responsiveness |
| Project panjang selama sesi panjang | Memory leak, cache growth, stability |

Target perangkat awal:

- Windows x64.
- RAM 8 GB.
- Integrated GPU.
- SSD bila tersedia; HDD dapat menjadi skenario tambahan.
- CPU/iGPU model, driver, dan hardware decode capability harus dicatat sebelum menetapkan threshold.

Setiap benchmark wajib menyimpan:

- Commit/build yang diuji.
- OS, CPU, RAM, GPU/iGPU, driver, dan storage.
- Codec/container, resolusi, FPS, durasi, dan sample media.
- Jumlah track, clip, effect, layer, dan komposisi.
- Preview mode, proxy status, cache state.
- Playback FPS, dropped frames, seek latency, startup latency.
- Peak RAM, GPU memory/shared memory jika tersedia, cache size.
- Hasil aktual, expected behavior, dan status lulus/gagal.

Acceptance awal:

1. UI tidak freeze saat playback, seek, proxy generation, thumbnail generation, atau background preview render.
2. Playback scheduler tidak membiarkan antrean frame tumbuh tanpa batas.
3. Seek terbaru mendapat prioritas atas seek lama.
4. Audio tetap stabil ketika video frame terlambat; kebijakan frame drop tidak merusak audio/video synchronization.
5. Transform identity tidak menambah overhead effect generik yang tidak diperlukan.
6. Perubahan effect hanya menginvalidasi dependency yang terdampak dan output turunannya.
7. Cache tidak pernah menampilkan hasil lama sebagai hasil terbaru.
8. Preview quality reduction tidak mengubah final export.
9. GPU path dan CPU fallback menghasilkan output yang tervalidasi sesuai toleransi format/color yang ditetapkan.
10. Long-session benchmark tidak menunjukkan pertumbuhan memori/cache tanpa batas.

### 22.13 Hal yang belum diputuskan

- Media backend final (FFmpeg, GStreamer, atau kombinasi).
- GPU API/backend final dan format frame internal.
- Codec dan pixel format proxy/cache default.
- Algoritma cache key/fingerprint final.
- Ukuran chunk render cache dan preview zones.
- Batas memory cache dan disk cache default.
- Jumlah worker dan prefetch window adaptif.
- Kebijakan frame drop dan sinkronisasi audio/video final.
- Threshold benchmark per kelas perangkat.

Keputusan tersebut harus didasarkan pada technical spike dan benchmark nyata, lalu dicatat di `DECISIONS.md`. Jangan mengunci angka atau backend hanya karena dipakai oleh aplikasi referensi.

---

## 23. Referensi dan pelajaran desain

Referensi ini dipakai untuk memahami pola workflow/performance, bukan untuk mengasumsikan arsitektur internal atau menjamin hasil Kadrift sama.

### DaVinci Resolve

- [DaVinci Resolve 21.1 Reference Manual — Improving Performance, Proxies, and the Render Cache](https://documents.blackmagicdesign.com/UserManuals/DaVinciResolveReferenceManual.pdf): membedakan proxy media, optimized media, timeline proxy resolution, performance mode, dan render cache. Pelajaran utama: optimasi decode source dan optimasi effect-heavy timeline adalah masalah yang berbeda dan dapat dikombinasikan.
- Performance Mode menjadi referensi untuk pendekatan Auto/Manual yang menyesuaikan pemrosesan preview, sementara output akhir tetap memakai kualitas final.

### Adobe Premiere Pro

- [Mercury Playback Engine — GPU Accelerated](https://helpx.adobe.com/premiere/desktop/get-started/download-and-install/mercury-playback-engine-gpu-accelerated-in-premiere.html): referensi pembagian kerja CPU/GPU untuk efek dan pemrosesan gambar tertentu. Jangan menganggap seluruh operasi otomatis berjalan di GPU.
- [Render and Replace](https://helpx.adobe.com/premiere/desktop/render-and-export/render-sequences-for-playback/render-and-replace-media-in-a-sequence.html): referensi untuk merender bagian VFX-heavy menjadi media sementara yang dapat dipulihkan ke clip asal.

### Kdenlive

- [Timeline Preview Rendering](https://docs.kdenlive.org/en/tips_and_tricks/tips_and_tricks/timeline_preview_rendering.html): menunjukkan bahwa proxy source saja tidak menyelesaikan bottleneck efek; preview render background dapat membantu playback pada bagian timeline yang berat.
- [Manage Cached Data](https://docs.kdenlive.org/en/tips_and_tricks/useful_info/manage_cached_data.html): referensi pengelolaan dan pembersihan cache.

### Concat

- [Preview monitor](https://github.com/jub0t/Concat/blob/main/src/crates/concat/src/panes/monitor.rs)
- [Preview host](https://github.com/jub0t/Concat/blob/main/src/crates/concat-host/src/preview.rs)
- [Frame prefetch](https://github.com/jub0t/Concat/blob/main/src/crates/concat-media/src/prefetch.rs)
- [Media pool/cache](https://github.com/jub0t/Concat/blob/main/src/crates/concat-media/src/pool.rs)

Pelajaran yang relevan dari source Concat: preview quality tiers, proxy yang digunakan secara selektif, prefetch frame terbatas, cache berbatas memori, dan prioritas playback dibanding pekerjaan background. Ini adalah pola yang layak dievaluasi, bukan bukti bahwa implementasinya langsung cocok untuk Kadrift.

---

## 24. Batas klaim

- Dokumen ini mendefinisikan target dan desain yang harus diuji; tidak menyatakan bahwa pipeline, cache, GPU path, atau scheduler sudah tersedia.
- Performa DaVinci Resolve, Premiere Pro, Kdenlive, dan Concat tidak dapat dibandingkan langsung tanpa hardware, media, codec, project, dan setting yang sama.
- Proxy, GPU acceleration, dan cache bukan solusi universal. Bottleneck harus diukur pada stage yang tepat.
- Semua optimasi harus mempertahankan correctness, frame timing, audio sync, color/alpha behavior, dan final export quality.
