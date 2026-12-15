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

RYTM membantu kamu menaruh statistik dan rute lari, sepeda, atau hiking di atas foto lalu mengekspornya jadi gambar. Data olahraga, rute, foto, dan gambar ekspormu diproses **hanya di ponselmu**. Jika kamu login dengan Google, RYTM juga menyimpan akun kecil di cloud (Google Firebase) agar gaya tersimpan dan template favoritmu ikut pindah ke ponsel lain. Kamu bisa memakai RYTM tanpa login, dan kamu bisa menghapus akunmu dari dalam aplikasi kapan saja.

Jika ada perbedaan antara versi ini dan versi bahasa Inggris, versi bahasa Inggris yang berlaku. [HAPUS kalimat ini jika ingin versi Indonesia setara.]

## 1. Ringkasan

| Data | Ke mana perginya | Bisa dimatikan atau dihapus? |
|---|---|---|
| Aktivitas dari Health Connect (rute, jarak, durasi, elevasi, judul, tanggal) | Tetap di ponsel, hanya di memori | Ya, putuskan di RYTM atau Health Connect |
| File .GPX / .FIT / .TCX yang diimpor dan lari yang diketik manual | Tetap di ponsel (penyimpanan pribadi RYTM, tidak dicadangkan) | Ya, hapus aktivitasnya atau "Hapus dataku" |
| Foto dan logo yang kamu pilih | Tetap di ponsel | – |
| Gambar yang diekspor | Galerimu, atau aplikasi tujuan berbagi | Ya, di galeri |
| Akun Google: nama, email, link foto profil, ID akun | Akun cloud RYTM (Firebase Authentication + Cloud Firestore), **hanya jika kamu login** | Ya, Pengaturan → "Hapus akun dan dataku" |
| Gaya tersimpan, template favorit, pengaturan tema / bahasa / laporan pemakaian | Di ponsel; disinkronkan ke akun cloud RYTM jika login; juga di cadangan Android milikmu | Ya, hapus di aplikasi; pengaturan cadangan Android |
| Data penggunaan anonim dan laporan crash | Google Firebase (Analytics, Crashlytics) | Ya, Pengaturan → "Kirim data pemakaian dan crash" |
| Pembelian RYTM Pro | Google Play | – |

## 2. Data yang tetap di ponselmu

**Health Connect.** Jika kamu memilih menghubungkan Health Connect, RYTM meminta akses *hanya-baca* ke: sesi olahraga, rute olahraga, jarak, dan kenaikan elevasi. RYTM membaca aktivitas lari, sepeda, dan hiking 30 hari terakhir agar kamu bisa memilih satu untuk overlay. Rute sebuah aktivitas baru dibaca setelah kamu mengizinkannya di jendela izin Health Connect. RYTM tidak pernah menulis atau mengubah data Health Connect. Aktivitas Health Connect hanya disimpan di memori aplikasi selama dipakai dan dibaca ulang lain kali. RYTM tidak menyimpannya ke file, tidak ikut mencadangkannya, **tidak** mengunggahnya ke akun cloud RYTM atau server mana pun, tidak mengirimnya ke analitik, dan tidak menjual atau membagikannya ke siapa pun.

**File impor dan input manual.** File .GPX, .FIT, atau .TCX yang kamu impor (termasuk yang dikompres gzip) dibaca di ponsel untuk membuat aktivitas. Aktivitas hasilnya (judul, jenis olahraga, jarak, durasi, elevasi, waktu mulai, rute, dan titik track) dan lari yang kamu ketik manual disimpan di penyimpanan pribadi RYTM di ponsel, di folder yang tidak dicadangkan Android, supaya masih ada saat aplikasi dibuka lagi. Data ini tidak pernah diunggah.

**Foto dan logo.** Foto latar yang kamu pilih lewat pemilih foto Android hanya dipakai untuk menggambar overlay. Logo yang kamu tambahkan disalin ke penyimpanan pribadi RYTM di ponsel supaya gaya tersimpanmu tetap berfungsi. Logo **tidak** diunggah ke akun cloud RYTM.

**Gambar yang diekspor.** Saat kamu menyimpan gambar, RYTM menulisnya ke galeri (Pictures/RYTM). Saat kamu menekan Bagikan, Instagram, atau TikTok, gambar diserahkan ke aplikasi pilihanmu, dan selanjutnya berlaku kebijakan privasi aplikasi itu. Gambar ekspor bisa memuat peta rute dan statistikmu, jadi cek dulu sebelum diunggah ke publik.

## 3. Data yang keluar dari ponselmu

### 3.1 Akun RYTM (hanya jika kamu login dengan Google)
Login tidak wajib. Saat kamu login, Credential Manager Android memberi RYTM token login Google, lalu RYTM menukarnya ke **Firebase Authentication** untuk membuat akun RYTM-mu. Firebase adalah layanan Google yang kami pakai sebagai penyedia layanan. Setelah itu RYTM menyimpan dan menyinkronkan data berikut di **Cloud Firestore** (Google Cloud, region asia-southeast2 / Jakarta):

