# 📊 RubrikBersama — Penilaian Guru Modern

> Aplikasi web untuk menyusun, menduplikasi, membagikan, dan menggunakan ulang rubrik penilaian — untuk esai, proyek, praktik, maupun presentasi.

<img width="959" height="538" alt="Screenshot 2026-12-31 165359" src="https://github.com/user-attachments/assets/605bcdd5-30b1-4528-a65a-87d763e38119" />

🔗 **Live Demo:** https://novri3h.github.io/RubrikBersama/
📦 **Repo:** https://github.com/novri3h/RubrikBersama

## 📌 Tentang Proyek

**RubrikBersama** adalah web app "pustaka rubrik" yang membantu guru membuat dan mengelola rubrik penilaian secara terstruktur. Setiap rubrik terdiri dari kriteria, level pencapaian, deskriptor, dan bobot — sehingga penilaian menjadi **transparan, konsisten, dan dapat dipakai ulang** antar kelas atau antar guru.

- **Nama Aplikasi:** RubrikBersama
- **Subtitle:** Penilaian Guru Modern
- **Tagline:** *"Susun, duplikasi, bagikan, dan pakai ulang rubrik untuk esai, proyek, praktik, maupun presentasi."*
- **Target:** Guru SMP & SMA (terlihat dari contoh: rubrik IPA untuk SMP, esai Bahasa Indonesia untuk SMA)
- **Prinsip:** Offline-first, penyimpanan lokal, ekspor/impor JSON untuk berbagi.

## 🧭 Navigasi Aplikasi (Sidebar)

### Menu Utama
| Ikon | Menu | Fungsi |
|---|---|---|
| 📖 | **Pustaka & Filter** | Lihat & cari semua rubrik yang tersedia (aktif) |
| ✏️ | **Editor Tabel Rubrik** | Buat/edit rubrik dalam bentuk tabel interaktif |
| 🧮 | **Kalkulator Penilaian** | Hitung nilai akhir siswa berdasarkan rubrik |
| 👥 | **Kelas & Siswa** | Kelola daftar kelas dan data siswa |

### Panel Bawah Sidebar
| Elemen | Fungsi |
|---|---|
| 💾 **Penyimpanan Lokal** — 5.4 KB | Indikator kapasitas data tersimpan + progress bar |
| ☀️ **Mode Terang** | Toggle dark/light mode |
| 🔄 **Reset Data Dummy** | Kembalikan ke data contoh |

## 📚 Pustaka Rubrik Penilaian (Dashboard)

### 🔝 Header
- **Judul:** "Pustaka Rubrik Penilaian"
- **Deskripsi:** "Susun, duplikasi, bagikan, dan pakai ulang rubrik untuk esai, proyek, praktik, maupun presentasi."

### ⚡ Tombol Aksi Cepat (kanan atas)
| Tombol | Fungsi |
|---|---|
| ⬇️ **Ekspor JSON** | Unduh semua rubrik ke file JSON (untuk backup/bagikan) |
| ⬆️ **Impor JSON** | Muat rubrik dari file JSON |
| ➕ **Buat Rubrik Baru** | Mulai membuat rubrik dari nol |

### 🔍 Filter Bar
Empat kontrol untuk menyaring pustaka rubrik:

| Filter | Tipe | Opsi |
|---|---|---|
| 🔎 **Cari judul atau mapel...** | Search input | Ketik kata kunci |
| **Mapel:** Semua | Dropdown | Filter per mata pelajaran |
| **Jenjang:** Semua | Dropdown | SD · SMP · SMA |
| **Jenis:** Semua | Dropdown | Esai · Proyek · Praktik · Presentasi |

### 🎴 Kartu Rubrik

#### Kartu 1: Rubrik Presentasi Proyek IPA
| Elemen | Nilai |
|---|---|
| **Badge Jenjang** | 🟢 SMP |
| **Badge Mapel** | 🔵 IPA |
| **Badge Jenis** | 🟣 Presentasi |
| **Judul** | Rubrik Presentasi Proyek IPA |
| **Deskripsi** | Digunakan untuk menilai presentasi hasil proyek eksperimen/observasi IPA secara berkelompok. |
| **Kriteria** | 4 Kriteria |
| **Bobot** | 100% |
| **Penilaian** | 2 Penilaian (sudah dipakai 2×) |
| **Aksi** | ✏️ Edit · 🧮 Mulai Nilai · 📋 Duplikat · 🗑️ Hapus |

#### Kartu 2: Rubrik Esai Bahasa Indonesia
| Elemen | Nilai |
|---|---|
| **Badge Jenjang** | 🟢 SMA |
| **Badge Mapel** | 🔵 Bahasa Indonesia |
| **Badge Jenis** | 🟣 Esai |
| **Judul** | Rubrik Esai Bahasa Indonesia |
| **Deskripsi** | Rubrik penilaian tulisan esai argumentatif untuk melatih literasi dan penalaran kritis siswa. |
| **Kriteria** | 4 Kriteria |
| **Bobot** | 100% |
| **Penilaian** | 3 Penilaian (sudah dipakai 3×) |
| **Aksi** | ✏️ Edit · 🧮 Mulai Nilai · 📋 Duplikat · 🗑️ Hapus |

