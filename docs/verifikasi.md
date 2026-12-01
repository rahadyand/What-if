# Verifikasi What If

## Verifikasi awal versi 1.0

Uji dilakukan dengan JDK 21.0.13 dan JavaFX 21.0.8 di Linux. Semua basis data pengujian terisolasi dan berisi data contoh. Peluncuran `./mvnw -Dwhatif.dataDir=… javafx:run` membuka jendela dan membuat basis data contoh pada direktori yang diberikan.

## Otomatis

`./mvnw clean verify` menjalankan 16 tes JUnit tanpa kegagalan. Tes mencakup dua metode agregasi, bobot relatif, kategori kosong, semua skor kosong atau dikeluarkan, nol eksplisit, bonus, batas huruf eksak, pembulatan skor aman, dan proyeksi dari skor yang ditampilkan. Kasus 49,5/50 dengan maksimum bebas 100 menghasilkan kebutuhan 73,65 pada target 82,1%. Tes juga memeriksa kondisi target sudah aman, tanpa baris bebas, kebutuhan di atas maksimum, dan validasi desimal.

Tes SQLite memeriksa mulai ulang, penghapusan berantai, penolakan penyimpanan atas snapshot lama, rollback setelah penyimpanan gagal, percobaan ulang memakai draf yang sama, serta keadaan aktual setelah perubahan simulasi, pemulihan, reset, dan pembukaan ulang.

Probe JavaFX di layar virtual X11 menjalankan alur tambah mata kuliah dan penilaian, pengaturan metode, tambah kategori dan pemblokiran penghapusan kategori berisi penilaian. Probe memicu kegagalan SQLite dengan trigger uji, memeriksa nama dan skor 0 masih ada di formulir, lalu menyimpan draf yang sama setelah trigger dilepas. Probe juga memeriksa pemilihan baris dan buka editor dengan Enter, sinkronisasi target, hilangnya saran ketika target tidak valid, perubahan metadata nilai bebas, penilaian hipotetis dan asumsi tetap, pengecualian dan pemulihan, pembatalan saat reset, keluar, pindah mata kuliah, dan permintaan tutup, serta kondisi aktual dan simulasi baru setelah jendela dimulai ulang.

## Tampilan dan skala

Antarmuka dirender pada 1366 × 768 dan 960 × 680. Skala keluaran JavaFX 1,25 diemulasikan di Linux pada ukuran logis 1090 × 600. Posisi tombol dalam jendela diperiksa pada skala tersebut. Inspeksi visual menggunakan tangkapan layar hasil render JavaFX. Fokus keyboard pada target dan tabel serta kejelasan status baris diperiksa. Kasus uji pengguna manusia dan verifikasi DPI Windows belum dilakukan.

JavaFX melaporkan judul dirender sebagai **Merriweather Bold (Bold)** dan teks isi sebagai **System Regular (Regular)**. Helvetica dan Arial tidak tersedia di lingkungan uji. Rasio kontras token yang dihitung adalah 14,34:1 untuk teks utama pada putih, 5,55:1 untuk teks sekunder pada latar hangat, dan 6,55:1 untuk teks putih pada tombol utama.

| Kondisi | Tangkapan layar |
| --- | --- |
| Pembukaan awal dengan data kosong | [01-kosong.png](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/01-kosong.png) |
| Nilai aktual yang masih sementara | [02-aktual.png](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/02-aktual.png) |
| Target 82,1% dan saran 73,65 | [03-proyeksi.png](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/03-proyeksi.png) |
| Target ambigu dan hasil disembunyikan | [04-target-invalid.png](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/04-target-invalid.png) |
| Baris yang dikeluarkan tetap terlihat | [05-dikeluarkan.png](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/05-dikeluarkan.png) |
| Saran di atas maksimum pada 960 × 680 | [06-bonus-960x680.png](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/06-bonus-960x680.png) |
| Penghapusan kategori berisi penilaian diblokir | [07-kategori.png](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/07-kategori.png) |
| Formulir mempertahankan draf ketika simpan gagal | [08-simpan-gagal.png](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/08-simpan-gagal.png) |
| Skala JavaFX 125% | [09-skala-125.png](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/09-skala-125.png) |

