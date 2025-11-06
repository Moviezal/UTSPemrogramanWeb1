# Hafizh’s Book Store — UTS Pemrograman Web 1

Sistem mini **manajemen toko buku** berbasis **HTML + CSS + JavaScript** (tanpa framework) yang mencakup:
- **Login/Logout**
- **Dashboard (navigasi utama)**
- **Stok/Katalog Buku (DOM + tabel)**
- **Pemesanan / *Chackout*** (keranjang, total, form order)
- **History Transaksi** (persisten via `localStorage`)
- **Tracking Pengiriman** (berdasarkan nomor DO)

> Catatan ejaan: sesuai soal, halaman pemesanan dinamai **`chackout.html`** (bukan *checkout*).

---

## 🚀 Demo Cepat

1. Buka `index.html`, login pakai akun demo.
2. Dari **Dashboard**, jelajah menu **Stok**, **Chackout**, **Tracking**, dan **History**.
3. Di **Chackout**, tambahkan buku → isi form → kirim pesanan → History ter-update.
4. Di **Tracking**, masukkan **Nomor DO** atau pakai `last_do` otomatis.

---

## 🧩 Fitur

- **Login & Register (modal)**
  - Validasi sederhana, simpan sesi di `localStorage` → redirect ke `dashboard.html`.
- **Dashboard**
  - Salam dinamis berdasarkan jam (pagi/siang/sore/malam), menu cepat ke semua modul.
- **Stok/Katalog**
  - Render tabel dari `data.js` (ID, Judul, Penulis, Stok, Harga + Gambar), form tambah baris via DOM.
- **Chackout (Keranjang + Order)**
  - Tambah ke keranjang, update qty (+/−), hitung subtotal & total, submit pesanan → simpan ke **`localStorage.history`** & set **`last_do`**.
- **History**
  - Menampilkan list transaksi (DO, nama, total, waktu) dari `localStorage`.
- **Tracking**
  - Cari DO di `dataPengiriman`, fallback dari **transaksi terakhir** kalau DO tidak ditemukan. Progress bar status kirim.

---

## 🏗️ Arsitektur & Struktur Folder

```
/assets/            # logo/gambar brand (navbar)
/css/style.css      # tema UI (palet coklat, grid, card, progress)
/js/data.js         # data awal: users, katalog buku, pengiriman
/js/script.js       # logic: auth, stok, chackout, history, tracking
index.html          # login + modal lupa password / register
dashboard.html      # salam dinamis + navigasi
stok.html           # tabel stok + form tambah baris
chackout.html       # katalog, keranjang, form order, history
tracking.html       # form input DO + kartu status pengiriman
```

---

## 🛠️ Cara Menjalankan

1. Cukup buka `index.html` langsung (klik ganda) **atau** gunakan Live Server VS Code.  
2. **Login** pakai akun demo (di bawah).  
3. Ikuti alur di menu Dashboard.

> **Tips cache:** tambahkan query seperti `?v=2` jika perlu memaksa refresh file.

---

## 👤 Akun Demo

Gunakan kredensial contoh berikut:  
- **Email:** `admin@example.com`  
- **Password:** `admin123`

---

## 📦 Data Awal

`js/data.js` berisi:
- **users**: daftar pengguna untuk login.  
- **dataKatalogBuku**: array buku `{ id, judul, penulis, stok, harga, gambar }`.  
- **dataPengiriman**: data DO untuk tracking `{ doNumber, namaPemesan, status, progres, ekspedisi, tanggalKirim, jenisPaket, totalPembayaran }`.

---

## 🧠 Alur Utama (Ringkas)

1. **Login:** Form submit → cek `users` → set `localStorage.auth_user` → redirect ke dashboard.  
2. **Stok:** Render tabel dari `dataKatalogBuku` + tombol “Tambah Baris”.  
3. **Chackout:** Tambah buku → isi form → buat DO → simpan ke history → tracking otomatis.  
4. **Tracking:** Input DO → cari data → tampilkan progres.

---

## 🎨 Tampilan (UI)

- Palet warna **coklat elegan** dan gaya modern menyerupai platform e-commerce.  
- Komponen: `.card`, `.grid`, `.table`, `.badge`, `.progress`, `.modal`, `.btn`.  
- Responsif ringan, estetis, dan rapi untuk presentasi UTS.

---

## 📹 Video Presentasi (YouTube)

Link video penjelasan:  
[YouTube - Presentasi UTS Pemrograman Web 1]((https://youtu.be/jfhgf-6BW4Y?si=9aTsYKDSgwnrB4CC))

---

## 👨‍🎓 Identitas UTS

- **Nama:** Muhammad Hafizh Alfauzi  
- **NIM:** 312410501  
- **Kelas:** TI.24.A5  
- **Mata Kuliah:** Pemrograman Web 1  
- **Kampus:** Universitas Pelita Bangsa

---

## 📄 Lisensi

Proyek tugas UTS (non-komersial).  
Diperbolehkan digunakan untuk referensi pembelajaran.
