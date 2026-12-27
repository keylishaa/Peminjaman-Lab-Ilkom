# LabBook Ilkom – Demo Peminjaman Lab Ilmu Komunikasi

Demo web sistem peminjaman studio dan peralatan Laboratorium Ilmu Komunikasi, Universitas Bakrie.
Murni HTML, CSS, dan JavaScript tanpa backend. Data demo disimpan di `localStorage` browser.

## Fitur
- Cek jadwal 4 ruangan per jam, pinjam ruangan (disetujui otomatis jika kosong)
- Katalog alat dengan stok per tanggal, keranjang, dan pengajuan alat
- Status pengajuan dengan linimasa dan kotak email simulasi
- Daftar dan masuk untuk mahasiswa
- Login admin, dashboard (verifikasi, jadwal, inventaris, histori pengecekan), Kelola Admin, dan reset data demo
- Animasi ripple dan bubble saat tombol diklik

## Struktur
- `index.html`: kerangka halaman
- `style.css`: tampilan dan animasi
- `app.js`: logika aplikasi dan data dummy
- `assets/img/`: tempat foto perlengkapan (opsional)

## Menjalankan di komputer
Buka `index.html`, atau jalankan server lokal agar login admin berfungsi penuh:

    npx serve .

## Upload ke GitHub
    git init
    git add .
    git commit -m "Demo peminjaman lab ilkom"
    git branch -M main
    git remote add origin https://github.com/keylishaa/Peminjaman-Lab-Ilkom.git
    git push -u origin main

Atau di halaman repo klik **Add file → Upload files**, lalu seret seluruh isi folder ini.

## Deploy ke Vercel
1. Buka vercel.com, login dengan GitHub, lalu klik **Add New → Project**.
2. Pilih repo `Peminjaman-Lab-Ilkom`.
3. *Framework Preset*: **Other**. Kosongkan Build Command dan Output Directory, lalu klik **Deploy**.
4. Setiap kali kamu push ke GitHub, situs otomatis diperbarui.

Alternatif: seret folder ini ke app.netlify.com/drop.

## Mengganti ilustrasi dengan foto asli
Setiap alat punya ilustrasi bawaan. Untuk memakai foto, simpan file di `assets/img/` dengan nama sesuai kode alat dan ekstensi `.jpg`:

| Kode | Alat | Kode | Alat |
|---|---|---|---|
| `dsl` | Kamera DSLR | `led` | LED Panel Light |
| `cam` | Kamera Mirrorless | `sof` | Softbox Studio |
| `tri` | Tripod Video | `mic` | Wireless Mic Set |
| `gim` | Gimbal | `sht` | Shotgun Mic |
| `mix` | Portable Mixer | `hp` | Headphone Studio |

Contoh: `assets/img/dsl.jpg`. Jika file ada, foto otomatis tampil menggantikan ilustrasi. Ruangan tidak memakai foto.

## Catatan keamanan
Ini hanya demo. Login admin dicek di browser: kode hanya menyimpan hash SHA-256 (bukan password), tetapi siapa pun tetap bisa membaca kode di GitHub dan mencoba menebak password. Jangan jadikan ini sistem produksi. Untuk sistem sungguhan, login dan data harus ada di server dengan password terenkripsi. Jangan menulis password asli di kode atau README.
