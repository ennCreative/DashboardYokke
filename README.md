# Dashboard Yokke

Dashboard Incoming EDC, Akuisisi Livin’ Food, dan Pengajuan Info Change untuk ADO Denpasar.

## Isi repo

| File | Fungsi |
|---|---|
| `index.html` | Seluruh aplikasi (login, menu per role, form, dashboard) |
| `logo-yokke.png` | Logo Yokke |
| `icon-192.png`, `icon-512.png` | Ikon saat dipasang di HP |
| `manifest.webmanifest` | Supaya bisa dipasang sebagai aplikasi di HP |
| `sw.js` | Menyimpan tampilan supaya cepat dibuka |

## Cara upload ke GitHub

1. Buat repo baru di akun **ennCreative**, misalnya `yokke` (Public).
2. Klik **Add file › Upload files**, lalu seret semua file di folder ini. Klik **Commit changes**.
3. Buka **Settings › Pages**. Di **Branch**, pilih `main` dan folder `/ (root)`, lalu **Save**.
4. Setelah 1–2 menit, dashboard bisa dibuka di `https://enncreative.github.io/yokke/`.

## Akun

- Akun pertama yang mendaftar otomatis menjadi **Admin Raja**. Daftarkan akunmu dulu sebelum link dibagikan.
- Akun berikutnya berstatus **Menunggu** sampai Admin Raja memberi role dan mengaktifkan lewat menu **Pengguna**.

## Database

Database memakai Supabase project `yokke-dashboard`. Alamat dan kunci publiknya sudah ada di `index.html`, jadi tidak perlu diubah.