## Batas verifikasi referensi

Drive `D:` tidak terpasang di workspace Linux. Laporan investigasi, koleksi tangkapan layar Power Planner, dan proyek Tutup Buku tidak tersedia untuk diperiksa. Kebijakan aplikasi diambil dari keputusan pada spesifikasi implementasi dan diuji secara independen. Perilaku Power Planner, versi dependensi lama, dan kasus pembulatan integer multi-kategori Power Planner belum bisa diverifikasi di lingkungan ini.

## Audit lanjutan dan persiapan paket Windows

Arsip sumber lolos pemeriksaan ZIP. Git bundle memuat riwayat lengkap hingga `d42fbef1bdefa6bfb70d4dd3b1b6a6d508f1cab1`, sama dengan commit awal workspace. Proyek lokal digunakan langsung tanpa ekstraksi menimpa berkas.

| Keputusan produk | Hasil tinjauan kode dan tes sumber |
| --- | --- |
| Bobot relatif dan dua agregasi | Bobot kategori peserta dinormalisasi. Di dalamnya, porsi dihitung dari maksimum penilaian atau dibagi sama rata sesuai metode. |
| Kosong, nol, dan pengecualian | Skor kosong diabaikan pada hasil aktual. Nol tetap dievaluasi. Hasil simulasi memakai baris bebas untuk proyeksi dan mengabaikan baris yang dikeluarkan. |
| Override, pemulihan, dan penyimpanan | Simulasi menyimpan salinan kerja, asumsi, dan pengecualian di memori. Penyimpanan aktual terpisah. Pemulihan, reset, dan keluar diuji terhadap basis data sementara. |
| Proyeksi dan klasifikasi | Rasio bersama dihitung eksak. Saran skor dibulatkan ke atas dan dipakai untuk menghitung ulang proyeksi. Huruf memakai nilai eksak. Saran di atas maksimum memperlihatkan kebutuhan bonus. |
| Parser dan data setelah restart | Koma dan titik menghasilkan desimal yang sama. Masukan ambigu ditolak. Tes restart SQLite sekarang menggunakan subfolder dengan spasi. |

`./mvnw clean verify` lulus dengan 16 tes sumber di Linux. POM dan versi dependensi runtime tetap sama. Maven menyelesaikan artefak JavaFX dengan classifier `win`. Header PE `glass.dll` pada JavaFX dan `sqlitejdbc.dll` pada SQLite JDBC diperiksa sebagai x64. Script PowerShell Windows lolos parsing pada PowerShell 7.4 dan berhenti pada pemeriksaan platform ketika dijalankan di Linux.

**Uji paket Linux.** Adaptasi alur yang sama untuk Linux membuat app-image dengan JDK 21 beserta ZIP, notis lisensi, dan manifest hash. Hash ZIP serta manifest berkas hasil ekstraksi cocok. Launcher hasil ekstraksi berjalan dari folder berspasi dengan `JAVA_HOME` dilepas dan PATH kosong dari executable Java maupun Maven. Uji menggunakan basis data demo terisolasi. Pada 1366 × 768, launcher membuka layar kosong, menyimpan data, memproyeksikan 82,1% dengan saran 73,65, menyembunyikan hasil untuk target ambigu, dan menampilkan kebutuhan bonus. Pengecualian, penyertaan kembali, pembatalan konfirmasi, serta penutupan dan pembukaan ulang berhasil. Setelah buka ulang, nilai Kuis tetap 49,5, nilai Ujian tetap kosong, dan target What If kembali ke 85%. Log launcher melaporkan Merriweather Bold dan System Regular. [Tangkapan layar app-image Linux](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/10-linux-app-image.png)

**Pemeriksaan yang tertahan.** Drive `D:` dan bukti investigasi tetap tidak terpasang. Pengujian Windows native, font Windows, DPI Windows, pembuatan Windows app-image, dan pengujian EXE hasil ekstraksi masih tertahan karena sesi ini tidak menyediakan host Windows. Langkah build dan verifikasi Windows tersedia di [panduan app-image](kemas-windows.md).

