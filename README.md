# Jadualku — Edisi Cikgu

Aplikasi jadual waktu mengajar untuk cikgu, bertema **papan kapur + buku rekod cikgu**.
Versi ini ialah reka bentuk baharu (bukan salinan 100% versi asal) tetapi mengekalkan semua fungsi dan data `localStorage` sedia ada (`jadualkelas-v1`).

## Fail

| Fail | Fungsi |
| --- | --- |
| `index.html` | Aplikasi penuh (HTML + CSS + JS dalam satu fail) |
| `manifest.json` | Manifest PWA (nama, ikon, warna tema) |
| `sw.js` | Service worker — cache aplikasi + fon untuk guna luar talian |
| `icon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Ikon aplikasi (epal + tanda semak atas papan kapur) |

## Cara guna

- **Cuba terus:** klik dua kali `index.html` (berfungsi tanpa pelayan, tetapi PWA/offline tidak aktif).
- **Pasang di hosting:** muat naik **semua** fail dalam folder ini ke direktori akar (atau subfolder) hosting statik, kemudian buka melalui `https://`.
- **Pasang sebagai aplikasi (PWA):** buka di Chrome/Edge/Safari → menu pelayar → *Install app* / *Add to Home Screen*. Selepas lawatan pertama, aplikasi boleh dibuka tanpa internet.

## Susun atur responsif (telefon & PC)

| Saiz skrin | Susun atur |
| --- | --- |
| Telefon (`< 600px`) | Satu lajur penuh, navigasi dok di bawah, lembaran borang timbul dari bawah |
| Tablet / skrin sederhana (`600–1099px`) | Satu lajur 600px di tengah, navigasi bawah |
| PC / desktop (`≥ 1100px`) | Dua lajur: papan kapur (header + kelas semasa) di kiri, buku nota (kelas seterusnya) di kanan; rel navigasi melekat di kiri; borang jadi modal di tengah; nota motivasi dalam kad senarai |

## Fungsi

- **Jadual** — memaparkan kelas sedang mengajar (dengan bar kemajuan), kelas seterusnya, atau mesej cuti + jadual hari sekolah berikutnya. Dikemas kini automatik setiap 30 saat.
- **Profil** — foto cikgu (dimampatkan 320px), nama, sekolah, 5 tema papan kapur (Hijau, Biru, Ungu, Pink, Nude), pilihan minggu sekolah (Isnin–Jumaat / Ahad–Khamis).
- **Jadual Saya** — tab hari, tambah / edit / padam waktu dengan semakan ruang kosong, masa tamat selepas masa mula, dan pertindihan.
- Semua data disimpan dalam pelayar peranti (`localStorage`), tiada pelayan diperlukan.
