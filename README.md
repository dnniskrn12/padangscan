# PadangScan (Sistem Absensi dan Penggajian Karyawan Berbasi QR-Code)

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" style="margin-right: 8px;" alt="JavaScript" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" style="margin-right: 8px;" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" style="margin-right: 8px;" alt="CSS3" />
  <img src="https://img.shields.io/badge/AdminLTE-3C8DBC?style=for-the-badge&logo=adminlte&logoColor=white" style="margin-right: 8px;" alt="AdminLTE" />
</p>

---

## Deskripsi 

**PadangScan** adalah aplikasi berbasis web yang dirancang untuk memindai barcode dan kode QR secara cepat, responsif, dan akurat langsung melalui peramban (*browser*). Dengan memadukan antarmuka dashboard modern berbasis **AdminLTE** serta umpan balik suara (*audio feedback*) instan, aplikasi ini menghadirkan pengalaman pemindaian layaknya perangkat scanner profesional.

Solusi ini sangat ideal untuk diintegrasikan ke dalam sistem manajemen inventaris, sistem absensi digital, pelacakan logistik, maupun titik penjualan (*point of sale*). Pengguna dapat langsung menggunakan kamera perangkat tanpa memerlukan perangkat keras pemindai tambahan yang mahal! ⚡

---

## Fitur Utama 

- **Pemindaian Cepat & Akurat**: Memindai berbagai format barcode dan kode QR secara instan melalui integrasi kamera web.
- **Notifikasi Audio Interaktif**: Dilengkapi dengan efek suara *beep* otomatis ketika pemindaian berhasil untuk konfirmasi tanpa harus selalu melihat layar.
- **Antarmuka Modern & Responsif**: Tampilan dasbor profesional berbasis AdminLTE yang rapi, elegan, dan nyaman diakses baik lewat desktop maupun perangkat seluler.
- **Pencatatan Hasil Pemindaian**: Memudahkan pengguna dalam membaca, memverifikasi, dan mengelola riwayat hasil pindaian secara efisien.

---

## Tech Stack 

- **JavaScript (Vanilla / ES6+)** — Logika pemrosesan scanner, manajemen stream kamera, dan manipulasi DOM.
- **AdminLTE & CSS3** — Kerangka antarmuka dasbor yang fleksibel, modern, dan sepenuhnya responsif.
- **HTML5** — Struktur halaman web semantik dengan integrasi Web Audio dan MediaDevices API.
- **HTML5 Audio API** — Pemutaran suara feedback pemindaian menggunakan aset audio MP3 interaktif.

---

## Instalasi & Menjalankan 

Ikuti langkah-langkah mudah berikut untuk menjalankan proyek di komputer lokal Anda:

### 1. Clone Repositori
```bash
git clone https://github.com/dnniskrn12/padangscan.git
```

### 2. Masuk ke Direktori Proyek
```bash
cd padangscan
```

### 3. Persiapkan Lingkungan Lokal
Karena proyek ini berbasis web statis (HTML/CSS/JS), Anda dapat menggunakan server lokal sederhana seperti `serve` atau ekstensi *Live Server* di VS Code:

```bash
# Opsi 1: Menggunakan npx serve (Node.js)
npx serve .
```
```bash
# Opsi 2: Menggunakan Python 3 built-in server
python -m http.server 8000
```

### 4. Jalankan dan Buka Proyek
Buka peramban favorit Anda dan akses alamat server lokal:
```text
http://localhost:3000
# atau
http://localhost:8000
```
> 💡 *Catatan: Pastikan Anda memberikan izin akses kamera pada browser saat diminta agar fitur scanner dapat berfungsi dengan normal.*

---

## Cara Berkontribusi

Kontribusi Anda selalu diterima dengan senang hati! Mari bersama-sama membuat proyek ini semakin hebat:

1. **Fork** repositori ini 🍴
2. Buat branch fitur baru Anda:
   ```bash
   git checkout -b fitur/FiturKerenSaya
   ```
3. Lakukan commit pada perubahan Anda:
   ```bash
   git commit -m "✨ Menambahkan fitur keren baru"
   ```
4. Push branch tersebut ke repositori fork Anda:
   ```bash
   git push origin fitur/FiturKerenSaya
   ```
5. Buka **Pull Request** dan jelaskan perubahan yang telah Anda buat 🚀

---
