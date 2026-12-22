# 🎓 Portal Pengumuman Peringkat Siswa — SDN Pule 1 Kec. Kandat

Aplikasi web berbasis HTML tunggal (*Single-Page WebApp*) untuk mengecek hasil pengumuman peringkat kelas secara mandiri oleh siswa maupun orang tua dengan hanya memasukkan **NISN (Nomor Induk Siswa Nasional)**.

---

## ✨ Fitur Utama

- **Pencarian Cepat Berbasis NISN**: Siswa cukup mengetikkan 10 digit NISN (otomatis memfilter input angka saja).
- **Tampilan Podium Dinamis**:
  - 🥇 **Peringkat 1**: Tema kartu Emas + animasi konfeti selebrasi.
  - 🥈 **Peringkat 2**: Tema kartu Perak + animasi konfeti selebrasi.
  - 🥉 **Peringkat 3**: Tema kartu Perunggu + animasi konfeti selebrasi.
  - 🎓 **Peringkat Lainnya**: Tema kartu Biru Akademik dengan pesan motivasi.
- **Detail Capaian Belajar**: Menampilkan nama lengkap siswa, kelas, peringkat dari total siswa sekelas, jumlah nilai, dan nilai rata-rata.
- **Cetak / Simpan Bukti PDF**: Dilengkapi tombol **Cetak Bukti** yang otomatis merapikan tampilan saat dicetak atau disimpan sebagai PDF.
- **Desain Mobile-First & Responsif**: Nyaman dibuka melalui ponsel maupun komputer tanpa perlu instalasi aplikasi tambahan.

---

## 📁 Struktur File Repositori

```text
rangking/
├── index.html                 # File utama aplikasi web (HTML, CSS Tailwind, & Data JS)
├── IMG-20251220-WA0002.jpg    # File logo resmi SDN Pule 1 Kec. Kandat
├── LICENSE.md                 # Dokumen lisensi MIT
└── README.md                  # Dokumentasi penggunaan aplikasi
```

> **Catatan**: Pastikan file logo `IMG-20251220-WA0002.jpg` berada dalam satu folder yang sama dengan `index.html`.

---

## 🛠️ Cara Mengubah Data Nilai & Peringkat

Aplikasi ini menggunakan penyimpanan data manual langsung di dalam file `index.html` sehingga ringan dan dapat dijalankan tanpa database eksternal:

1. Buka file **`index.html`** menggunakan editor teks (Notepad, VS Code, atau langsung melalui tombol *Edit* di GitHub).
2. Gulir ke bagian bawah kode dan temukan variabel **`DATA_SISWA`**:
   ```javascript
   const DATA_SISWA = [
     { nisn: "0141000001", nama: "AHMAD ZAKI PRATAMA", kelas: "Kelas 5B", peringkat: 1, jumlahNilai: 912, rataRata: "91,2" },
     { nisn: "0141000002", nama: "AISYAH PUTRI RAMADHANI", kelas: "Kelas 5B", peringkat: 2, jumlahNilai: 898, rataRata: "89,8" },
     // Tambahkan data siswa lainnya di bawah baris ini...
   ];
   ```
3. Sesuaikan **NISN**, **Nama**, **Kelas**, **Peringkat**, **Jumlah Nilai**, dan **Rata-Rata** sesuai dengan leger nilai kelas.
4. Untuk mengubah keterangan semester atau tahun ajaran, ubah teks berikut pada bagian header `index.html`:
   ```html
   <span>SEMESTER 1 • TAHUN AJARAN 2026/2027</span>
   ```
5. Simpan perubahan (*Save* / *Commit changes*).

---

## 🌐 Cara Online-kan Gratis via GitHub Pages

1. Buka tab **Settings** pada repositori GitHub ini.
2. Pilih menu **Pages** di bilah sisi kiri.
3. Pada bagian **Build and deployment > Branch**, pilih **`main`** dan folder **`/ (root)`**, lalu klik **Save**.
4. Tunggu beberapa saat hingga tautan website muncul (contoh: `https://sahrulalwi20.github.io/rangking/`), lalu bagikan tautan tersebut kepada siswa/wali murid.

---

## 📄 Lisensi

Proyek ini menggunakan lisensi **MIT License** — silakan lihat file [LICENSE.md](LICENSE.md) untuk detail selengkapnya.

---
*Dikembangkan untuk **SDN Pule 1 Kec. Kandat**, Kab. Kediri.*