## ✨ Fitur Unggulan

1. **Pustaka Rubrik Terpusat** — Semua rubrik tersimpan dalam satu tempat, mudah dicari & difilter.
2. **Editor Tabel Interaktif** — Buat rubrik dengan kriteria, level, deskriptor, dan bobot dalam bentuk tabel.
3. **Kalkulator Penilaian** — Hitung nilai akhir siswa otomatis berdasarkan rubrik yang dipilih.
4. **Duplikasi Rubrik** — Salin rubrik yang sudah ada untuk dimodifikasi (hemat waktu).
5. **Ekspor/Impor JSON** — Bagikan rubrik antar guru atau backup data.
6. **Filter Multi-Dimensi** — Cari berdasarkan judul, mapel, jenjang, dan jenis tugas.
7. **Tracking Penggunaan** — Lihat berapa kali rubrik sudah dipakai untuk penilaian.
8. **Penyimpanan Lokal** — Data tersimpan di `localStorage`, tidak butuh server.
9. **Dark Mode Default** — Nyaman untuk mata, dengan toggle ke Mode Terang.
10. **Reset Data Dummy** — Kembalikan ke contoh untuk eksplorasi.

## 🎨 Desain UI/UX

### Palet Warna (Dark Mode)
| Elemen | Warna |
|---|---|
| Background utama | `#020617` (slate-950, sangat gelap) |
| Sidebar | `#0f172a` (slate-900) |
| Panel/kartu | `#0f172a` dengan border `#1e293b` |
| Aksen primer | `#14b8a6` (teal/emerald) |
| Badge Jenjang | Hijau (`#10b981`) |
| Badge Mapel | Biru (`#3b82f6`) |
| Badge Jenis | Ungu (`#8b5cf6`) |
| Teks primer | `#f1f5f9` (slate-100) |
| Teks sekunder | `#94a3b8` (slate-400) |

### Gaya Visual
- **Tema:** Dark mode profesional, mirip dashboard SaaS modern
- **Layout:** Sidebar kiri (240px) + konten utama fleksibel
- **Kartu:** Rounded corners (~12px), border tipis, shadow halus
- **Tipografi:** Sans-serif modern (Inter / system-ui)
- **Ikon:** Outline icons (Lucide/Feather style) + emoji
- **Responsif:** Sidebar bisa di-collapse di mobile

## 🛠️ Tech Stack (Disarankan)

- **HTML5** + **CSS3** (custom properties untuk theming)
- **JavaScript** vanilla atau framework (React/Vue)
- **Penyimpanan:** `localStorage` / `IndexedDB`
- **Ekspor/Impor:** File API (JSON)
- **Ikon:** Lucide Icons / Feather Icons
- **Hosting:** GitHub Pages


## 🚀 Cara Menggunakan

1. Buka aplikasi di browser
2. Klik **➕ Buat Rubrik Baru** untuk membuat rubrik pertama
3. Atur **kriteria**, **level pencapaian**, **deskriptor**, dan **bobot** di Editor Tabel
4. Simpan rubrik — otomatis muncul di Pustaka
5. Gunakan **Filter** untuk mencari rubrik berdasarkan mapel/jenjang/jenis
6. Klik **🧮 Mulai Nilai** untuk menilai siswa dengan rubrik tersebut
7. **Duplikasi** rubrik yang sudah ada untuk variasi baru
8. **Ekspor JSON** untuk membagikan rubrik ke guru lain
9. Kelola **Kelas & Siswa** untuk data penilaian
10. Rutin **Cadangkan** data via Ekspor JSON

## 🎯 Target Pengguna

- 👨‍🏫 Guru SMP & SMA (multi-mata pelajaran)
- 👩‍🏫 Koordinator kurikulum untuk standarisasi rubrik
- 🏫 MGMP (Musyawarah Guru Mata Pelajaran) untuk berbagi rubrik

## 📄 Lisensi

[![MIT license](https://img.shields.io/badge/License-MIT-blue.svg)](https://lbesson.mit-license.org/) [![GitHub](https://badgen.net/badge/icon/github?icon=github&label)](https://github.com)

## Credit
> 𝕋𝕣𝕚 𝕙𝕒𝕣𝕥𝕠𝕟𝕠


[![My Blogs](https://img.shields.io/badge/Blogger-FF5722?style=for-the-badge&logo=blogger&logoColor=white)](https://bit.ly/M-UMKM) [![Tik Tok](https://img.shields.io/badge/TikTok-000000?style=for-the-badge&logo=tiktok&logoColor=white)](https://www.tiktok.com/@_.n.a.d_) [![Facebook](https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/semut.nunggings/) [![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/nadhif.studio/) [![Twitter](https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white)](https://www.twitter.com/@ThE_dUduLs/)
