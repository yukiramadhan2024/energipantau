# EnergiPantau FT UNY

**Sistem Pemantauan Efisiensi Listrik Ruang Praktikum dan Kampanye Kampus Hijau dalam Mendukung SDG 7 serta SDG 9 di Fakultas Teknik Universitas Negeri Yogyakarta**

---

## Tim Penyusun & Identitas Akademik

- **Mata Kuliah:** Pendidikan dan Pembangunan Berkelanjutan (PPB)
- **Dosen Pengampu:** **Dr. Dra. Umi Rochayati, M.T.**
- **Program Studi:** Teknologi Informasi
- **Departemen:** Departemen Pendidikan Teknik Elektronika dan Informatika (DPTEI)
- **Fakultas / Institusi:** Fakultas Teknik, Universitas Negeri Yogyakarta (FT UNY) — Tahun 2026

| Nama Mahasiswa | NIM | Peran Utama |
| :--- | :--- | :--- |
| **Yuki Ramadhan** | `24051130053` | Arsitektur Backend API, Skema Audit Energi SQLite & Integrasi Sistem |
| **Alejandro Mohammed Daudy** | `24051130059` | Antarmuka Web Dashboard Teknisi, Visualisasi Audit SDG & Stiker QR |
| **Risky Aditya Pratama** | `24051130057` | Aplikasi Mobile Flutter (Pemindaian QR, Pelacakan SLA & Survei Kampus Hijau) |

---

## Ringkasan Proyek & Keterkaitan SDGs

**EnergiPantau FT UNY** adalah sistem pemantauan dan pelaporan partisipatif berbasis kode respons cepat (*QR Code*) yang dirancang untuk menekan pemborosan listrik pada 6 ruang kelas teori dan laboratorium komputer di Gedung DPTEI FT UNY (AC 1.000W/unit, proyektor 300W/unit, lampu 100W/unit, dan PC praktikum 150W/unit yang kerap tertinggal menyala saat ruang kosong).

1. **SDG Utama — SDG 7 (Target 7.3):** *Energi Bersih dan Terjangkau* — Menggandakan laju peningkatan efisiensi energi melalui pemangkasan durasi nyala sia-sia perangkat listrik ruang perkuliahan.
2. **SDG Sekunder — SDG 9 (Target 9.4 & 9.c):** *Industri, Inovasi, dan Infrastruktur* — Memodernisasi tata kelola infrastruktur gedung kampus menggunakan sistem pelaporan digital waktu nyata terintegrasi antara sivitas akademika dan teknisi gedung.
3. **Kontribusi UI GreenMetric UNY 2026:** Mendukung pencatatan konservasi energi berkelanjutan bagi capaian UNY (*Peringkat 16 Nasional & Peringkat 115 Dunia*).

---

## Struktur Monorepo

```text
energipantau-ft-uny/
├── api-server/       # Backend REST API (Node.js + Express + TypeScript + SQLite better-sqlite3, Port 4000)
├── web-dashboard/    # Web Dashboard Teknisi, Analitik SDG, Stiker QR & Web Fallback (Vite + React + Tailwind, Port 5173)
├── mobile-app/       # Aplikasi Mobile Sivitas Akademika (Flutter Material 3 + mobile_scanner)
└── README.md         # Dokumentasi utama, panduan instalasi & naskah demo 3 menit
```

---

## Prasyarat Sistem

- **Node.js** `>= 20.x` (teruji pada `v22.16.0`) dan **npm** `>= 10.x`
- **Flutter SDK** `>= 3.24.x` (teruji pada `Flutter 3.47.2` / `Dart 3.13.2`)

---

## Panduan Instalasi & Menjalankan Sistem (Setup Lengkap)

Buka tiga jendela terminal terpisah dari direktori akar `energipantau-ft-uny`:

### 1. Menjalankan Backend REST API (`/api-server` — Port `4000`)

```bash
cd api-server
npm install
npm run build
npm run start
```

- Server berjalan di `http://localhost:4000` (CORS terbuka untuk seluruh origin).
- Basis data SQLite otomatis dibuat dan diisi data awal (*seed*) di `api-server/data/energipantau.db`.
- Cek kesehatan layanan: `http://localhost:4000/api/health`
- Cek ringkasan 4 KPI evaluasi: `http://localhost:4000/api/analytics/summary`

