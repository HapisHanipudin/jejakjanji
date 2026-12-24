# Dokumentasi JejakJanji

## Produk dan data

- [Spesifikasi produk](product-spec.md): tujuan, pengguna, aturan, dan ruang lingkup
- [Sumber data](SOURCES.md): dokumen resmi, versi, dan tanggal cek
- [Format CSV](../data/README.md): kolom `program.csv` dan `bidang_urusan.csv`
- [Pemeriksaan rujukan PPID](ppid-review.md): dasar tenggat 10 dan 7 hari kerja, masih menunggu tinjauan hukum

## Teknis

- [Panduan pengembangan](development.md): perintah, rute web, endpoint API, dasbor admin, dan cara menambah daerah
- [Keputusan](DECISIONS.md): pilihan teknis dan produk beserta alasannya
- [Deployment](DEPLOYMENT.md): Cloudflare Workers, Hyperdrive, dan Neon
- [Sistem desain](../DESIGN.md): token, tipografi, dan komponen

## Status dan catatan verifikasi

[Status proyek](status.md) merangkum yang sudah tersedia dan yang masih terbuka. Catatan di bawah menggambarkan keadaan pada tanggalnya, bukan kondisi terbaru.

| Catatan                                           | Tanggal         | Isi                                                 |
| ------------------------------------------------- | --------------- | --------------------------------------------------- |
| [First draft](first-draft-verification.md)        | 28 Oktober 2026 | Data awal, enam layar, dan deployment API pertama   |
| [Multi-daerah](multi-daerah-verification.md)      | 3 November 2026 | Struktur per daerah, migrasi, dan rollback          |
| [Preview](preview-verification.md)                | 3 November 2026 | Worker preview, migrasi development, dan uji publik |
| [Lokasi](location-verification.md)                | 3 November 2026 | Perbaikan saran lokasi                              |
| [Motion](motion-verification.md)                  | 3 November 2026 | Animasi dan interaksi                               |
| [Refinement UI/UX](ui-refinement-verification.md) | 3 November 2026 | Audit dan perbaikan tampilan                        |
| [Demo alur landing](landing-flow-verification.md) | 4 November 2026 | Demo lima langkah di landing                        |
| [Navbar](navbar-verification.md)                  | 5 November 2026 | Header mengambang                                   |
| [Polish landing](unslop-landing-verification.md)  | 5 November 2026 | Perapian landing                                    |
| [Redesign](redesign-verification.md)              | 5 November 2026 | Penyelarasan dengan Figma                           |

## Gambar

- `images/` dipakai di README. Isinya potongan dari `screenshots/redesign-v2/` (5 November 2026).
- `screenshots/data-asli/` dan `screenshots/redesign*/` adalah bukti pada catatan verifikasi di atas.
- `screenshots/contoh-data-fiktif/` berisi data rekaan untuk uji tampilan. Jangan dipakai di materi publik.