## Kelayakan, persentase, dan skenario tersimpan

`./mvnw clean verify` lulus dengan 26 tes JUnit pada JDK 21.0.13 dan JavaFX 21.0.8. Uji kelayakan mencakup kedua metode agregasi, batas eksak dan selisih sangat kecil, skor bonus aktual, asumsi tetap di atas maksimum, nilai bebas dengan maksimum pecahan, kategori kosong, seluruh baris dikeluarkan, dan kebutuhan 135/100 untuk target 85% dengan maksimum 76,25%. Nilai sementara 80% diuji terpisah dari kontribusi 24 poin persentase dan bobot terwakili 30%.

Uji SQLite memakai basis data sementara. Uji memastikan total 99,99% dan 100,01% ditolak, draf 100% disimpan atomik, penilaian dan mata kuliah lain tetap utuh, serta konfigurasi lama dipertahankan sampai persetujuan. Skema lama diuji dengan bobot 2:1, termasuk selisih hasil akibat pembulatan. Kegagalan migrasi diuji tanpa mengubah versi atau menghapus data. Uji skenario mencakup beberapa skenario, isolasi antar mata kuliah, salinan independen, penyimpanan ulang, override dan pengecualian, penghitungan ulang, pembaruan data dasar dengan konflik, restart, serta kegagalan simpan yang dapat diulang.

Probe antarmuka JavaFX berjalan pada desktop virtual Linux dalam ukuran 1366 × 768 dan 960 × 650. Probe menguji editor bobot dan validasi total, alur target tak tercapai, penyimpanan dari dialog perpindahan, kegagalan lalu percobaan ulang simpan, buka skenario, salin, bandingkan, pembatalan perpindahan skenario dan penutupan, buang perubahan, reset, baca ulang snapshot historis, pembaruan data dasar sebagai draf, dan pembukaan ulang aplikasi. Basis data demo lama diperiksa terpisah dalam mode baca saja. Merriweather Bold dan System Regular terdeteksi sebagai font judul dan isi di lingkungan uji. Uji pengguna manusia dan Windows native/DPI belum dilakukan untuk perubahan ini.

| Kondisi | Tangkapan layar |
| --- | --- |
| Workspace kosong | [11-kosong.png](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/11-kosong.png) |
| Draf bobot 99,99% | [12-bobot-invalid.png](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/12-bobot-invalid.png) |
| Nilai sementara dan kontribusi | [13-nilai-sementara.png](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/13-nilai-sementara.png) |
| Target 85% dan maksimum 76,25% | [14-target-tidak-tercapai.png](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/14-target-tidak-tercapai.png) |
| Draf belum disimpan | [15-skenario-diubah.png](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/15-skenario-diubah.png) |
| Skenario tersimpan | [16-skenario-tersimpan.png](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/16-skenario-tersimpan.png) |
| Perbandingan skenario | [17-bandingkan.png](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/17-bandingkan.png) |
| Data dasar lama pada 960 × 650 | [18-data-dasar-lama-960x650.png](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/18-data-dasar-lama-960x650.png) |

## Preset kategori dan saran penilaian

`./mvnw clean verify` lulus dengan 29 tes. Tes tambahan mencakup bobot aktif tepat 100%, kategori kustom, penolakan bobot kosong atau nonpositif, selisih pada 99,99% dan 100,01%, kecocokan kata/frasa utuh, alias Projek/Project, serta nama ambigu dan kategori nonaktif. Tes SQLite memeriksa penilaian bernama UTS yang disimpan dengan UUID UAS, perlindungan kategori yang masih digunakan, data mata kuliah lama, dan hasil skenario tersimpan ketika bobot aktual berubah.