### 2. Menjalankan Web Dashboard (`/web-dashboard` — Port `5173`)

```bash
cd web-dashboard
npm install
npm run build
npm run dev
```

- Buka di peramban: `http://localhost:5173`
- Rute tersedia:
  - `/` — **Panel Teknisi** (Pembaruan otomatis setiap 5 detik & hitung mundur SLA langsung)
  - `/audit` — **Audit Energi & SDG** (4 KPI Kuantitatif, Grafik Recharts Minggu 6 vs Minggu 12, & Unduh CSV)
  - `/stiker-qr` — **Stiker QR Ruangan** (6 stiker kode QR siap cetak via `window.print()`)
  - `/lapor/:qrToken` — **Lapor Cepat (Web Mobile Fallback)** tanpa instalasi aplikasi

### 3. Menjalankan Aplikasi Mobile Flutter (`/mobile-app`)

```bash
cd mobile-app
flutter pub get
flutter analyze
flutter run
```

- **Deteksi URL API Otomatis:**
  - **Android Emulator:** otomatis mengarah ke `http://10.0.2.2:4000/api`
  - **iOS Simulator / Web / Desktop:** otomatis mengarah ke `http://localhost:4000/api`
  - **Perangkat Fisik (Android / iPhone di jaringan Wi-Fi sama):** ketuk ikon **Pengaturan (⚙️)** di sudut kanan atas aplikasi, masukkan alamat IP LAN laptop (contoh: `192.168.1.15`), ketuk **Uji Koneksi Server**, lalu **Simpan**.

---

## Ringkasan Endpoint REST API (`/api-server`)

| Metode | Endpoint | Deskripsi |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Pemeriksaan status server & koneksi SQLite |
| `GET` | `/api/rooms` | Daftar 6 ruang sasaran DPTEI beserta status & beban aktif |
| `GET` | `/api/rooms/qr/:qrToken` | Detail ruangan berdasarkan pemindaian token QR |
| `GET` | `/api/technicians` | Daftar 4 teknisi gedung DPTEI beserta status tugas |
| `GET` | `/api/reports` | Daftar tiket laporan (mendukung filter `?status=menunggu\|menuju_lokasi\|selesai`) |
| `POST` | `/api/reports` | Membuat laporan baru, menghitung Watt, & mengubah status ruang ke `perlu_tindakan` |
| `PATCH` | `/api/reports/:id/assign` | Menugaskan teknisi (`menuju_lokasi`) & mengubah status ruang ke `ditangani` |
| `PATCH` | `/api/reports/:id/resolve` | Konfirmasi pemadaman (`selesai`), hitung `response_minutes`, `saved_kwh`, & kembalikan ruang ke `aman` |
| `GET` | `/api/analytics/summary` | Mengembalikan 4 indikator KPI kuantitatif, tren audit Minggu 6–12, & rincian daya perangkat |
| `POST` | `/api/surveys` | Menyimpan kuesioner kesadaran mahasiswa skala Likert 1–5 (`pra_uji` / `pasca_uji`) |
| `GET` | `/api/analytics/export-csv` | Mengunduh laporan evaluasi lengkap dalam format CSV (kompatibel Microsoft Excel) |

---

## Naskah Alur Demo 3 Menit (Presentasi Kelas & Video Dokumentasi)

> **Persiapan Layar:** Tampilkan **Web Dashboard (`http://localhost:5173`)** pada sisi kiri layar proyektor dan **Aplikasi Mobile Flutter** (atau emulator ponsel) pada sisi kanan layar sehingga sinkronisasi waktu nyata terlihat langsung oleh audiens.

### Menit `00:00 – 00:35` | Pembukaan & Konteks Masalah DPTEI (Yuki Ramadhan)
1. Perkenalkan tim pengembang Prodi Teknologi Informasi FT UNY dan latar belakang pengamatan di 6 ruang sasaran Gedung DPTEI (AC 1.000W dan proyektor 300W yang kerap menyala 30–90 menit saat pergantian kelas).
2. Tunjukkan tab **Stiker QR Ruangan** pada Web Dashboard: perlihatkan 6 stiker QR ruangan DPTEI yang siap dicetak (`Cetak Stiker QR`) untuk ditempel di dekat sakelar dan meja pengajar.

