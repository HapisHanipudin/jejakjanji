<h1 align="center">JejakJanji</h1>

<p align="center">
  Transparansi program prioritas dan pagu indikatif RPJMD DKI Jakarta 2025–2029,<br>
  sampai ke halaman PDF sumbernya.
</p>

<p align="center">
  <a href="https://jejakjanji-web.hapishanipudin.workers.dev/"><b>Live Demo</b></a> ·
  <a href="#features">Features</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="./docs/README.md">Docs</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-16-1f4e79?style=flat-square&labelColor=17202a&logo=nextdotjs&logoColor=white" alt="Next.js 16">
  <img src="https://img.shields.io/badge/Hono-Cloudflare_Workers-1f4e79?style=flat-square&labelColor=17202a&logo=hono&logoColor=white" alt="Hono di Cloudflare Workers">
  <img src="https://img.shields.io/badge/PostgreSQL-Drizzle_ORM-1f4e79?style=flat-square&labelColor=17202a&logo=postgresql&logoColor=white" alt="PostgreSQL dengan Drizzle ORM">
  <img src="https://img.shields.io/badge/TypeScript-strict-1f4e79?style=flat-square&labelColor=17202a&logo=typescript&logoColor=white" alt="TypeScript strict">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-1f4e79?style=flat-square&labelColor=17202a" alt="Lisensi MIT"></a>
</p>

<p align="center">
  <a href="https://jejakjanji-web.hapishanipudin.workers.dev/dki-jakarta">
    <img src="./docs/images/beranda.webp" alt="Beranda JejakJanji untuk DKI Jakarta: pencarian program, cakupan 10 dari 82 program prioritas, dan bagan pagu indikatif 2026 per bidang urusan beserta sumbernya." width="100%">
  </a>
</p>

Program prioritas daerah tersebar di dokumen RPJMD dan RKPD yang tebalnya ratusan halaman. JejakJanji mengumpulkannya di satu tempat, jadi warga bisa melihat program apa yang direncanakan, berapa pagunya, dan bukti apa yang sudah ada. Kalau buktinya belum ada, situs membantu menyusun draf permohonan informasi ke PPID (Pejabat Pengelola Informasi dan Dokumentasi).

Pengunjung tidak perlu akun, dan situs tidak memberi skor atau peringkat kepala daerah.

> [!NOTE]
> Semua angka belanja adalah **pagu indikatif, bukan APBD dan bukan realisasi**. Yang ditampilkan adalah program prioritas RPJMD, bukan janji kampanye. Saat ini tersedia 10 dari 82 program (RPJMD Tabel III.28, mulai halaman PDF 337, diperiksa 22 Oktober 2026).

## Features

- **Rujukan di setiap angka:** dokumen sumber, halaman PDF, dan tanggal cek tampil bersama angkanya.
- **Status bukti yang netral:** rencana, anggaran, dan pelaksanaan punya status sendiri. Tanpa dokumen rujukan, statusnya "belum diketahui", bukan gagal.
- **Draf permohonan PPID:** surat disusun di browser, lalu disalin, dibagikan, dibuka di aplikasi email, atau diunduh. Situs tidak mengirim permohonan dan tidak menyimpan isiannya.
- **Pelacak permohonan:** tanggal kirim dan perkiraan tenggat jawaban tersimpan di `localStorage`, dengan ekspor dan impor JSON.
- **Dasbor kurator:** impor CSV atau Excel, kelola dokumen sumber dan bukti, dan setiap perubahan data tercatat di log.
- **Siap untuk banyak daerah:** setiap daerah punya URL dan data sendiri. Yang aktif saat ini baru DKI Jakarta.

