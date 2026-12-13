---
title: Kebijakan Privasi RYTM
lang: id
---

# Kebijakan Privasi RYTM

**Tanggal berlaku:** [TANGGAL BERLAKU, mis. 1 Januari 2027]
**Aplikasi:** RYTM (Android, paket `com.rytm.paceframe`)
**Pengembang:** [NAMA RESMI PENGEMBANG, sesuai di Google Play]
**Kontak:** [EMAIL KONTAK – PLACEHOLDER, ganti sebelum dipublikasikan]

*English: [RYTM Privacy Policy](privacy-policy)*

RYTM membantu kamu menaruh statistik dan rute lari, sepeda, atau hiking di atas foto lalu mengekspornya jadi gambar. RYTM dibuat untuk bekerja di ponselmu. **RYTM tidak punya server sendiri: data lari, foto, gaya tersimpan, nama, dan email kamu tidak dikirim ke kami.** Satu-satunya data yang keluar dari ponsel karena RYTM dijelaskan di bagian 3, dan sebagian besar bisa kamu matikan.

Jika ada perbedaan antara versi ini dan versi bahasa Inggris, versi bahasa Inggris yang berlaku. [HAPUS kalimat ini jika ingin versi Indonesia setara.]

## 1. Ringkasan

| Data | Ke mana perginya | Bisa dimatikan? |
|---|---|---|
| Aktivitas dari Health Connect (rute, jarak, durasi, elevasi, judul, tanggal) | Tetap di ponsel, hanya di memori | Ya, putuskan di RYTM atau Health Connect |
| File .GPX dan lari yang diketik manual | Tetap di ponsel, hanya di memori | – |
| Foto dan logo yang kamu pilih | Tetap di ponsel | – |
| Nama dan email dari login Google | Tetap di ponsel | Ya, keluar atau "Hapus dataku" |
| Gaya tersimpan, favorit, pengaturan, logo | Di ponsel, plus cadangan akun Google milikmu (Android Auto Backup) | Ya, di pengaturan cadangan Android |
| Data penggunaan anonim dan laporan crash | Google Firebase (Analytics, Crashlytics) | Ya, Pengaturan → "Kirim data pemakaian dan crash" |
| Pembelian RYTM Pro | Google Play | – |

## 2. Data yang tetap di ponselmu

**Health Connect.** Jika kamu memilih menghubungkan Health Connect, RYTM meminta akses *hanya-baca* ke: sesi olahraga, rute olahraga, jarak, dan kenaikan elevasi. RYTM membaca aktivitas lari, sepeda, dan hiking 30 hari terakhir agar kamu bisa memilih satu untuk overlay. Rute sebuah aktivitas baru dibaca setelah kamu mengizinkannya di jendela izin Health Connect. RYTM tidak pernah menulis atau mengubah data Health Connect. Data aktivitas hanya disimpan di memori aplikasi selama dipakai, tidak disimpan ke file oleh RYTM, tidak ikut dicadangkan, tidak dikirim ke kami, tidak dikirim ke analitik, dan tidak dijual atau dibagikan ke siapa pun.

**File .GPX dan input manual.** File .GPX yang kamu impor dibaca di ponsel untuk membuat aktivitas. RYTM tidak mengunggahnya.

**Foto dan logo.** Foto latar yang kamu pilih lewat pemilih foto Android hanya dipakai untuk menggambar overlay. Logo yang kamu tambahkan disalin ke penyimpanan pribadi RYTM di ponsel supaya gaya tersimpanmu tetap berfungsi.

**Gambar yang diekspor.** Saat kamu menyimpan gambar, RYTM menulisnya ke galeri (Pictures/RYTM). Saat kamu menekan Bagikan, Instagram, atau TikTok, gambar diserahkan ke aplikasi pilihanmu, dan selanjutnya berlaku kebijakan privasi aplikasi itu. Gambar ekspor bisa memuat peta rute dan statistikmu, jadi cek dulu sebelum diunggah ke publik.

**Login Google.** Login memakai Credential Manager Android dan akun Google kamu. RYTM menerima nama dan email dari Google dan menyimpannya **hanya di ponselmu** untuk menampilkan profil dan levelmu. RYTM tidak mengirimnya ke server mana pun dan tidak memakainya untuk analitik.

**Gaya tersimpan dan preferensi.** Gaya overlay tersimpan, template favorit, bahasa, dan pengaturan lain disimpan di penyimpanan pribadi aplikasi.

## 3. Data yang keluar dari ponselmu

### 3.1 Android Auto Backup (akun Google milikmu)
Jika cadangan aktif di pengaturan ponsel, Android menyalin gaya tersimpan, favorit, pengaturan, dan logo RYTM ke akun Google milikmu (cadangan Google Drive) dan memulihkannya di ponsel baru. Ini dilakukan oleh Android, terikat ke akun Google kamu, dan tidak bisa kami akses. Nama/email login, aktivitas Health Connect, dan foto tidak ikut dicadangkan. [CEK: baru benar setelah versi "style-backup" dengan aturan cadangan dirilis – lihat catatan.]

### 3.2 Data penggunaan dan laporan crash (Google Firebase)
Untuk memahami fitur mana yang dipakai dan memperbaiki crash, RYTM memakai **Google Analytics for Firebase** dan **Firebase Crashlytics** dari Google sebagai penyedia layanan kami. Fitur ini **aktif secara bawaan** dan bisa kamu matikan kapan saja di **Pengaturan → Kirim data pemakaian dan crash**. Mematikannya menghentikan pengumpulan dan mengganti ID anonim dengan yang baru.

