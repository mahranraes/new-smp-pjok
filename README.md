# PJOK Guru SMP – proyek APK

Isi: folder `www` (aplikasi), konfigurasi Capacitor, ikon logo PJOK SMP, dan workflow GitHub Actions.

## Cara membuat APK lewat GitHub (tanpa Android Studio)
1. Buat repositori baru di GitHub (boleh privat).
2. Unggah **seluruh isi** folder ini (termasuk folder `.github`, `www`, `assets`) ke cabang `main`.
3. Buka tab **Actions** → pilih **Build APK PJOK Guru SMP** → **Run workflow**. (Workflow juga jalan otomatis setiap ada push.)
4. Tunggu sekitar 5–10 menit. Setelah hijau, buka run tersebut dan unduh artefak **PJOK-Guru-SMP-apk** (berisi `app-debug.apk`).
5. Pasang `app-debug.apk` di HP (izinkan "pasang dari sumber tidak dikenal").

## Catatan
- `appId` ada di `capacitor.config.json` (`id.mhrnki.pjoksmp`); sengaja berbeda dari aplikasi SMA/SMK dan SD.
- APK bertanda tangan debug, cukup untuk dipasang langsung. Untuk Play Store diperlukan APK/AAB rilis bertanda tangan sendiri.
- Memperbarui isi aplikasi: ganti file di `www`, push ulang, jalankan workflow lagi.

## Fitur pengingat
Menu "Jadwal & Pengingat": input kelas, hari, dan jam ke-; beranda menampilkan jadwal hari ini dan pengingat sebelum mengajar. Notifikasi HP memakai plugin @capacitor/local-notifications (aktifkan lewat tombol di menu tersebut pada APK). Nilai awal 1 JP = 40 menit (dapat diubah).

## Isi v1.0
- Bahan: *MASTER ENSIKLOPEDIA PJOK SMP VII–IX (revisi audit 81 modul)*: panduan, CP Fase D, katalog materi, ATP, template modul, bank asesmen dan rubrik, bank soal, administrasi guru, 14 ensiklopedia materi (III-A s.d. III-N), atlas visual, dan 81 modul ajar operasional.
- Kelas VII, VIII, dan IX (Fase D): masing-masing 27 topik materi yang terhubung ke modul ajar master, dengan TP, ATP, Prota, dan Promes mingguan.
- Generator modul ajar (otomatis atau manual), LKPD rinci dengan galeri gambar, jurnal dengan referensi isian; skenario pembelajaran alternatif; presensi; nilai; KKG/MGMP; peran tambahan; ekspor PDF/Word/Excel.
- Prota/Promes memakai asumsi 18 minggu efektif per semester dan JP per minggu yang dapat diubah di halaman Prota & Prosem (1 JP = 40 menit).

## Pembaruan v1.1 – struktur disamakan dengan proyek SD
Fitur yang sebelumnya hanya ada di proyek SD kini juga ada di proyek SMP:
- Ikon tutup aplikasi berbentuk X (✕); beranda menampilkan sapaan "Selamat datang," terpisah dari nama profil, dengan ukuran huruf nama menyesuaikan panjang nama.
- Kutipan penyemangat harian di beranda (bisa memilih kutipan lain, menulis sendiri, atau kembali otomatis).
- Menu baru **Kesehatan & IMT** (juga ringkasannya di Beranda, menggantikan Pustaka Olahraga):
  - **IMT & Target Guru**: IMT dari BB, TB, dan usia; rentang BB normal; kebutuhan energi; target naik/turun BB; grafik riwayat BB.
  - **IMT Siswa**: hitung cepat atau satu kelas sekaligus, memakai IMT menurut umur WHO 2007 (5–19 tahun) dengan kategori Permenkes 2/2020, grafik sebaran status gizi, dan cetak rekap kelas.
  - **Saran Latihan** untuk berbagai keluhan guru, **Air Minum** (target harian, penghitung gelas, grafik 7 hari).
  - Tab **Yoga** (43 gerakan, 3 level), **Workout** (83 gerakan, 5 tujuan × 3 level), dan **Meditasi** (15 latihan, timer berlonceng, cek suasana hati), lengkap dengan timer interval dan catatan latihan (berkas baru `www/latihan.js`).
- Beranda: grafik hasil latihan, minum air, dan suasana hati; tema **Otomatis / Cerah / Gelap** (tombol 🌓 di pojok kanan atas).
- Fitur Pustaka Olahraga (ebook singkat) dihapus dari beranda, sama seperti proyek SD. Hasil skrining kesehatan bersifat edukasi, bukan diagnosis.
- Cache offline diperbarui (`pjok-smp-v2`).

## Pembaruan v1.2 – Permainan & Olahraga Tradisional Banjar/Nusantara
- Kelompok materi baru **"Permainan dan olahraga tradisional"** berisi 10 materi yang dapat dipilih di **kelas VII, VIII, dan IX** (VII-28–37, VIII-28–37, IX-28–37): Balogo, Hadang/Asinan, Kasti kontekstual, Bagasing, Terompah panjang, Egrang (modifikasi aman), Tarik tambang (modifikasi aman), Bentengan, Engklek, dan Lari balok.
- 10 modul ajar lengkap (`BJR01`–`BJR10`) di menu Master: konteks budaya, tujuan, langkah per pertemuan, diferensiasi, keselamatan, asesmen, LKPD, remedial/pengayaan, ditambah tabel penyesuaian lintas kelas VII/VIII/IX dan anjuran kegiatan budaya (wawancara narasumber).
- Bagian referensi baru "L · Permainan dan olahraga tradisional Banjar": pengantar, peta program/ATP, bank asesmen, jurnal refleksi, dan panduan validasi budaya.
- Materi baru terhubung ke generator modul ajar, skenario, LKPD, dan rubrik seperti materi lain. Cache offline: `pjok-smp-v3`.
- Catatan: rincian istilah dan aturan lokal perlu divalidasi kepada pelaku budaya setempat.
