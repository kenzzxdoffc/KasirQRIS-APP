<div align="center">

![Banner Kasir QRIS](banner.svg)

# KASIR QRIS

**Tambah nominal ke QRIS statis dan cetak struk QR-nya langsung dari HP.**
Tanpa server, tanpa login. Semua proses berjalan di perangkat kamu.

![Versi](https://img.shields.io/badge/version-3.0-ff7a1a?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Web%20%7C%20Android%2010%2B-3a7bd5?style=flat-square)
![Status](https://img.shields.io/badge/status-beta-d93a2b?style=flat-square)
![Tanpa server](https://img.shields.io/badge/server-none-2b3a36?style=flat-square)
![Lisensi](https://img.shields.io/badge/license-MIT-1f9d60?style=flat-square)

[Fitur](#-fitur) · [Cara Pakai](#-cara-pakai) · [Tampilan](#-tampilan) · [Build APK](#-build-apk-lewat-github) · [Cara Kerja](#-cara-kerja) · [Troubleshooting](#-troubleshooting) · [Batasan](#%EF%B8%8F-batasan) · [Lisensi](#-lisensi)

</div>

---

## Daftar Isi

| Section | Deskripsi |
| --- | --- |
| [✨ Fitur](#-fitur) | Apa saja yang bisa dilakukan Kasir QRIS |
| [🚀 Cara Pakai](#-cara-pakai) | Langkah dari muat QRIS sampai struk tercetak |
| [🎨 Tampilan](#-tampilan) | Tema, animasi, dan layar pembuka |
| [📱 Build APK lewat GitHub](#-build-apk-lewat-github) | Cara membuat file APK tanpa install Android Studio |
| [🧠 Cara Kerja](#-cara-kerja) | Penjelasan singkat format QRIS dan CRC |
| [📁 Struktur File](#-struktur-file) | Isi repository |
| [🔐 Privasi](#-privasi) | Data apa yang diproses dan disimpan |
| [🩺 Troubleshooting](#-troubleshooting) | Solusi masalah umum |
| [⚠️ Batasan](#%EF%B8%8F-batasan) | Yang perlu diketahui sebelum dipakai |
| [📜 Lisensi](#-lisensi) | MIT |

---

## ✨ Fitur

- **Muat QRIS sekali saja.** Foto QRIS statis dibaca otomatis, lalu tersimpan di browser atau aplikasi.
- **Keypad nominal seperti mesin kasir.** Input dari layar sentuh atau keyboard, maksimal Rp10.000.000.
- **Cetak struk QR.** Struk keluar dengan animasi, berisi nama merchant, waktu, nominal, dan QR dinamis.
- **Sobek struk** untuk memulai transaksi baru.
- **Simpan gambar QR** ke galeri (Android) atau unduh sebagai PNG (web).
- **Tema gelap dan terang** dengan tombol matahari-bulan. Pilihan tersimpan otomatis.
- **Animasi lengkap:** layar pembuka, sapaan sesuai jam, spinner saat membaca QR, centang hijau saat berhasil, dan efek pindai.
- **Ketentuan Layanan dan Kebijakan Privasi** tersedia di dalam aplikasi.
- **Tombol Hapus data** untuk menghapus QRIS dan pengaturan yang tersimpan.
- **Bisa dipasang sebagai aplikasi** di Android lewat file APK.

---

## 🚀 Cara Pakai

### Versi web

1. Buka `kasir-qris-v3.html` di browser (Chrome, Edge, atau Firefox). Butuh internet untuk memuat pustaka QR dan font.
2. Ketuk **Muat foto QRIS**, lalu pilih foto QRIS statis yang jelas dan tidak terpotong.
3. Tunggu sampai muncul pesan **"[nama merchant]. Ketik nominal."**
4. Ketik nominal lewat keypad, misalnya `25000` untuk Rp25.000.
5. Tekan **Cetak QRIS**. Struk keluar dan siap di-scan pembeli.
6. Setelah transaksi selesai, tekan **Sobek struk** untuk mulai lagi.

### Versi Android

1. Pasang `app-debug.apk` (lihat [Build APK](#-build-apk-lewat-github)).
2. Buka **Kasir QRIS**, muat foto QRIS, lalu ikuti langkah 4 sampai 6 di atas.
3. Untuk menyimpan gambar QR, tekan **Simpan gambar**. File masuk ke galeri.

> **Tips:** Tes dulu dengan nominal kecil, misalnya Rp1.000, dan cek nama merchant di aplikasi pembayar sebelum mencetak untuk pelanggan.

---

## 🎨 Tampilan

| Elemen | Keterangan |
| --- | --- |
| Layar pembuka | Kotak-kotak tersusun seperti QR, lalu sapaan sesuai jam. Ketuk untuk melewati. |
| Sapaan | Pagi (00.00–10.59), siang (11.00–14.59), sore (15.00–17.59), malam (18.00–23.59), mengikuti jam perangkat |
| Keypad | Tombol beriak saat ditekan, angka di LCD melompat, bip saat ditekan |
| Cetak | LCD berdenyut, celah kertas bergetar, tombol cetak berkilau |
| Struk | Keluar perlahan dari celah, lalu bisa disobek dengan animasi jatuh |
| Tema | Tombol matahari berubah jadi bulan sabit. Mode terang dan gelap |

Efek animasi dimatikan otomatis jika perangkat mengaktifkan **kurangi gerakan** (reduce motion).

---

## 📱 Build APK lewat GitHub

Tidak perlu install Android Studio. GitHub Actions membuat APK secara otomatis.

1. Buat akun di [github.com](https://github.com), lalu buat repository baru.
2. Pilih **Add file → Upload files**, unggah `kasir-qris-app.zip` tanpa diekstrak, lalu **Commit changes**.
3. Pilih **Add file → Create new file**, ketik nama `.github/workflows/apk.yml`, tempel isi file `apk.yml`, lalu **Commit changes**.
4. Buka tab **Actions**, tunggu workflow **Buat APK** sampai muncul centang hijau.
5. Klik proses itu, lalu di bagian **Artifacts** unduh **KasirQRIS-APK**.
6. Ekstrak zip, lalu pasang `app-debug.apk` di HP. Izinkan **instal dari sumber tidak dikenal** jika diminta.

Catatan:

- APK ini adalah versi **debug**, cocok untuk pemakaian pribadi dan tes. Untuk Play Store perlu versi rilis yang ditandatangani.
- Jika APK baru gagal dipasang setelah update, hapus aplikasi lama dulu.
- Aplikasi tetap membutuhkan internet untuk memuat pustaka QR dan font.

---

## 🧠 Cara Kerja

QRIS pada dasarnya adalah teks berformat EMV yang digambar sebagai QR. Kasir QRIS melakukan lima langkah:

1. **Membaca** foto QRIS dan mengubahnya menjadi teks.
2. **Mengganti penanda** dari statis (`010211`) ke dinamis (`010212`).
3. **Menyisipkan nominal** pada kode `54`. Contoh Rp10.000 ditulis `540510000`, dengan `54` sebagai tag nominal, `05` sebagai panjang, dan `10000` sebagai nilai.
4. **Menghitung ulang CRC-16** (4 karakter di akhir) agar data tetap valid.
5. **Menggambar** teks baru menjadi QR.

Data merchant tidak diubah, sehingga dana tetap masuk ke akun pemilik QRIS. CRC hanya pengecek kesalahan data, **bukan tanda tangan keamanan**.

---

## 📁 Struktur File

```
kasir-qris/
├── kasir-qris-v3.html        # Aplikasi web utama (satu file)
├── kasir-qris-app.zip        # Proyek Android (WebView + index.html)
├── apk.yml                   # Workflow GitHub Actions untuk build APK
├── README.md                 # Dokumentasi ini
├── LICENSE                   # Lisensi MIT
└── qris-dinamis.html         # Versi awal, hanya untuk referensi
```

Untuk GitHub Pages, ubah nama `kasir-qris-v3.html` menjadi `index.html` agar otomatis terbuka sebagai halaman utama.

---

## 🔐 Privasi

- Foto QRIS **diproses di perangkat**, tidak diunggah ke server mana pun.
- Yang disimpan hanya **teks QRIS**, **riwayat nominal** (6 terakhir), dan **pilihan tema**, di penyimpanan lokal browser atau aplikasi.
- Pustaka QR dimuat dari jsDelivr dan font dari Google Fonts. Penyedia tersebut dapat menerima alamat IP dan info browser.
- Tombol **Hapus data** di bagian bawah menghapus semua yang tersimpan.

Teks lengkap ada di menu **Ketentuan Layanan** dan **Kebijakan Privasi** dalam aplikasi.

---

## 🩺 Troubleshooting

| Masalah | Solusi |
| --- | --- |
| "QR tidak terbaca" | Pakai foto yang terang, tegak lurus, dan potong area di sekitar QR. |
| "QRIS tidak terbaca utuh" | Foto kurang jelas atau bukan QRIS. Ambil ulang foto dari sumber asli. |
| Sapaan salah | Cek jam dan zona waktu di perangkat. |
| Tidak ada animasi | Matikan mode **kurangi gerakan** di pengaturan aksesibilitas HP. |
| Build di Actions merah | Buka langkah yang gagal di tab Actions dan baca pesan errornya. |
| APK tidak bisa dipasang | Izinkan instal dari sumber tidak dikenal, atau hapus versi lama. |
| Pembayaran ditolak penyedia | Penyedia QRIS dapat menolak kode hasil ubahan. Hubungi CS penyedia. |

---

## ⚠️ Batasan

- **Bukan payment gateway.** Alat ini tidak memverifikasi pembayaran, tidak menyimpan dana, dan tidak mengirim notifikasi lunas.
- **Cek mutasi sendiri.** Screenshot bukti transfer bukan bukti dana masuk. Cek di aplikasi merchant resmi.
- **Tidak berafiliasi** dengan DANA, Bank Indonesia, ASPI, atau penyedia QRIS mana pun.
- **Tanggung jawab penggunaan ada pada pengguna.** Pastikan QRIS yang dipakai adalah milik kamu atau yang sudah mendapat izin, dan ikuti ketentuan penyedia.
- Untuk penggunaan bisnis dengan API atau pembayaran otomatis, gunakan penyedia berizin Bank Indonesia.

---

## 🤝 Kontribusi

Pull request dan laporan bug sangat diterima. Sertakan langkah untuk mengulang masalah, tipe perangkat, dan versi browser atau Android.

---

## 📜 Lisensi

Proyek ini dirilis di bawah lisensi **MIT**. Lihat file [LICENSE](LICENSE).

Pustaka pihak ketiga:
- [jsQR](https://github.com/cozmo/jsQR), Apache 2.0
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator), MIT

---

<div align="center">

Dibuat dengan ☕ dan banyak animasi. Kalau berguna, kasih ⭐ di repository ini.

</div>