Probe JavaFX memakai basis data sementara di desktop virtual Linux. Pada 1366 × 768, probe menambahkan mata kuliah dengan tiga preset aktif dan satu kategori kustom, melihat kekurangan dan kelebihan bobot, lalu menyimpan pada 100%. Editor menyarankan UTS, membiarkan pilihan kosong untuk nama ambigu, nama tanpa kecocokan, atau kecocokan dengan kategori nonaktif, dan menampilkan pesan ketika pengguna memilih UAS. Skor 80/100 pada kategori UAS berbobot 30% menyumbang 24 poin persentase di Nilai Aktual. What If juga menghitung batas 24% pada konfigurasi yang sama. Probe memeriksa saran penilaian hipotetis, penjelasan metode rata-rata persentase, pilihan manual saat nama diubah, pemblokiran penonaktifan, dan data saat aplikasi dibuka lagi pada 960 × 650. Pengujian Windows native dan DPI Windows belum dilakukan untuk perubahan ini.

[Editor preset dan total bobot](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/19-preset-kategori.png) · [Editor penilaian dengan pilihan manual](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/20-saran-kategori-konflik.png)

## Ringkasan target, tabel ringkas, dan nama mata kuliah

`./mvnw clean verify` lulus dengan 32 tes pada JDK 21. Fixture independen memakai Tugas 50% dengan nilai 80, UTS 25% dengan nilai 45, serta UAS 25% dengan maksimum 100.

| Pemeriksaan | Hasil |
| --- | --- |
| UAS 80/100 | 71,25% (B) |
| UAS 100/100 | 76,25% (B+), maksimum dalam batas normal |
| Target B (70%) | Perlu 75/100 |
| Target B+ (75%) | Perlu 95/100 |
| Target A- (80%) | Perlu 115/100 dan di luar batas normal |
| Target A (85%) | Kolom Diperlukan menampilkan 100 (+35 bonus). Kebutuhan matematis 135/100 dan kekurangan akhir 8,75 poin persentase. |
| Target sama dengan maksimum 76,25% | Dapat dicapai dengan 100/100 |
| Beberapa penilaian bebas | Semua skor yang disarankan memakai satu persentase bersama sebelum pembulatan. Tes memeriksa bahwa satu skor saja dapat gagal memenuhi target. |

Probe JavaFX di Linux memakai basis data sementara. Pada 1366 × 768, probe menguji ganti nama, penolakan nama kosong, kegagalan simpan yang tetap menahan isian, dan konsistensi skenario setelah buka ulang. Penilaian, kategori, dan bobot tetap terhubung ke UUID mata kuliah yang sama. Probe juga menguji bobot 99,99% yang ditolak di editor, target invalid, semua ambang dari model Grade, dan pemilihan dua alternatif di ringkasan tanpa mengganggu draf. Untuk 0, 3 dan 11 penilaian, probe memeriksa tinggi tabel terhadap header yang dirender serta batas delapan baris. Pada 960 × 650, gulir halaman mencapai ringkasan, tabel dengan 11 penilaian memiliki gulir sendiri, dan tombol Enter membuka editor penilaian terpilih. Windows native dan DPI Windows belum diuji untuk revisi ini.

[Tabel dan kebutuhan bonus](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/21-target-dan-tabel-ringkas.png) · [Ringkasan per huruf](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/22-ringkasan-per-huruf.png) · [Perbandingan di ringkasan](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/24-bandingkan-di-ringkasan.png) · [Ringkasan pada 960 × 650](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/25-ringkasan-ukuran-kecil.png) · [Delapan baris terlihat dari sebelas](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/26-tabel-sebelas-baris.png)

## Logo dan saran nama simulasi

`clean verify` lulus dengan 34 tes di Java 21. Regresi memeriksa kecocokan batas huruf yang tepat, persentase desimal, dan penyimpanan skenario bernama sama sebagai catatan terpisah. JAR memuat SVG asli dan PNG transparan berukuran 1060 × 360 piksel. SVG cocok byte demi byte dengan lampiran.

