# Templat tema 2FA

<!-- README_LANGUAGE_NAV_START -->

[English](../../README.md) · [简体中文](../zh-CN/README.md) · [繁體中文](../zh-TW/README.md) · [日本語](../ja/README.md) · [한국어](../ko/README.md) ·
[Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (Brasil)](../pt-BR/README.md) · [Italiano](../it/README.md) ·
[Русский](../ru/README.md) · [Türkçe](../tr/README.md) · **[Bahasa Indonesia](README.md)** · [Tiếng Việt](../vi/README.md) · [ไทย](../th/README.md)

<!-- README_LANGUAGE_NAV_END -->

Templat tema v2 (`themeApiVersion: 2`, `kind: "app"`, SDK API 1) ini memungkinkan Anda merancang seluruh antarmuka [2FA](https://github.com/wuzf/2fa) 2.0.0 atau lebih baru. Anda bisa langsung memasangnya. Tersedia daftar akun biasa atau berkelompok, pencarian, pengurutan, filter layanan, penyalinan kode saat ini dan berikutnya, hitung mundur, penghitung HOTP dengan penanganan kesalahan, menu akun, halaman **Kelola**, pesan status, versi, dan tautan proyek. Templat mendukung 15 bahasa, mode terang dan gelap, serta navigasi papan ketik. Desainnya sederhana agar mudah disesuaikan.

## 1. Prasyarat

- [Node.js](https://nodejs.org/) 20 atau lebih baru
- [git](https://git-scm.com/)

## 2. Buat repositori sendiri

Di GitHub, pilih **Use this template → Create a new repository** atau klon templat ini.

```sh
git clone https://github.com/wuzf/2fa-theme-template my-2fa-theme
cd my-2fa-theme
```

Di `LICENSE`, ganti nama pemegang hak cipta pada baris `Copyright (c) 2026 2FA Theme Contributors` dengan nama Anda.

## 3. Pasang dependensi

```sh
npm ci
```

## 4. Buka lingkungan pengembangan

```sh
npm run dev
```

Buka <http://127.0.0.1:4201>. Jika port sudah dipakai, gunakan `PORT=4300 npm run dev`. Lingkungan ini menggunakan akun contoh dan jam simulasi. Panggilan hanya dicatat tanpa menyalin atau menyimpan data. Teks aplikasi utama hanya tersedia dalam bahasa Inggris. Setelah menyesuaikan tata letak, uji di instans nyata pada langkah 10.

Tautan di bagian atas mengaktifkan mode gelap, bahasa Mandarin, dan tampilan ringkas. Anda dapat menyimulasikan pemuatan, daftar kosong, kegagalan baca, sesi berakhir, login belum dikonfirmasi, perubahan tertunda saat offline, akun tersembunyi, dan HOTP yang perlu diperiksa. Anda juga bisa menambahkan `?state=offline&scheme=dark&lang=zh-CN` ke URL.

## 5. Struktur dan perubahan awal

| Lokasi                  | Fungsi                                                                                              |
| ----------------------- | --------------------------------------------------------------------------------------------------- |
| `theme.config.js`       | **Mulai di sini.** Manifes dengan ID, nama, versi, pembuat, deskripsi, berkas gaya, dan pengaturan. |
| `src/theme.js`          | Struktur halaman, kartu akun, pesan status, dan peristiwa. Cari tanda `Customise:`.                 |
| `src/menu.js`           | Grup, fitur aplikasi utama, dan urutannya di halaman **Kelola**.                                    |
| `src/i18n.js`           | Teks tema dalam 15 bahasa, kunci teks aplikasi utama, dan teks cadangan bahasa Inggris.             |
| `src/hostAppearance.js` | Warna, sudut, dan fon dialog, menu, serta notifikasi aplikasi utama. Sesuaikan dengan `tokens.css`. |
| `src/styles/tokens.css` | Variabel warna, fon, dan jarak untuk mode terang dan gelap.                                         |
| `src/styles/theme.css`  | Tata letak dan gaya komponen.                                                                       |
| `dev/`                  | Lingkungan pengembangan yang dikecualikan dari paket.                                               |
| `scripts/`              | Skrip build, server pengembangan, validasi, dan pengujian.                                          |
| `tests/`                | Pengujian.                                                                                          |

1. Ubah `id`, `name`, `author`, `description` di `theme.config.js` dan mulai `version` dari `0.1.0`. Pertahankan `id` setelah publikasi karena nilainya menandai seri tema.
2. Ganti `#/theme/my-2fa-theme/` dengan `#/theme/<id>/` di `src/theme.js` dan ubah `name` di `package.json`.
3. Samakan warna di kedua berkas (`src/styles/tokens.css` + `src/hostAppearance.js`). Pengujian membandingkan keduanya.
4. Jika mengganti awalan kelas `tpl-`, perbarui JS, CSS, dan pengujian sekaligus.

## 6. Aturan validasi dan penggunaan

- **Jangan menghitung kode sendiri.** Tampilkan hanya `otp.current` / `otp.next` dari snapshot. Dalam satu klik, panggil `sdk.otp.readCopyTarget()` → `sdk.otp.copy()` tanpa `await` di antaranya. Kembalikan tiket apa adanya. Jangan menyimpan, menyalin, atau membuatnya sendiri.
- Untuk menambah, mengedit, menghapus, mengimpor, mengekspor, mengatur, masuk, dan keluar, buka dialog aplikasi utama dengan `sdk.host.open()`. Jangan panggil `/api/` secara langsung.
- **Jangan ulangi HOTP secara otomatis.** Jika hasil belum pasti atau perlu diperiksa, tampilkan status dan biarkan pengguna memilih **Periksa status penghitung** (`sdk.otp.reconcile()`).
- Sertakan semua dependensi dalam paket. Jangan memuat CDN, fon, gambar, CSS, atau JS jarak jauh. Hanya JS, CSS, JSON, PNG, JPEG, WebP, GIF, WOFF2 serta TXT dalam `licenses/` yang diizinkan. Kecualikan HTML, SVG, dan peta sumber.
- Semua berkas yang diterbitkan dapat dibaca publik. Jangan sertakan kunci, token, atau data pribadi.
- Batasi gaya pada `.tpl-theme` agar dialog aplikasi utama tidak terpengaruh. Gunakan `:hover` hanya dalam `@media (hover: hover)` dan tambahkan `:active` dengan selektor yang sama dalam `@media (hover: none)`. Pertahankan `[hidden] { display: none !important }` dan `:focus-visible` yang jelas.
- Sediakan teks tema dalam 15 bahasa. Ambil nama fitur aplikasi utama melalui `sdk.i18n.t(key)`.
- Setiap pengaturan v2 hanya memiliki satu label tetap. Gabungkan bahasa Mandarin dan Inggris seperti `"信息密度 / Density"`.
- Gunakan rute `#/theme/<id>/...` saja. Jangan daftarkan Service Worker atau hapus cache. Untuk memuat ulang, gunakan `sdk.lifecycle.requestReload()` sebagai pengganti `location.reload()`.
- Tampilkan opsi masuk yang sesuai untuk sesi yang sudah berakhir atau login yang belum dikonfirmasi. Jangan mengganti status nyata dengan data contoh.

## 7. Pengujian

```sh
npm test
```

`npm test` menjalankan berkas di `tests/` secara berurutan, masing-masing dalam proses terpisah dengan batas 512 MB dan 180 detik. Hindari `node --test tests/`. Jika perbandingan DOM gagal, Node mencetak seluruh graf objek happy-dom sehingga memori bisa habis. Gunakan perintah berikut untuk memfilter nama berkas dengan batas yang sama.

```sh
npm test -- menu-order
```

Untuk satu berkas, tetap tetapkan batas memori.

```sh
node --max-old-space-size=512 --test tests/menu-order.test.js
```

Bandingkan elemen DOM dengan `assert.ok(a === b)` dan hindari `assert.equal(a, b)`. Tanpa `HOST_ROOT`, pengujian yang memerlukan proyek utama dilewati (langkah 9). Periksa format dengan `npm run format:check` dan perbaiki dengan `npm run format`.

## 8. Pembuatan paket

```sh
npm run build
```

Paket, checksum, dan manifes dihasilkan secara berurutan sebagai `dist/2fa-theme.zip`, `dist/2fa-theme.zip.sha256`, `dist/2fa-theme.json`. Build mendata berkas dan menghitung ukuran serta SHA-256 dari byte sebenarnya. Sumber yang sama menghasilkan ZIP identik. Seluruh isi `src/` disertakan. Letakkan fon dan gambar di `assets/` serta lisensinya di `licenses/`. Berkas `LICENSE` disertakan sebagai `licenses/LICENSE.txt`.

## 9. Validasi dengan proyek utama

Klon 2FA sejajar dengan direktori templat lalu pasang dependensinya.

```sh
git clone https://github.com/wuzf/2fa ../2fa
npm ci --prefix ../2fa
```

Periksa paket dengan pengimpor asli 2FA dan jalankan pengujian dengan skrip aplikasi utama.

```sh
HOST_ROOT=../2fa npm run test:host
HOST_ROOT=../2fa npm test
```

Windows PowerShell

```powershell
$env:HOST_ROOT = '../2fa'
npm run test:host
npm test
```

Jika berhasil, `test:host` menampilkan ID tema dan `packageId` (hash isi paket).

## 10. Uji di instans Anda

Buka **Tampilan dan tema → Impor tema** di instans Anda dan pilih `dist/2fa-theme.zip`. Setelah pemasangan, lihat pratinjau dengan data contoh (berlaku lima menit), tekan **Terapkan tampilan** lalu periksa hal berikut.

- Lebar 320 / 390 / 768 / 1440, mode terang dan gelap, nama panjang, dan beberapa bahasa.
- Daftar berkelompok dan biasa, semua urutan, pencarian, serta filter layanan.
- Penyalinan kode saat ini dan berikutnya, penyalinan HOTP dan pemeriksaan penghitung.
- Menu akun, semua entri di **Kelola**, papan ketik, dan kembalinya fokus saat dialog ditutup.
- Menyimpan perubahan, pemberitahuan sinkronisasi tertunda saat offline, keluar dan masuk kembali.
- Jika ada masalah, `https://your-domain/?safeMode=1` menonaktifkan tema untuk sementara.

## 11. Publikasi

- **Katalog sendiri.** Di repositori GitHub publik, letakkan `catalog.json` di akar cabang `main` dan paket di `themes/<id>/2fa-theme.zip`. Gunakan `npm run catalog` dari katalog resmi untuk membuat indeks. Pengguna dapat menambahkan `owner/repository` di **Tampilan dan tema → Katalog tema** lalu memasang tema.
- **Katalog komunitas resmi.** Ikuti `CONTRIBUTING.md` di [wuzf/2fa-theme-mytheme](https://github.com/wuzf/2fa-theme-mytheme) dan kirim PR dengan `2fa-theme.zip`, `theme.json`, `LICENSE` dalam `themes/<id>/`.

## 12. Memperbarui tema

Pertahankan `id`, naikkan `version` di `theme.config.js` (SemVer, `0.1.0` → `0.2.0`), buat ulang paket lalu impor kembali atau perbarui katalog. Paket dengan ID yang sama menggantikan versi terpasang. Pertahankan `key` dan tipe setiap pengaturan agar preferensi pengguna tersimpan. Penambahan `capabilities` menghentikan pembaruan otomatis tema.

## 13. Referensi

- [THEME_APP_SDK.md](https://github.com/wuzf/2fa/blob/main/docs/THEME_APP_SDK.md) menjelaskan pemasangan antarmuka, format paket, snapshot dan metode SDK, titik masuk aplikasi utama, dan pemeriksaan sebelum rilis.
- [THEMES.md](https://github.com/wuzf/2fa/blob/main/docs/THEMES.md) membahas pemasangan, katalog, pembaruan otomatis, dan mode aman.

## Lisensi

Templat ini menggunakan lisensi [MIT](../../LICENSE). Cantumkan nama Anda dalam `LICENSE` dan simpan lisensi fon, gambar, serta aset pihak ketiga lainnya dalam `licenses/`.