### Menit `00:35 – 01:30` | Pelaporan QR Mahasiswa & Tindak Lanjut SLA Teknisi (Risky Aditya Pratama & Alejandro Mohammed Daudy)
1. **Di Aplikasi Mobile (Tab `Lapor QR`):**
   - Risky menekan **Pindai QR Ruangan** (atau memilih **Lab Komputer 01** pada dropdown Mode Demo).
   - Pilih perangkat yang tertinggal menyala: **2 unit AC Ruangan** (`1.000W`) dan **1 unit Proyektor LCD** (`300W`). Tunjukkan strip kuning yang langsung menghitung estimasi pemborosan **`2,30 kWh/jam (2.300 W)`**.
   - Masukkan NIM `24051130057`, lalu ketuk **Kirim Laporan Sekarang**. Aplikasi otomatis berpindah ke tab **Status Tiket** dengan hitung mundur SLA 15 menit dan status **Menunggu**.
2. **Di Web Dashboard (Tab `Panel Teknisi`):**
   - Dalam `< 5 detik` tanpa memuat ulang halaman, tunjukkan kartu **Lab Komputer 01** otomatis berubah merah menjadi **Perlu Dipadamkan (`2.300 W`)** dan tiket baru `#EP-DPTEI-085` muncul di baris teratas tabel antrean.
   - Alejandro memilih teknisi gedung lalu mengklik **Tugaskan Teknisi** -> status ruang berubah kuning (**Sedang Ditangani**) dan pada Aplikasi Mobile langkah ke-2 (*Teknisi Menuju Ruangan*) otomatis menyala.
   - Alejandro mengklik **Konfirmasi Dipadamkan** -> kartu **Lab Komputer 01** kembali hijau (**Aman · `0 W`**), dan dalam `< 5 detik` status pada Aplikasi Mobile berubah hijau menjadi **Selesai** lengkap dengan rincian kWh dan reduksi emisi $\text{CO}_2$.

### Menit `01:30 – 02:25` | Kampanye Edukasi & Survei Kesadaran Skala Likert (Risky Aditya Pratama)
1. **Di Aplikasi Mobile (Tab `Edukasi & Survei`):**
   - Tunjukkan kartu edukasi ringkas mengenai target efisiensi **SDG 7.3**, inovasi **SDG 9.4**, potensi penghematan gedung **10–30% Kementerian ESDM**, dan peringkat **UI GreenMetric UNY 2026 (16 Nasional / 115 Dunia)**.
   - Isi **Survei Kesadaran Hemat Energi DPTEI** pada fase **Pasca-Uji**, masukkan NIM `24051130053`, pilih skor skala Likert `1–5`, lalu ketuk **Kirim Survei Kesadaran**.

### Menit `02:25 – 03:00` | Evaluasi 4 Indikator Kuantitatif & Keberlanjutan (Alejandro Mohammed Daudy & Yuki Ramadhan)
1. **Di Web Dashboard (Tab `Audit Energi & SDG`):**
   - Tunjukkan 4 kartu evaluasi kuantitatif yang seluruhnya melampaui target proyek (jumlah mahasiswa unik otomatis bertambah dari survei tadi, penghematan energi melampaui `108,4 kWh / >18%`, kenaikan skor Likert `+24,7%`, dan ketanggapan SLA `>91%` di bawah 15 menit).
   - Jelaskan singkat dua grafik Recharts: penurunan drastis durasi nyala sia-sia **Minggu 6 (`75 menit/hari`) vs Minggu 12 (`11 menit/hari`)** serta perbandingan kontribusi daya **AC vs Proyektor**.
   - Klik tombol hijau **Unduh Laporan CSV** pada kartu keberlanjutan UI GreenMetric UNY untuk memperlihatkan berkas laporan evaluasi yang siap diserahkan kepada Pengelola Laboratorium DPTEI dan Tim Kampus Hijau UNY. Tutup presentasi.
#   e n e r g i p a n t a u  
 