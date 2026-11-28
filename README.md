# 🍛 WarungKita — Aplikasi Pemesanan Masakan Rumahan

**WarungKita** adalah aplikasi mobile berbasis Android untuk pemesanan makanan rumahan secara daring. Aplikasi ini menghubungkan pelanggan dan pengelola warung (*admin*) dalam satu ekosistem terintegrasi—mulai dari penjelajahan menu, kustomisasi lauk tambahan (*extra ingredients*), komunikasi lewat *live chat*, pelacakan status pesanan, hingga dasbor rekapitulasi penjualan.

---

## ✨ Fitur Utama

### 👤 Sisi Pengguna (Pelanggan)
* **Autentikasi Akun (`Buat Akun` & `Masuk`):** Registrasi pengguna baru dengan validasi kata sandi serta login menggunakan email dan kata sandi.
* **Beranda (`Home`) & Deteksi Lokasi:** Menampilkan alamat pengguna secara otomatis, banner *Penawaran Makanan Hari Ini*, serta daftar *Produk Populer* lengkap dengan rating dan tombol tambah cepat ke keranjang.
* **Kategori & Pencarian Menu (`Menu` & `Telusuri`):** Eksplorasi menu berdasarkan kategori (**Paketan**, **Makanan**, dan **Minuman**) serta fitur pencarian cepat untuk menemukan hidangan tertentu.
* **Kustomisasi Menu (`Add Extra Ingredients`):** Pelanggan dapat memilih item tambahan (seperti *Tempe*, *Perkedel*, atau *Kerupuk*) dengan kalkulasi harga total otomatis secara *real-time*.
* **Keranjang & Konfirmasi Pesanan (`My Order` & `Order Details`):** Menampilkan ringkasan pesanan beserta daftar item tambahan dan total biaya sebelum pesanan dikirim.
* **Riwayat & Status Pesanan (`Profile`):** Memantau riwayat transaksi dan perubahan status pesanan secara langsung (*Dalam Proses* → *Selesai*).
* **Chat dengan Penjual (`Chat with Admin`):** Fitur pesan langsung untuk mengonfirmasi pesanan atau menghubungi pihak warung.

### 🛠️ Sisi Admin (Pengelola Warung)
* **Manajemen Pesanan (`Daftar Pesanan`):** Melihat daftar pesanan masuk dari pelanggan beserta rincian item tambahan, email pemesan, dan tombol konfirmasi untuk mengubah status pesanan menjadi **Selesai**.
* **Dasbor Penjualan (`Order Dashboard`):**
  * Kalender interaktif (tampilan bulanan / *2 weeks*) dengan penanda tanggal masuknya pesanan.
  * Ringkasan pendapatan harian (*Tanggal Ini*) dan bulanan (*Bulan Ini*).
  * Statistik jumlah pesanan (harian, bulanan, tahunan) serta *Total Pendapatan (tahun)*.
* **Tambah Menu Baru (`Add Food Item`):** Formulir penambahan menu baru yang mencakup nama, harga, kategori, deskripsi, *Image URL*, rating awal, toggle *Popular*, serta opsi penambahan *Extra Item* kustom.
* **Admin Chat (`Admin Chat`):** Menerima dan membalas pesan dari berbagai pelanggan dalam satu tampilan daftar percakapan.

---

## 🔄 Alur Penggunaan Singkat

1. **Pelanggan** membuat akun atau login → memilih lokasi otomatis → mencari atau memilih menu berdasarkan kategori.
2. Pelanggan menambahkan *extra ingredients* jika diinginkan → memasukkan menu ke keranjang → menekan tombol **Pesan** dan mengonfirmasi lewat fitur **Chat**.
3. **Admin** menerima notifikasi chat dan pesanan pada tab **Orders** → memproses pesanan dan menekan tombol **Selesai**.
4. Status pesanan di halaman **Profile** pelanggan otomatis berubah menjadi **Selesai**, dan nominal transaksi langsung tercatat pada **Order Dashboard** admin.

---

## 🧰 Teknologi yang Digunakan

* **Platform:** Android (Android SDK)
* **Antarmuka (UI):** Material Design 3
* **Backend & Database:** Firebase (Authentication & Real-time Database / Cloud Firestore) *(sesuaikan dengan konfigurasi proyek)*
* **Layanan Tambahan:** Google Location Services (deteksi alamat otomatis) & Google AdMob

---
