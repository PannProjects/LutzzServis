# LutzzServis

LutzzServis platform berbasis web yang dirancang khusus untuk manajemen operasional jasa servis perangkat elektronik/komputer dan pelacakan status perbaikan bagi pelanggan secara real-time. Proyek ini dibangun untuk kebutuhan portofolio pribadi.

---

## 🛠️ Tech Stack & Ekosistem

Aplikasi dikembangkan menggunakan kombinasi teknologi modern:

- **Framework Backend:** Laravel 13
- **Admin Panel & Operations:** Filament v5
- **Interaktivitas Frontend:** Livewire 4 & Alpine.js
- **Styling UI:** Tailwind CSS v4
- **Database Engine:** MySQL
- **Bahasa Pemrograman:** PHP 8.3

---

## ✨ Fitur Utama

### 1. Panel Pelacakan Status Servis (Public Tracking Widget)
Pelanggan dapat memantau proses perbaikan perangkat mereka secara mandiri dari halaman depan dengan memasukkan nomor tiket servis tanpa harus melakukan login/registrasi akun.

### 2. Back-office Admin Panel (Filament)
Sistem manajemen terintegrasi untuk admin/teknisi guna mengelola data:
- **Tiket Servis:** Manajemen nomor tiket unik, detail kerusakan, tipe perangkat, kontak WhatsApp pelanggan, dan pembaruan status servis (Pending, Processing, Done, Cancelled).
- **Katalog Layanan & Kategori:** Pengaturan layanan servis beserta rentang harganya.
- **Blog & Artikel:** Media publikasi tips trik seputar perbaikan gadget.
- **Testimoni & FAQ:** Manajemen feedback pelanggan dan pertanyaan umum di landing page.
- **Pengaturan Situs (Site Settings):** Konfigurasi identitas web, logo, kontak WhatsApp utama, alamat, dan media sosial.

### 3. Integrasi WhatsApp
Tombol komunikasi langsung yang menghubungkan admin dan pelanggan secara otomatis dengan template pesan dinamis berdasarkan nomor tiket atau jenis keluhan.

### 4. SEO & Peta Situs Otomatis
Dilengkapi generator sitemap dinamis (`sitemap.xml`) guna mengoptimalkan indeks artikel blog dan kategori servis pada mesin pencari.