Aplikasi JavaFX dijalankan pada Linux dengan layar virtual dan basis data demo terisolasi. Logo tampil sekali, proporsional, dan tanpa terpotong pada 1366 × 768 dan 960 × 650. Gambar memiliki nama aksesibel “What If”. Runtime melaporkan Merriweather Bold untuk judul dan System Regular untuk teks isi.

Dialog otomatis memfokuskan dan menyeleksi `Target A-` pada 80% serta `Target 84,5%` pada 84,5%. Saran huruf langsung bisa disimpan. Nama kosong ditolak. Kegagalan SQLite yang dipicu dalam pengujian mempertahankan nama `Proyeksi Desimal` dan penyimpanan ulang berhasil. Batal mempertahankan target draf tanpa membuat skenario baru. Memperbarui target skenario lama mempertahankan nama dan identitasnya. Nama pilihan serta target baru dapat dibuka kembali setelah aplikasi dimulai ulang. Nilai aktual demo tetap 80. Pemeriksaan ini dilakukan pada Linux.

| Kondisi | Tangkapan layar |
| --- | --- |
| Nilai aktual dan logo pada 1366 × 768 | [Lihat tampilan desktop](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/27-logo-desktop.png) |
| Saran berdasarkan batas huruf | [Lihat dialog Target A-](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/28-nama-target-huruf.png) |
| Saran berdasarkan target desimal | [Lihat dialog Target 84,5%](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/29-nama-target-desimal.png) |
| Skenario dibuka kembali pada 960 × 650 | [Lihat tampilan jendela kecil](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/30-logo-jendela-kecil.png) |

## Kartu target dan tabel huruf yang ringkas

Maven `clean verify` lulus dengan 36 tes pada Java 21. Regresi memakai Tugas berbobot 70% dengan skor 50/70 serta UAS berbobot 30% dengan maksimum 100. Target B (70%) memerlukan 66,67/100. Pada perhitungan yang sama, 66/100 menghasilkan 69,8% dan 67/100 menghasilkan 70,1%. Maksimum normal 80% (A−) tercapai dengan UAS 100/100. Target A (85%) memerlukan 116,67/100 dan melampaui batas normal. Tes tambahan memeriksa batas maksimum pecahan agar saran bilangan bulat tidak melewatinya.

Aplikasi JavaFX diuji dengan basis data demo terisolasi pada Linux, di jendela 1366 × 768 dan 960 × 650. Perubahan target dan pembukaan skenario tersimpan memperbarui kartu beserta kebutuhan per huruf. Diperiksa juga kombinasi dua skor bebas, target tidak valid, skenario tanpa penilaian yang disertakan, serta hasil tetap yang memenuhi atau belum memenuhi target. Kontrol **Lihat Semua Target** dan **Tampilkan Lebih Sedikit** mengubah jumlah baris dari empat ke delapan dan kembali ke empat. Target, pilihan skenario, nilai aktual, dan skenario tersimpan tetap sama sesudah penggunaan kontrol.

| Kondisi | Tangkapan layar |
| --- | --- |
| Sebelum, target B pada fixture yang sama | [Tampilan lama pada 1366 × 768](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/31-target-sebelum.png) |
| Sesudah, target B dan saran bersyarat 67/100 | [Kartu dan tabel baru pada 1366 × 768](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/32-target-sesudah.png) |
| Target A di atas maksimum normal | [Penjelasan skor tambahan](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/33-target-di-luar-batas.png) |
| Skenario dengan dua skor bebas | [Kombinasi pada 960 × 650](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/34-target-kombinasi-960x650.png) |

## Batas skor pada target yang tidak dapat dicapai

Maven `clean verify` lulus dengan 37 tes pada Java 21. Dengan 50 poin persentase tetap dan UAS berbobot 30%, solver tetap menghitung kebutuhan A sebesar 116,67/100 dengan hasil akhir tertinggi 80% (A−) dan kekurangan 5 poin persentase. Ringkasan, Target per Huruf, dan Diperlukan menampilkan batas 100/100 sebagai **Maksimum** untuk A. Target A− tepat di batas dan menampilkan **100/100 · Minimum**. Target B+ menampilkan **83,34/100 · Minimum**. Regresi juga memeriksa batas 40/40 dan tanda kosong untuk skor tanpa rekomendasi.