<table>
  <tr>
    <td width="50%"><a href="https://jejakjanji-web.hapishanipudin.workers.dev/dki-jakarta/program/2.11.11"><img src="./docs/images/detail-program.webp" alt="Halaman detail program Pengelolaan Persampahan: indikator utama, pagu indikatif RPJMD per tahun, sumber, dan jejak bukti."></a></td>
    <td width="50%"><a href="https://jejakjanji-web.hapishanipudin.workers.dev/dki-jakarta/program/2.11.11/ppid"><img src="./docs/images/draf-ppid.webp" alt="Halaman draf permohonan informasi publik: pilihan informasi, isian pemohon, dan pratinjau surat ke PPID."></a></td>
  </tr>
  <tr>
    <td align="center">Detail program dan jejak bukti</td>
    <td align="center">Draf permohonan informasi ke PPID</td>
  </tr>
</table>

## Architecture

```mermaid
flowchart LR
  csv["data/*.csv"] -->|seed| db[(PostgreSQL)]
  browser([Browser]) --> web
  subgraph workers [Cloudflare Workers]
    web["apps/web<br/>Next.js"] --> api["apps/api<br/>Hono"]
  end
  api -->|Hyperdrive| db
  shared["packages/shared<br/>skema dan aturan data"] -.-> web
  shared -.-> api
```

Browser tidak memanggil API langsung. `apps/web` mengambil data di server, lalu memeriksa setiap respons dengan skema zod dari `packages/shared`. Status bukti dihitung dari tabel `evidence` setiap kali dibaca, bukan disimpan sebagai kolom.

```text
jejakjanji/
├── apps/
│   ├── web/         # Next.js: halaman publik dan dasbor kurator
│   └── api/         # Hono di Cloudflare Workers: API publik dan admin
├── packages/
│   └── shared/      # Skema Drizzle, validasi zod, format rupiah, aturan status bukti
├── data/            # CSV hasil kurasi untuk seed
├── drizzle/         # Migrasi SQL
├── scripts/         # Seed dan akun admin
└── docs/            # Panduan, spesifikasi, keputusan, dan catatan verifikasi
```

Stack: Next.js 16, React 19, Tailwind CSS 4, Hono, Drizzle ORM, PostgreSQL, zod, Better Auth, dan Vitest, dengan bun sebagai package manager.

## Quick Start

Siapkan [bun](https://bun.com) 1.4.4, Node.js 24+, dan Docker.

```sh
git clone https://github.com/HapisHanipudin/jejakjanji.git
cd jejakjanji
bun install
cp .env.example .env

docker compose up -d --wait   # Postgres lokal
bun run db:migrate            # buat tabel
bun run db:seed               # isi data dari data/*.csv
bun run dev                   # API di http://127.0.0.1:8787
```

Di terminal kedua:

```sh
bun run dev:web               # web di http://localhost:3000
```

<details>
<summary><b>Port terpakai, pemeriksaan kode, dan dasbor admin</b></summary>

- **Port 5432 terpakai:** ubah `POSTGRES_PORT` dan kedua URL database di `.env`.
- **Port 8787 terpakai:** jalankan `bun run dev --port 8788`, lalu ubah `API_BASE_URL` di `.env`.
- **Sebelum membuat PR:** jalankan `bun run typecheck`, `bun run lint`, dan `bun run test`.
- **Dasbor admin:** perlu `BETTER_AUTH_SECRET` dan akun yang dibuat lewat skrip. Ikuti [panduan pengembangan](./docs/development.md#dasbor-admin-lokal).

</details>

## Docs

- [Panduan pengembangan](./docs/development.md): perintah, rute web, endpoint API, dan cara menambah daerah
- [Spesifikasi produk](./docs/product-spec.md) dan [keputusan teknis](./docs/DECISIONS.md)
- [Sumber data](./docs/SOURCES.md) dan [format CSV](./data/README.md)
- [Deployment](./docs/DEPLOYMENT.md) ke Cloudflare Workers dan Neon
- [Status proyek](./docs/status.md) dan [daftar semua dokumen](./docs/README.md)

Menemukan angka yang keliru? Kirim kode program dan halaman PDF sumbernya ke support@jejakjanji.id.

<p align="center">Dibuat untuk lomba Web In Action, MIA 2026. Dirilis dengan <a href="./LICENSE">lisensi MIT</a>.</p>