- **Akun dan profil:** ID akun unik (Firebase UID), nama Google, alamat email, link foto profil Google, serta waktu profil dibuat dan terakhir diperbarui.
- **Preferensi:** tema aplikasi, bahasa, dan apakah laporan pemakaian dan crash aktif.
- **Gaya tersimpan:** gaya overlay yang kamu simpan – tata letak, warna, font, posisi elemen, teks yang kamu ketik di gaya itu, dan nama gaya. Gambar logo tidak ikut.
- **Template favorit:** template bawaan mana yang kamu tandai sebagai favorit.

Ini membuat RYTM bisa memulihkan gaya dan favoritmu saat kamu login di ponsel lain. Firebase Authentication sendiri menyimpan ID akun, ID akun Google, nama, email, link foto, dan waktu login, dan Google bisa mencatat data teknis seperti alamat IP untuk keamanan dan pencegahan penyalahgunaan, seperti dijelaskan di [informasi privasi Firebase](https://firebase.google.com/support/privacy).

Aturan keamanan database hanya mengizinkan kamu sendiri, saat login ke akunmu, membaca atau mengubah data akunmu dari aplikasi. Kami (pengembang) bisa melihatnya di konsol Firebase untuk menjalankan dan mendukung layanan. Kami tidak menjualnya, tidak membagikannya ke pialang data, tidak memakainya untuk iklan, dan nama, email, serta ID akunmu **tidak** dikirim ke analitik.

Saat kamu menghapus gaya atau membatalkan favorit, perubahan itu disinkronkan ke ponselmu yang lain. Penanda "terhapus" kecil tanpa isi gaya disimpan di akunmu paling lama 30 hari agar semua ponsel tahu, lalu dihapus.

**Keluar (logout)** menghentikan sinkronisasi di ponsel itu, tetapi akun dan datanya tetap ada di cloud. Untuk menghapusnya, pakai **Hapus akun dan dataku** (bagian 6).

Google bisa memproses data ini di server di luar negaramu, dilindungi oleh [ketentuan pemrosesan data Firebase](https://firebase.google.com/terms/data-processing-terms).

### 3.2 Android Auto Backup (akun Google milikmu)
Jika cadangan aktif di pengaturan ponsel, Android menyalin gaya tersimpan, favorit, pengaturan, dan logo RYTM ke akun Google milikmu (cadangan Google Drive) dan memulihkannya di ponsel baru. Ini dilakukan oleh Android, terikat ke akun Google kamu, dan tidak bisa kami akses. Data login, aktivitas Health Connect, aktivitas impor, dan foto tidak ikut dicadangkan.

### 3.3 Data penggunaan dan laporan crash (Google Firebase)
Untuk memahami fitur mana yang dipakai dan memperbaiki crash, RYTM memakai **Google Analytics for Firebase** dan **Firebase Crashlytics** dari Google sebagai penyedia layanan kami. Fitur ini **aktif secara bawaan** dan bisa kamu matikan kapan saja di **Pengaturan → Kirim data pemakaian dan crash**. Mematikannya menghentikan pengumpulan.

Yang dikirim:
- **Interaksi aplikasi:** layar yang dibuka, template yang dipilih, apakah aktivitas ditambahkan dari file GPX/FIT/TCX atau manual, gambar diekspor (galeri atau bagikan, kualitas, template, rasio, transparan atau tidak), gaya dibagikan atau diimpor, layar Pro dibuka, login terjadi (metode "google"), dan levelmu (guest, free, atau pro).
- **Peristiwa pembelian:** bahwa RYTM Pro dibeli; Google Analytics juga bisa mencatat ID produk dan harga pembelian dalam aplikasi.
- **Laporan crash:** stack trace, kondisi aplikasi saat crash (seperti layar, template, dan level yang sedang aktif), dan info perangkat (model, versi Android, versi aplikasi).
- **Pengenal:** ID instance aplikasi acak (Analytics), ID instalasi Firebase, dan ID instalasi Crashlytics. Ini bukan nama, email, ID akun RYTM, atau ID iklanmu.
- **Perkiraan lokasi:** Google Analytics memperkirakan lokasi kasar (seperti negara atau kota) dari alamat IP perangkat. RYTM tidak mengumpulkan lokasi akuratmu untuk analitik.

Yang **tidak pernah** dikirim ke analitik atau laporan crash: data lari, rute, jarak, atau data Health Connect apa pun, foto atau logo, nama, email, atau ID akun, dan teks yang kamu ketik.

RYTM **tidak** mengumpulkan ID Iklan Android, tidak menampilkan iklan, dan tidak memakai data untuk iklan atau personalisasi. Data Analytics disimpan selama [2 bulan / 14 bulan – PILIH, lihat catatan]; laporan crash Crashlytics disimpan paling lama 90 hari.

### 3.4 Pembelian (Google Play)
RYTM Pro adalah pembelian sekali bayar yang sepenuhnya ditangani Google Play Billing. Google memproses pembayaran; kami tidak pernah melihat kartu atau detail pembayaranmu. RYTM menanyakan ke Google Play di ponselmu apakah akun Google Play-mu memiliki Pro agar bisa membukanya, termasuk di ponsel baru. Lihat [ketentuan Google Play](https://play.google.com/about/play-terms/) dan kebijakan privasi Google.

[RENCANA – BELUM ADA DI APLIKASI, hapus atau aktifkan sebelum dipublikasikan: versi mendatang mungkin memverifikasi pembelian Pro di server kami (Firebase Cloud Functions) dan menyimpan status Pro serta token pembelian Google Play di akun RYTM-mu, agar Pro juga terbuka saat kamu login di ponsel lain.]

## 4. Bagaimana data dipakai
Hanya untuk menjalankan fitur yang kamu pakai (menggambar overlay, menyinkronkan gaya dan favorit), menjaga keamanan akunmu, memahami penggunaan aplikasi secara agregat, dan memperbaiki crash. Kami tidak menjual data, tidak membagikannya ke pialang data, tidak memakainya untuk iklan, dan tidak memakai data Health Connect selain untuk menggambar overlay yang kamu minta.

## 5. Data Health Connect
Penggunaan informasi yang diterima RYTM dari Health Connect mematuhi [Kebijakan Izin Health Connect](https://support.google.com/googleplay/android-developer/answer/12991134), termasuk persyaratan Penggunaan Terbatas (Limited Use). Data Health Connect hanya diproses di ponselmu. Data ini tidak diunggah ke akun cloud RYTM atau server mana pun, tidak dipakai untuk iklan, tidak dialihkan ke pihak ketiga, tidak dipakai untuk menilai kelayakan kredit atau pinjaman, dan tidak dibaca oleh manusia.

## 6. Pilihanmu dan penghapusan data
- **Hapus akun dan dataku** (Pengaturan, saat login) menghapus permanen akun cloud RYTM-mu: gaya tersimpan, favorit, dan profil di Cloud Firestore, serta akun Firebase Authentication-mu. Setelah itu gaya tersimpan, favorit, logo, dan aktivitas impor di ponsel juga dihapus dan kamu dikeluarkan dari akun. Butuh koneksi internet dan mungkin meminta kamu memilih akun Google lagi untuk konfirmasi. Jika penghapusan di cloud gagal, tidak ada yang dihapus dan kamu diminta mencoba lagi.
- **Hapus dataku** (Pengaturan, saat tidak login) menghapus gaya tersimpan, favorit, logo, dan aktivitas impor dari ponsel.
- Keduanya juga menghentikan sinkronisasi Health Connect oleh RYTM (izin Health Connect sendiri tetap aktif sampai kamu mencabutnya, lihat di bawah), mengganti ID analitik, dan membuang laporan crash yang belum terkirim. Pembelian Pro tetap terikat di akun Google Play-mu. Gambar yang sudah diekspor tetap ada di galeri.
- **Matikan data penggunaan dan laporan crash** di Pengaturan.
- **Cabut akses Health Connect** di RYTM (Putuskan) atau di aplikasi Health Connect.
- **Uninstall RYTM** untuk menghapus semua yang disimpannya di ponsel. Uninstall **tidak** menghapus akun cloud-mu: hapus dulu di aplikasi, atau minta ke kami. Untuk menghapus salinan cadangan Android, hapus di pengaturan cadangan akun Google-mu.
- **Minta ke kami** untuk menghapus akunmu, atau data analitik dan crash, lewat email ke [EMAIL KONTAK]. Lihat [halaman penghapusan data](delete-data).

**Masa simpan.** Data akun disimpan selama akunmu ada dan dihapus saat kamu menghapus akun atau memintanya ke kami. Setelah itu Google menghapusnya dari sistemnya, termasuk cadangan, dalam jangka waktu yang diatur di [ketentuan pemrosesan data Firebase](https://firebase.google.com/terms/data-processing-terms). Data analitik dan crash kedaluwarsa seperti dijelaskan di bagian 3.3.

Kamu juga punya hak sebagai subjek data menurut Undang-Undang No. 27 Tahun 2022 tentang Pelindungan Data Pribadi, termasuk hak mengakses, memperbaiki, dan meminta penghapusan data. Hubungi kami di email di atas.

## 7. Anak-anak
RYTM tidak ditujukan untuk anak di bawah 13 tahun [ATAU usia minimum di negaramu] dan kami tidak dengan sengaja mengumpulkan data dari mereka.

## 8. Keamanan
Data di ponsel disimpan di penyimpanan pribadi aplikasi RYTM yang dilindungi Android. Data yang dikirim ke layanan Google dienkripsi saat transit (HTTPS/TLS) dan disimpan terenkripsi oleh Google. Aturan keamanan database membatasi akses data akun cloud-mu hanya untukmu.

## 9. Perubahan
Jika kebijakan ini berubah, kami akan memperbarui tanggal berlaku di atas dan, untuk perubahan penting, memberi tahu di aplikasi.

## 10. Kontak
Pertanyaan atau permintaan: **[EMAIL KONTAK – PLACEHOLDER]**