Aplikasi JavaFX dijalankan pada Linux dengan basis data demo terisolasi. Tiga bagian diperiksa pada 1366 × 768 dan 960 × 650 saat target serta skenario berubah. Kolom Diperlukan dan judul numerik diperiksa hingga 880 × 590. Skenario dengan dua skor bebas memakai maksimum masing-masing pada target yang tidak dapat dicapai dan tetap menampilkan penjelasan kombinasi untuk target yang bisa dicapai. Asumsi tetap 110 terbaca sesuai nilai yang disimpan.

- [Target A dan A−, dengan Ringkasan dan Diperlukan pada layar yang sama](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/35-batas-maksimum-dan-minimum.png)
- [Skenario dengan batas 40/40 pada 960 × 650](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/36-batas-40-poin-960x650.png)

## Tahap 1 — Fondasi Akademik

Maven `clean verify` pada Java 21 lulus dengan 40 tes. Cakupan mencakup migrasi SQLite dari skema lama, pengembalian transaksi pada migrasi yang gagal, SKS di atas 6, validasi kedua angka kehadiran, dan pemindahan mata kuliah. Tes migrasi versi 1 memeriksa bahwa versi 2 memuat data akademik lama sebagai kosong serta mempertahankan ID, bobot, nilai aktual, dan byte snapshot skenario.

Aplikasi JavaFX diperiksa pada Linux menggunakan dua basis data terisolasi. Basis data kosong membuka Dashboard dan menampilkan tindakan untuk membuat semester. Dua semester dibuat, satu diedit dan dijadikan aktif, lalu semester lain dibuka via keyboard tanpa mengganti semester aktif. Grup dilipat dan dibuka kembali via keyboard. Form **Tambah mata kuliah** dari grup memilih semester terkait. SKS 8 dapat disimpan, kehadiran 0/0 dan 5/6 ditampilkan sesuai data, dan formulir menolak jumlah hadir yang melebihi pertemuan.

Mata kuliah dipindahkan sambil mempertahankan nilai UTS 75, kategori, dan skenario tersimpan dengan target 75. Dashboard menampilkan dua mata kuliah dengan total tercatat 8 SKS dan menandai satu mata kuliah tanpa SKS. Pintasan Nilai Aktual dan What If membuka mata kuliah yang sesuai. Pembatalan perpindahan menjaga draf What If. Setelah aplikasi dibuka ulang, semester aktif dan grupnya kembali terbuka serta data mata kuliah tetap tersedia. Tata letak diperiksa pada 1366 × 768 dan 960 × 650.

Pada basis data sintetis versi 1, startup menampilkan **Belum dikelompokkan**. Nilai kuis lama 8,5/10 serta pengaturan mata kuliah dapat dibuka. Semester, SKS, dan kehadiran masih kosong.

| Kondisi | Bukti |
| --- | --- |
| Startup basis data kosong | [Dashboard kosong](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/37-dashboard-kosong.png) |
| Semester aktif, total, dan pintasan | [Dashboard 1366 × 768](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/38-dashboard-semester-aktif.png) |
| Pemindahan semester, SKS, dan kehadiran | [Pengaturan mata kuliah](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/39-pengaturan-sks-dan-kehadiran.png) |
| Startup ulang dengan semester aktif | [Dashboard 960 × 650](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/40-dashboard-960x650.png) |
| Startup setelah migrasi skema 1 | [Belum dikelompokkan](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/41-dashboard-migrasi.png) |

## Tahap 2 — Nilai Final, IP, dan IPK Aktual

Maven `clean verify` pada Java 21 lulus dengan 45 tes di Linux. Basis data sementara dari skema Tahap 1 dimigrasikan secara transaksional ke versi 3. Tes memeriksa semester aktif, SKS, kehadiran, nilai aktual, dan byte snapshot versi 1, serta memastikan data lama mulai tanpa nilai final. Regresi juga mencakup nilai E yang sah, SKS dan semester yang kosong, semester kosong, pemindahan mata kuliah, tinjauan calon pengulangan, batas persentase eksak, dan validasi skala.

