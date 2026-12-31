# SIP-RKT & RKJM 2027 — KEMENDIKDASMEN • @REF2027

**Sistem Informasi Penyusunan RKT & RKJM Berbasis Rapor Pendidikan** adalah aplikasi web mandiri tanpa proses build untuk menyusun dokumen **Rencana Kerja Tahunan (RKT 2027)**, **RKAS 2027**, dan **RKJM 4 Tahun (2027–2030)** berbasis data Rapor Pendidikan dengan keluaran siap cetak **A4 Margin 4-3-3-3 cm Times New Roman** serta ekspor **Microsoft Word (.doc)** dan **Excel (.xlsx)**.

## Fitur Utama
- **Login Multi-Sekolah (NPSN + Password SHA-256)**: Data tersimpan aman dan terisolasi per sekolah di browser (`localStorage`), dilengkapi akun demo (`10604501` / `demo2027`), Backup/Restore JSON, dan Ganti Password.
- **Identitas Dinamis, Logo & Maps Sekolah**: Dukungan unggah Logo Tut Wuri Handayani dan Logo Sebingkai/Pemda, pengaturan tanggal/bulan/tahun penetapan, margin cetak A4 (`4-3-3-3 cm`), serta integrasi **Google Maps Lokasi Sekolah** berdasarkan NPSN, Nama Sekolah, atau Latitude/Longitude yang opsional disertakan di laporan.
- **Rapor Pendidikan (IRB) & Konversi Otomatis**: Impor Excel/CSV atau input manual, lalu konversi otomatis menjadi program RKT 2027, RKAS 2027, dan RKJM 4 Tahun.
- **Dana BOSP Fleksibel**: Pagu BOSP Reguler dapat diedit manual maupun dihitung otomatis (`Jumlah Siswa × Tarif BOSP`), ditambah kolom BOSP Kinerja / SiLPA / Sumber Lain.
- **Output Dokumen Lengkap A4**:
  - **RKT & RKAS 2027**: Cover, Lembar Pengesahan, Kata Pengantar, Daftar Isi, BAB I–V, dan 6 Lampiran lengkap.
  - **RKJM 4 Tahun (2027–2030)**: Cover, Lembar Pengesahan, Kata Pengantar, Daftar Isi, BAB I–V berisi Peta Jalan Mutu Rapor Pendidikan, Program Strategis 8 SNP, dan Proyeksi Keuangan 4 Tahun.
  - Mendukung **Cetak / Simpan PDF** dan **Export Word (.doc)**.

## Struktur Repository
```text
sip-rkt-rkjm-2027/
├── index.html       # Aplikasi lengkap (HTML + CSS + JS)
├── vercel.json      # Konfigurasi routing, keamanan & caching Vercel
├── package.json     # Metadata proyek & script preview lokal
├── .gitignore       # Filter file Git
└── README.md        # Panduan penggunaan & deployment
```

## Cara Deploy ke Vercel
1. Buka `https://vercel.com/new` dan masuk menggunakan akun **GitHub**.
2. Pilih repository **`sip-rkt-rkjm-2027`**, lalu klik **Import**.
3. Biarkan **Framework Preset** pada pilihan **Other** dan **Build Command** kosong.
4. Klik **Deploy** hingga aplikasi selesai dipublikasikan dan siap diakses secara online.

## Menjalankan Secara Lokal
Buka file `index.html` langsung di browser modern seperti Chrome, Edge, atau Firefox, atau jalankan perintah berikut jika Node.js sudah terpasang:
```bash
npm run dev
```
Kemudian buka `http://localhost:3000`.
