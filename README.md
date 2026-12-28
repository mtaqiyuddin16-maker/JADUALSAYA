# Jadualku — Edisi Cikgu

Aplikasi jadual waktu mengajar **bulanan** untuk cikgu, bertema **papan kapur + buku rekod cikgu**.
Setiap minggu (Minggu 1–4, serta Minggu 5/6 jika bulan ada lebih 4 minggu) mempunyai jadual sendiri dengan tarikh sebenar. Data disimpan dalam `localStorage` (`jadualkelas-v1`) dan serasi dengan data versi lama.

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
- **Pasang sebagai aplikasi (PWA):** buka di Chrome/Edge/Safari → tab **Profil** → kad **Pasang di Telefon** → tekan **Muat turun aplikasi** (atau menu pelayar → *Install app* / *Add to Home Screen*). Di Android/desktop Chrome, butang itu terus membuka dialog pemasangan asli; di iPhone/iPad dan pelayar lain, langkah manual dipaparkan. Selepas dipasang, ikon Jadualku muncul di skrin utama dan aplikasi boleh dibuka tanpa internet.
- **Selepas kemas kini:** pengguna lama terus mendapat versi baharu apabila online (service worker cache `jadualku-cikgu-v2` menggantikan cache lama secara automatik).

## Jadual bulanan

- **Kalendar minggu** — pilih bulan, tahun (atau anak panah ‹ ›), dan Minggu 1–4. Butang **Minggu 5** dan **Minggu 6** muncul secara automatik bagi bulan yang mempunyai 5 atau 6 minggu (contoh: Disember 2026 ada 5 minggu; November 2026 ada 6 minggu).
- **Peraturan minggu** — seminggu bermula **Isnin**. **Minggu 1** ialah minggu yang mengandungi **1 haribulan**. Setiap minggu memaparkan julat tarikh dan jalur 7 hari dengan tarikh sebenar (contoh: `30 Nov – 6 Dis`).
- **Buka minggu semasa automatik** — berdasarkan tarikh hari ini. Butang **Hari ini** membawa kembali ke bulan dan minggu semasa.
- **Setiap minggu berasingan** — tambah, edit atau padam waktu pada sesuatu minggu tidak mengubah minggu lain. Pertindihan masa disemak dalam minggu yang sama sahaja.
- **Jalur tarikh boleh ditekan** — tekan mana-mana hari (**Isnin** hingga **Ahad**) pada jalur tarikh untuk melihat jadual hari itu pada kad papan kapur dan senarai kelas. Tarikh sebenar hari tersebut dipaparkan (contoh: `Selasa, 22 Disember 2026`) dengan label `MINGGU X`. Hari ini ditanda titik emas; hari cuti memaparkan *"Hari cuti, cikgu!"*.
- **Kelas semasa & seterusnya** — apabila hari ini dipilih pada minggu semasa, kad papan kapur menunjukkan kelas sedang mengajar / seterusnya secara **langsung** (dikemas kini setiap 30 saat). Jika hari lain atau minggu lain dipilih, ia menjadi pratonton jadual hari itu. Tekan **Hari ini**, atau tekan semula tab minggu semasa, untuk kembali ke paparan langsung.
- **Segerak dengan Profil** — hari yang ditekan di Jadual menjadi hari pilihan di Profil, dan sebaliknya (hari cuti di Jadual tidak mengubah hari pilihan Profil).
- **Salin dari minggu lain** — butang pada kad kalendar menyalin semua waktu dari satu minggu ke minggu yang sedang dipilih (minggu destinasi diganti, bukan berganda).
- **Tarikh sebenar di Profil** — tab hari (contoh: `Isn 21 Dis`) dan pilihan hari dalam borang turut memaparkan tarikh bagi minggu yang dipilih.
- **Migrasi data lama** — jadual versi lama (tanpa nombor minggu) dipindahkan secara automatik ke **Minggu 1** tanpa kehilangan data. Minggu lain bermula kosong; gunakan **Salin dari minggu lain** untuk menyalin jadual ke minggu tersebut.

## Susun atur responsif (telefon & PC)

| Saiz skrin | Susun atur |
| --- | --- |
| Telefon (`< 600px`) | Satu lajur penuh, navigasi dok di bawah, lembaran borang timbul dari bawah; **kelas semasa di atas sekali, kelas seterusnya (cth. Kelas Selasa) di tengah, kad Jadual Bulanan di bawah sekali**; butang minggu 3 lajur pada skrin ≤ 359px |
| Tablet / skrin sederhana (`600–1099px`) | Satu lajur 600px di tengah, navigasi bawah; susunan sama seperti telefon (kelas → kelas seterusnya → jadual bulanan) |
| PC / desktop (`≥ 1100px`) | Dua lajur: kiri — papan kapur (header) + kelas semasa; kanan — kalendar bulanan di atas + buku nota (kelas seterusnya); rel navigasi melekat di kiri; borang & salin jadi modal di tengah; nota motivasi dalam kad senarai |

## Fungsi lain

- **Jadual** — kelas sedang mengajar (dengan bar kemajuan) atau kelas bermula dalam X minit, kelas seterusnya, atau mesej cuti + jadual hari sekolah berikutnya (merentas minggu/bulan mengikut tarikh sebenar). Dikemas kini automatik setiap 30 saat; menukar tarikh (tengah malam) mengemas kini bulan/minggu semasa.
- **Profil** — foto cikgu (dimampatkan 320px), nama, sekolah, 5 tema papan kapur (Hijau, Biru, Ungu, Pink, Nude), pilihan minggu sekolah (Isnin–Jumaat / Ahad–Khamis), pemilih minggu untuk diedit, tab hari bertarikh, tambah / edit / padam waktu dengan semakan ruang kosong, masa tamat selepas masa mula, dan pertindihan.
- **Pasang di Telefon** — kad khas dalam tab Profil dengan butang **Muat turun aplikasi**: guna dialog pemasangan PWA asli bila tersedia (Chrome/Edge Android & desktop), atau papar langkah manual untuk iPhone/iPad Safari dan pelayar lain; apabila sudah dipasang, kad memaparkan status "Aplikasi sudah dipasang di telefon ini".
- Semua data disimpan dalam pelayar peranti (`localStorage`), tiada pelayan diperlukan.

## Struktur data (`localStorage` → `jadualkelas-v1`)

```json
{
  "nama": "Cikgu Ikhwan",
  "sek": "SK [Nama Sekolah]",
  "foto": "",
  "tema": "hijau",
  "nid": 100,
  "minggu": "isn",
  "slot": [
    { "id": 1, "w": 1, "hari": 1, "mula": "07:30", "tamat": "08:30", "sub": "Matematik", "kel": "4 Bestari" }
  ]
}
```

- `w` — nombor minggu (1–6); slot lama tanpa `w` dianggap Minggu 1 dan disimpan semula secara automatik.
- `hari` — `0` Ahad … `6` Sabtu; `minggu` — `isn` (Isnin–Jumaat) atau `ahd` (Ahad–Khamis).
- `tema` tidak dikenali → `hijau`; medan lama yang hilang menggunakan nilai lalai (`Cikgu`, `isn`).
