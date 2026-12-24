# Panduan pengembangan

Cara memasang dan menjalankan proyek ada di [README](../README.md#quick-start). Halaman ini berisi rincian untuk yang mengubah kode atau data. Aturan produk dan konvensi kode ada di [AGENTS.md](../AGENTS.md).

## Perintah

| Perintah                            | Fungsi                                                                  |
| ----------------------------------- | ----------------------------------------------------------------------- |
| `bun run dev`                       | API di port 8787 (`wrangler dev`)                                       |
| `bun run dev:web`                   | Web di port 3000, membaca API lewat `API_BASE_URL` di `.env` root       |
| `bun run typecheck`                 | `tsc` untuk root, shared, api, dan web                                  |
| `bun run lint`                      | ESLint dan `prettier --check`                                           |
| `bun run test`                      | Vitest. Jangan pakai `bun test`, itu test runner bawaan bun             |
| `bun run db:generate`               | Buat migrasi baru setelah mengubah `packages/shared/src/schema.ts`      |
| `bun run db:migrate`                | Terapkan migrasi di `drizzle/`                                          |
| `bun run db:seed`                   | Isi data dari `data/*.csv`; aman dijalankan ulang                       |
| `bun run --cwd apps/api cf-typegen` | Perbarui `worker-configuration.d.ts` setelah mengubah `wrangler.toml`   |
| `bun run --cwd apps/web build`      | Build produksi web, lalu jalankan dengan `bun run --cwd apps/web start` |

Tes integrasi database dilewati kecuali `TEST_DATABASE_URL` diisi (lihat `.env.example`). Pakai database kosong terpisah, jangan database pengembangan atau produksi.

## Rute web

| Rute                            | Isi                                                                 |
| ------------------------------- | ------------------------------------------------------------------- |
| `/`                             | Landing umum: pilih daerah, atau saran lokasi dengan persetujuan    |
| `/[daerah]`                     | Beranda daerah: bagan enam bidang urusan dan cakupan kurasi         |
| `/[daerah]/program`             | Daftar program dengan filter `q`, `bidang`, dan `status`            |
| `/[daerah]/program/[kode]`      | Detail: indikator, pagu per tahun, sumber, dan status bukti         |
| `/[daerah]/program/[kode]/ppid` | Draf surat PPID, dibuat di browser                                  |
| `/[daerah]/pelacak`             | Pelacak permohonan di `localStorage`, ekspor dan impor semua daerah |
| `/[daerah]/metodologi`          | Sumber data, aturan status, cara membaca pagu, dan netralitas       |
| `/admin`                        | Dasbor kurator, perlu masuk lewat `/admin/masuk`                    |

- URL selalu menentukan daerah. Slug yang aktif: `dki-jakarta`. Pilihan daerah yang tersimpan tidak pernah mengalihkan halaman.
- Daerah yang terdaftar tetapi belum dikurasi menampilkan keadaan kosong. Slug yang tidak dikenal menghasilkan 404.
- Rute lama `/program`, `/pelacak`, `/metodologi`, dan `/netralitas` dialihkan permanen ke Jakarta; query dipertahankan.
- Saran lokasi memanggil BigDataCloud langsung dari browser setelah pengguna setuju, lalu pengguna mengonfirmasi hasilnya. Pemetaan lokasi baru ada untuk Jakarta.

Berkas yang sering diubah:

| Berkas                          | Isi                                                                    |
| ------------------------------- | ---------------------------------------------------------------------- |
| `apps/web/src/app/tokens.css`   | Token desain: warna, jarak, dan tipografi                              |
| `apps/web/src/content/legal.ts` | Teks hukum dan konstanta tenggat PPID, masih bertanda `TODO-REVIEW`    |
| `apps/web/src/content/site.ts`  | Teks editorial, jumlah program RPJMD beserta sumbernya, kontak koreksi |

## Endpoint API

| Endpoint                                | Keterangan                                                              |
| --------------------------------------- | ----------------------------------------------------------------------- |
| `GET /api/daerah`                       | Daftar daerah dan status kurasinya                                      |
| `GET /api/bidang-urusan`                | Daftar bidang, pagu indikatif 2026 (rupiah penuh), dan proporsi (%)     |
| `GET /api/program`                      | Daftar program. Filter opsional `bidang`, `status`, dan `q`             |
| `GET /api/program/:kode`                | Detail program Jakarta: pagu per tahun (juta rupiah), bukti, dan sumber |
| `GET /api/daerah/:daerah/program/:kode` | Detail program untuk daerah tertentu                                    |
| `GET /api/sumber`                       | Dokumen sumber, versi, dan tanggal cek                                  |

- Daftar bidang, program, dan sumber menerima `?daerah=` berisi kode atau slug, misalnya `31` atau `dki-jakarta`. Bawaannya Jakarta.
- `status` bernilai `ada` atau `belum_diketahui` dan memeriksa bukti pelaksanaan. `q` mencari nama program atau awalan kode.
- Respons yang memuat uang menyertakan `"label": "Pagu indikatif, bukan APBD dan bukan realisasi"`.
- Daerah yang belum dikurasi mengembalikan data kosong (`[]`, atau `null` untuk detail) beserta metadata daerahnya. Daerah tidak dikenal menghasilkan 404. Tidak ada agregasi lintas daerah.
- Error selalu berbentuk `{ "error": { "kode", "pesan", "detail"? } }`.

```sh
curl http://127.0.0.1:8787/api/program
curl http://127.0.0.1:8787/api/program/2.11.11
```

Endpoint `/api/admin/*` dan `/api/auth/*` hanya untuk dasbor kurator. Alasan di balik rancangannya dicatat di [DECISIONS.md](DECISIONS.md).

## Dasbor admin lokal

Halaman publik berjalan tanpa langkah ini. Untuk membuka `/admin`:

1. Isi `BETTER_AUTH_SECRET` di `.env` dengan minimal 32 karakter acak, misalnya dari `openssl rand -base64 32`, lalu jalankan ulang API.
2. Buat akun. Kata sandi minimal 12 karakter:

   ```sh
   ADMIN_PASSWORD='...' bun run admin:create <email> <nama>
   ```

3. Masuk di `http://localhost:3000/admin/masuk`.

Pendaftaran lewat web memang dimatikan. Untuk mengatur ulang kata sandi: `ADMIN_PASSWORD='...' bun run admin:reset-password <email>`.

## Menambah daerah

Kode tidak perlu diubah. Semua langkah dilakukan di dasbor admin, dengan urutan ini:

1. Audit dokumen RPJMD dan RKPD daerah itu, lalu catat di [SOURCES.md](SOURCES.md).
2. **Daerah:** tambahkan kode wilayah, slug, dan nama. Biarkan statusnya belum dikurasi.
3. **Dokumen sumber:** tambahkan dokumen RPJMD dan RKPD. Impor ditolak bila dokumen sumbernya belum ada.
4. **Impor CSV:** impor bidang urusan lebih dulu, lalu program. Tombol "Periksa" memeriksa berkas tanpa menyimpan. Formatnya di [data/README.md](../data/README.md), dengan `daerah_kode` sesuai daerahnya.
5. **Daerah:** ubah status menjadi aktif. Sebelum itu, halaman publik menampilkan keadaan kosong.
6. Periksa `/[slug-daerah]` dan `GET /api/program?daerah=<kode>`.

Jangan mengisi data karangan. `bun run db:seed` hanya untuk data awal Jakarta dan menolak `daerah_kode` selain `31`.
