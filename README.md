# 🔍 Audit Performa Web, Aksesibilitas & Validitas Data — BMKG Stasiun Geofisika Gowa

![Audit Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)
![Role](https://img.shields.io/badge/Role-Web%20Audit%20%26%20QA%20Intern-blue?style=flat-square)
![Tools](https://img.shields.io/badge/Tools-Google%20Lighthouse%20%7C%20Chrome%20DevTools-orange?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Performance%20%26%20Data%20Validation-purple?style=flat-square)

Repositori ini mendokumentasikan studi kasus evaluasi teknis (*Performance, Accessibility, Best Practices, SEO*) serta pengujian validitas data dan antarmuka (*UI/Functional QA*) pada ekosistem layanan digital **BMKG Stasiun Geofisika Kelas II Gowa** selama kegiatan magang pada Desember 2026.

---

## 📌 Ringkasan Eksekutif

Layanan informasi geofisika menuntut kecepatan akses yang tinggi dan keakuratan data *real-time*, terutama dalam penyampaian informasi gempa bumi dan peringatan dini tsunami kepada masyarakat maupun pemantauan layanan internal. Audit ini dilakukan untuk mengidentifikasi hambatan *rendering* (*bottleneck*), celah keamanan skrip, serta ketidaksesuaian sinkronisasi data antar-modul.

### Metrik Kunci Pengujian
* **6 Layanan Web Diaudit** (Portal Publik & Dashboard Operasional Internal)
* **6,5 Detik** waktu muat konten utama (*Largest Contentful Paint*) pada Halaman Utama Publik
* **Skor 100 SEO & 93 Accessibility** tercatat pada halaman Layanan Informasi Gempabumi
* **1 Bug Sinkronisasi Data Kritis** teridentifikasi pada dashboard Monitoring Pelayanan PTSP

---

## 🎯 Cakupan Sistem & Metodologi

### 1. Objek Pengujian
* **Portal Layanan Publik:**
  * Halaman Utama Publik (`stageof-gowa.bmkg.go.id`)
  * Layanan Informasi Gempabumi Terkini
  * Perkiraan Cuaca Wilayah Gowa
  * Pemantauan Kualitas Udara (PM2.5)
  * Sistem Peringatan Dini Tsunami (INATWS)
* **Portal Operasional Internal:**
  * Dashboard *Monitoring Pelayanan* & Modul PTSP (*Pelayanan Terpadu Satu Pintu*)

### 2. Alat & Pendekatan Audit
* **Google Lighthouse:** Pengukuran kuantitatif skor *Performance, Accessibility, Best Practices,* dan *SEO* pada profil perangkat **Desktop** dan **Mobile**.
* **Chrome DevTools (Elements & Network):** Inspeksi struktur DOM HTML/CSS, analisis *pre-render transition mask*, beban media, dan eksekusi skrip *inline*.
* **Functional & Visual QA:** Verifikasi konsistensi metrik dashboard terhadap entri database modul serta sinkronisasi waktu standar nasional (**WITA / UTC**).

---

## 📊 Matriks Hasil Pengujian Google Lighthouse

| Layanan / Halaman | Perangkat | Performance | Accessibility | Best Practices | SEO | Prioritas Perbaikan |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Halaman Utama Publik** | Desktop / Mobile | 🔴 30 / 28 | 🟠 69 / 69 | 🟠 58 / 81 | 🟢 92 / 92 | **Tinggi** |
| **Sistem INATWS BMKG** | Mobile | 🔴 27 | - | - | - | **Tinggi** |
| **Layanan Gempabumi** | Desktop / Mobile | 🟠 60 / 62 | 🟢 93 / 93 | 🟠 81 / 81 | 🟢 100 / 100 | **Sedang** |
| **Perkiraan Cuaca** | Desktop / Mobile | 🟢 95 / 🟠 44 | 🟢 97 / 93 | 🟠 81 / 81 | 🟢 100 / 100 | **Sedang** |
| **Kualitas Udara (PM2.5)** | Desktop / Mobile | 🟢 98 / 🟠 71 | 🟢 97 / 96 | 🟠 81 / 81 | 🟢 100 / 100 | **Rendah** |

---

## 🔎 Temuan Utama & Rekomendasi Solusi

### 1. Validitas Data & UI — Dashboard Monitoring Pelayanan (Portal Internal)
* **Status Positif:** Indikator waktu standar nasional (**WITA**) pada bilah navigasi atas berjalan akurat secara *real-time*.
* **Temuan 1 (Sinkronisasi Data):** Kartu ringkasan permohonan data **PTSP** dan tabel monitoring pada halaman utama menampilkan nilai `0` (kosong), padahal di dalam modul operasional sudah tercatat **1 permohonan aktif**.
* **Temuan 2 (Antarmuka/UI):** Judul pada kartu Indikator Kinerja Utama (**IKU**) di sisi kanan mengalami pemotongan teks (*text truncation*).
* **Rekomendasi Perbaikan:**
  1. Menyelaraskan kueri penyaringan status (*filter query*) antara tampilan ringkasan dashboard dengan database modul PTSP serta memperbarui mekanisme *cache*.
  2. Menyesuaikan aturan CSS `text-wrap` dan proporsi ukuran font pada komponen kartu IKU.

![Validasi Dashboard PTSP](assets/validasi-dashboard-ptsp.png)

---

### 2. Analisis Performa & Struktur Kode — Halaman Utama Publik
* **Temuan Teknis:** Skor *Performance* berada pada rentang **28–30** dengan waktu muat **LCP mencapai 6,5 detik**. Berdasarkan inspeksi struktur HTML di DevTools, ditemukan empat faktor penghambat utama:
  1. Penggunaan lapisan penutup layar awal (`#public-page-loader` / *Native Pre-Render Transition Mask*) yang menahan tampilan konten utama.
  2. Ukuran gambar latar gedung pada *Hero Banner* (Segmen 1) dan foto berita yang belum terkompresi optimal.
  3. Banyaknya blok `<script>` *inline* (jam dual WITA/UTC, teks dinamis, dan *Master Controller Auto-Refresh*) yang dieksekusi beruntun di awal pemuatan.
  4. Seluruh segmen widget data *real-time* (Segmen 2) dimuat sekaligus tanpa pemuatan bertahap.
* **Rekomendasi Perbaikan:**
  1. Mengonversi dan mengompresi gambar banner/berita ke format modern (**WebP**).
  2. Menerapkan teknik *lazy loading* pada segmen widget bagian bawah layar.
  3. Menunda eksekusi skrip non-kritis menggunakan atribut `defer` dan mengevaluasi kebutuhan *pre-render loader*.

![Inspeksi DevTools Halaman Utama](assets/devtools-html-analysis.png)

---

### 3. Evaluasi Standar Keamanan Kode (*Best Practices*) & Layanan Gempabumi
* **Temuan Best Practices (Skor 58 Desktop):** Penempatan skrip *inline* secara langsung di dokumen HTML tanpa konfigurasi ketat *Content Security Policy* (**CSP**) serta pemanggilan aset pustaka pihak ketiga versi lama menurunkan skor standar keamanan web.
* **Evaluasi Layanan Gempabumi:** Menunjukkan kualitas informasi publik yang sangat baik dengan skor **SEO 100** dan **Accessibility 93**, namun skor *Performance* (**60–62**) masih dapat ditingkatkan dengan menerapkan pemuatan bertahap pada komponen peta interaktif agar lebih ringan diakses melalui perangkat seluler.

![Hasil Uji Lighthouse Publik](assets/lighthouse-publik.png)

---

## 📂 Struktur Repositori

```text
bmkg-gowa-web-audit/
├── README.md                          # Dokumentasi utama studi kasus portofolio
├── docs/
│   └── Portofolio_Audit_BMKG_Aldi.pdf # Dokumen laporan studi kasus versi PDF
└── assets/
    ├── validasi-dashboard-ptsp.png    # Bukti temuan sinkronisasi data PTSP & kartu IKU
    ├── devtools-html-analysis.png     # Bukti inspeksi struktur kode HTML & CSS
    └── lighthouse-publik.png          # Bukti skor Google Lighthouse halaman publik