| Fixture | Perhitungan | Tampilan |
| --- | --- | --- |
| A untuk 3 SKS, B untuk 2 SKS, A− untuk 3 SKS | (12 + 6 + 11,10) ÷ 8 | **IP Semester Final 3,64** |
| A dan B masing-masing 3 SKS dalam semester 12 SKS | (12 + 9) ÷ 6 | **IP dari nilai final sejauh ini 3,50 · 6 dari 12 SKS** |
| Gabungan kedua semester | (29,10 + 21,00) ÷ 14 | **IPK Aktual 3,58 · 14 SKS masuk** |

JavaFX diperiksa pada 1366 × 768 dan 960 × 650 dengan basis data uji. Perhitungan yang lengkap tampil belum final sampai dikonfirmasi. Nilai resmi B dari mata kuliah dengan penilaian kosong bertahan sesudah skala berubah dan aplikasi dibuka kembali. Penolakan batas duplikat, perubahan skala, perubahan bobot, pembatalan tinjauan, pilihan mempertahankan nilai, serta pembaruan eksplisit diperiksa. Kegagalan simpan yang dipicu pada SQLite mempertahankan hasil lama dan pilihan dalam dialog. Menyimpan ulang mengubah IP/IPK sesuai nilai final baru.

What If baru memakai target dari skala aktif. Skenario lama tetap menampilkan nilai dan target dengan skala historis. Rincian IPK menampilkan kontribusi dari semester yang belum lengkap. Calon mata kuliah berulang baru terhitung setelah dipilih secara eksplisit. Pemindahan mata kuliah mengubah IP semester yang bersangkutan dan mempertahankan kontribusi IPK.

- [IP Semester Final 3,64](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/42-ip-semester-final.png)
- [Pratinjau nilai resmi](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/43-finalisasi-resmi.png)
- [IP 3,50 dengan cakupan 6 dari 12 SKS](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/44-ip-sejauh-ini.png)
- [Rincian kontribusi IPK](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/45-rincian-ipk.png)
- [Tinjau ulang dari jendela 960 × 650](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/46-tinjau-final-960x650.png)
- [Dashboard 960 × 650 setelah pembaruan](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/47-ip-ipk-960x650.png)
- [Pengaturan skala nilai](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/48-pengaturan-skala.png)

## Tahap 3 — Proyeksi Dashboard dan batas 24 SKS

`clean verify` dengan Java 21 lulus dengan 50 tes di Linux. Basis data terisolasi memverifikasi migrasi skema 3 ke 4 dengan semester lama berisi 27 SKS. Kehadiran, penilaian, nilai final, serta byte snapshot tetap utuh. Tes mencakup pemilihan lintas mata kuliah yang ditolak, snapshot rusak atau terhapus, skenario lama atau di luar batas normal, nilai final yang diutamakan, dan pemisahan pilihan tinjauan aktual serta proyeksi.

| Indikator | Kontribusi yang dipakai | Tampilan |
| --- | --- | --- |
| IP dari nilai final sejauh ini | 21,00 ÷ 6 SKS | **3,50 · 6 dari 12 SKS** |
| IPK Aktual | (29,10 + 21,00) ÷ 14 SKS | **3,58** |
| IP Semester Proyeksi | (21,00 + 9,90 + 12,00) ÷ 12 SKS | **3,58** |
| IPK Proyeksi | (29,10 + 42,90) ÷ 20 SKS | **3,60** |

JavaFX diperiksa pada 1366 × 768 dan 960 × 650 dengan basis data demo. Skenario dengan target 75% dan skor efektif 86% tampil sebagai A. Mengganti skenario B+ menjadi A− mengubah proyeksi menjadi 3,68 dan 3,66. IP dan IPK Aktual tetap 3,50 dan 3,58. Skenario hanya terhitung setelah dipilih. Pilihan dapat dikosongkan, dipulihkan setelah restart, dan ditangani ketika skenario dihapus. Penyegaran eksplisit skenario lama memperbarui proyeksi setelah disimpan. Mata kuliah di luar cakupan dan sumber final terlihat dalam rincian. Tinjauan pengulangan proyeksi tidak mengubah keputusan aktual.