Yang dikirim:
- **Interaksi aplikasi:** layar yang dibuka, template yang dipilih, apakah aktivitas ditambahkan dari GPX atau manual, gambar diekspor (tujuan, template, rasio, transparan atau tidak), layar Pro dibuka, login terjadi (metode "google"), dan levelmu (guest, free, atau pro).
- **Peristiwa pembelian:** bahwa RYTM Pro dibeli; Google Analytics juga bisa mencatat ID produk dan harga pembelian dalam aplikasi.
- **Laporan crash:** stack trace, kondisi aplikasi saat crash (seperti layar dan template yang sedang dibuka), dan info perangkat (model, versi Android, versi aplikasi).
- **Pengenal:** ID instance aplikasi acak (Analytics), ID instalasi Firebase, dan ID instalasi Crashlytics. Ini bukan nama, email, atau ID iklanmu.
- **Perkiraan lokasi:** Google Analytics memperkirakan lokasi kasar (seperti negara atau kota) dari alamat IP perangkat. RYTM tidak mengumpulkan lokasi akuratmu untuk analitik.

Yang **tidak pernah** dikirim: data lari, rute, jarak, atau data Health Connect apa pun, foto atau logo, nama atau email, dan teks yang kamu ketik.

RYTM **tidak** mengumpulkan ID Iklan Android, tidak menampilkan iklan, dan tidak memakai data untuk iklan atau personalisasi. Data dienkripsi saat dikirim (HTTPS/TLS). Google memprosesnya berdasarkan [ketentuan pemrosesan data Firebase](https://firebase.google.com/terms/data-processing-terms) dan [kebijakan privasi Google](https://policies.google.com/privacy). Data Analytics disimpan selama [2 bulan / 14 bulan – PILIH, lihat catatan]; laporan crash Crashlytics disimpan paling lama 90 hari.

### 3.3 Pembelian (Google Play)
RYTM Pro adalah pembelian sekali bayar yang sepenuhnya ditangani Google Play Billing. Google memproses pembayaran; kami tidak pernah melihat kartu atau detail pembayaranmu. RYTM menanyakan ke Google Play apakah akunmu memiliki Pro agar bisa membukanya, termasuk di ponsel baru.

### 3.4 Rencana: cadangan Google Drive [BELUM ADA DI APLIKASI – hapus atau aktifkan bagian ini]
Versi mendatang mungkin memungkinkan pengguna yang login mencadangkan gaya tersimpan ke folder aplikasi tersembunyi di Google Drive **milik mereka sendiri** (appDataFolder). Hanya RYTM yang bisa melihat folder itu, data langsung dari ponselmu ke Drive-mu, dan kami tidak punya akses ke sana. Kamu akan ditanya sebelum fitur ini diaktifkan.

## 4. Bagaimana data dipakai
Hanya untuk menjalankan fitur yang kamu pakai, memahami penggunaan aplikasi secara agregat, dan memperbaiki crash. Kami tidak menjual data, tidak membagikannya ke pialang data, dan tidak memakai data Health Connect selain untuk menggambar overlay yang kamu minta.

## 5. Data Health Connect
Penggunaan informasi yang diterima RYTM dari Health Connect mematuhi [Kebijakan Izin Health Connect](https://support.google.com/googleplay/android-developer/answer/12991134), termasuk persyaratan Penggunaan Terbatas (Limited Use). Data Health Connect tidak dipakai untuk iklan, tidak dialihkan ke pihak ketiga, tidak dipakai untuk menilai kelayakan kredit atau pinjaman, dan tidak dibaca oleh manusia.

## 6. Pilihanmu dan penghapusan data
- **Hapus dataku** (Pengaturan) menghapus gaya tersimpan, favorit, logo, aktivitas yang dimuat, dan login dari ponsel, mengeluarkanmu dari akun, dan menghentikan sinkronisasi Health Connect oleh RYTM. (Izin Health Connect sendiri tetap aktif sampai kamu mencabutnya, lihat di bawah.) Fitur ini juga mengganti ID analitik dan membuang laporan crash yang belum terkirim. Pembelian Pro tetap terikat di akun Google Play-mu. Gambar yang sudah diekspor tetap ada di galeri.
- **Matikan data penggunaan dan laporan crash** di Pengaturan.
- **Cabut akses Health Connect** di RYTM (Putuskan) atau di aplikasi Health Connect.
- **Uninstall RYTM** untuk menghapus semua yang disimpannya di ponsel. Untuk menghapus salinan cadangan Android, hapus di pengaturan cadangan akun Google-mu.
- **Minta penghapusan data analitik/crash** yang kami simpan lewat Firebase dengan email ke [EMAIL KONTAK]. Lihat juga [halaman penghapusan data](delete-data).

Kamu juga punya hak sebagai subjek data menurut Undang-Undang No. 27 Tahun 2022 tentang Pelindungan Data Pribadi, termasuk hak mengakses, memperbaiki, dan meminta penghapusan data. Hubungi kami di email di atas.

## 7. Anak-anak
RYTM tidak ditujukan untuk anak di bawah 13 tahun [ATAU usia minimum di negaramu] dan kami tidak dengan sengaja mengumpulkan data dari mereka.

## 8. Keamanan
Data di ponsel disimpan di penyimpanan pribadi aplikasi RYTM yang dilindungi Android. Data yang dikirim ke layanan Google dienkripsi saat transit.

## 9. Perubahan
Jika kebijakan ini berubah, kami akan memperbarui tanggal berlaku di atas dan, untuk perubahan penting, memberi tahu di aplikasi.

## 10. Kontak
Pertanyaan atau permintaan: **[EMAIL KONTAK – PLACEHOLDER]**
