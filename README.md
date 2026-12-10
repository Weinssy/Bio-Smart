# Bio Smart

Aplikasi web pembelajaran biologi SMA yang dapat langsung digunakan tanpa akun.

**Demo:** https://weinssy.github.io/Bio-Smart/

## Fitur

- **Katalog materi** dengan halaman detail per modul dan diagram interaktif.
- **Kuis** untuk menguji pemahaman. Hasilnya hanya tersimpan selama sesi halaman.
- **Laboratorium virtual** untuk simulasi praktikum.
- **Atlas anatomi 3D** (memerlukan internet).
- **PWA:** materi, diagram, kuis, dan simulasi dapat digunakan offline setelah cache aplikasi tersimpan. Font judul dan ikon dari Google Fonts memerlukan koneksi pada kunjungan pertama.

## Teknologi

React 19, Vite, React Router, Tailwind CSS, Three.js, dan vite-plugin-pwa. Pengujian memakai Node.js test runner dan Playwright.

## Menjalankan

Gunakan Node.js 22.12+ atau 24+.

```bash
git clone https://github.com/Weinssy/Bio-Smart.git
cd Bio-Smart
npm ci
npm run dev
```

| Perintah | Kegunaan |
| --- | --- |
| `npm run dev` | Server pengembangan |
| `npm run build` | Build produksi |
| `npm run preview` | Pratinjau hasil build |
| `npm run lint` | Pemeriksaan kode |
| `npm test` | Tes unit |
| `npm run test:browser` | Tes browser (jalankan `npx playwright install chromium` sekali) |

Jika memakai Chromium yang sudah terpasang, set `PLAYWRIGHT_CHROMIUM_EXECUTABLE` ke path executable-nya.

## Struktur folder

```text
src/
  components/   Komponen antarmuka
  pages/        Halaman aplikasi
  routes/       Definisi rute
  data/         Materi dan soal kuis
  styles/       Gaya per halaman
public/
  images/       Diagram edukasi
  human-atlas/  Penampil dan model anatomi 3D
tests/          Tes unit
e2e/            Tes browser
```

Arah visual mengikuti [DESIGN.md](DESIGN.md).

## Deployment

GitHub Actions menerbitkan build ke GitHub Pages setiap push ke `main`. Tidak diperlukan kredensial akun.

## Atribusi

- Data anatomi: [BodyParts3D, CC BY 4.0](public/human-atlas/ATTRIBUTION.md)
- Diagram dan aset visual: [rincian lisensi](public/images/ATTRIBUTION.md)

## Pengembang

Rifa Zam Zami ([@Weinssy](https://github.com/Weinssy))