Form penambahan, pengaturan SKS, dan pemindahan menerima hasil akhir 24 serta menolak 25. Tes penyimpanan memeriksa aturan yang sama, termasuk penurunan semester lama dari 27 ke 26, penolakan kenaikan kembali, dan penyimpanan perubahan nama pada semester yang melampaui batas.

- [Dashboard dengan IP dan IPK aktual maupun proyeksi](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/49-dashboard-proyeksi.png)
- [Kontribusi dan mata kuliah belum final di luar cakupan](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/50-rincian-proyeksi-ipk.png)
- [Dashboard pada 960 × 650](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/51-dashboard-proyeksi-960x650.png)
- [Penolakan 25 SKS dan input yang bisa dikoreksi](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/52-validasi-25-sks.png)
- [Semester dengan 24/24 SKS](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/53-semester-24-sks.png)
- [Status skenario per mata kuliah](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/54-pilihan-skenario-per-mata-kuliah.png)

## Tahap 4 — Rencana Target IP dan IPK

`clean verify` dengan Java 21 lulus dengan 55 tes di Linux. Fixture memakai 29,10 kontribusi berbobot dari 8 SKS sebelumnya, serta empat mata kuliah semester yang dilihat masing-masing 3 SKS. Nilai final A dan B menyumbang 21,00 di semester tersebut.

| Uji | Hasil |
| --- | --- |
| Target IP 3,50 | **Bisa Dicapai**. Saran B dan A pada dua mata kuliah tersisa memberi 42,00 ÷ 12 = **3,50**. |
| Target IP 3,76 | **Tidak Dapat Dicapai**. Batas 45,00 ÷ 12 = **3,75**. Kurang **0,01 poin IP**. |
| Target IPK 3,71 | **Tidak Dapat Dicapai**. Batas eksak 74,10 ÷ 20 = **3,705**, ditampilkan sebagai **3,71**. Kurang **0,005 poin IPK**. |
| Satu mata kuliah dibatasi hasil normal 78% | Huruf B+ menyumbang 9,90 untuk 3 SKS. Batas IP menjadi **42,90 ÷ 12**. |
| Skala kustom dengan nilai huruf dan angka mutu berurutan berbeda | Planner memilih opsi yang mencapai 5,00 angka mutu pada 70%, sekaligus mengevaluasi hasil saat penilaian bebas mendapat maksimum. |

JavaFX diperiksa pada 1366 × 768 dan 960 × 650 dengan basis data demo. Pengujian membuka kedua mode, memasukkan koma dan titik, mengoreksi input di atas batas skala, memeriksa **Sudah Memenuhi** setelah sumber awal lengkap, dan menyelesaikan hambatan SKS, skenario lama, serta pengulangan. Rekomendasi dibuka di What If sebagai draf baru. Batal keluar menjaga draf dan membuang draf mengembalikan pengguna ke Dashboard. Perbandingan sebelum dan sesudah memastikan mata kuliah, nilai final, skenario, serta pilihan Dashboard tetap sama ketika hanya merencanakan. Pilihan pengulangan dan pengganti sumber dalam dialog juga tidak tersimpan.

- [Aksi planner pada Dashboard](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/55-dashboard-aksi-planner.png)
- [Target IP 3,50 dan batas 3,75](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/56-target-ip-350.png)
- [Rekomendasi B dan A](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/57-kombinasi-ip-350.png)
- [Batas IPK 3,705 pada jendela 960 × 650](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/58-batas-ipk-3705.png)
- [Tinjauan skenario lama dan pengganti sumber untuk sesi](https://github.com/rahadyand/What-if/blob/dadd3b7b4f8796b63a5e509008b1d2f31082894b/docs/screenshots/59-skenario-lama-planner.png)
