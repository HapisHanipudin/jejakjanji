# Status proyek

Catatan kerja tim, dipindahkan dari `README.md` pada 25 Desember 2026. Tanggal di tiap butir menunjukkan kapan catatan itu dibuat atau diperiksa.

## Masih terbuka

Diperiksa di kode dan data pada 25 Desember 2026:

- Teks hukum PPID menunggu persetujuan akhir tim. Penandanya `TODO-REVIEW` di `apps/web/src/content/legal.ts`; hasil pemeriksaan rujukan ada di [ppid-review.md](ppid-review.md).
- Hitungan hari kerja belum memasukkan hari libur, jadi tenggat di Pelacak hanya perkiraan.
- Data mencakup 10 dari 82 program prioritas daerah (RPJMD Tabel III.28, mulai PDF 337, diperiksa 22 Oktober 2026).

Dari catatan 8 November 2026, belum diperiksa ulang:

- Uji pengguna formal belum dilakukan.
- Tombol Bagikan di draf PPID belum diuji di perangkat HP sungguhan.

## Sudah tersedia

- Enam layar publik, endpoint baca, CSV 10 program dan 44 bidang urusan, migrasi, seed, draf PPID, dan pelacak lokal. Keberadaan kode tidak berarti seluruh alur telah diuji.
- Kontak koreksi sudah diisi (3 November 2026).
- Setelah umpan balik mentor FDS (8 November 2026), draf PPID mendapat tombol Bagikan dan Buka di aplikasi email, serta pratinjau surat yang lebih pendek di HP supaya tombol aksi tetap terlihat. Diuji di lebar 375px.
- Dasbor admin untuk kurator (15 dan 23 November 2026). Rancangan, migrasi, dan status produksinya dicatat di [DECISIONS.md](DECISIONS.md).

## Preview dan verifikasi

- API dan web preview multi-daerah berjalan di Worker terpisah. URL, status commit, migrasi yang disetujui, dan hasil uji ada di [preview-verification.md](preview-verification.md).
- Implementasi multi-daerah lokal, bukti preservasi data, rollback aman, dan batas pengujian ada di [multi-daerah-verification.md](multi-daerah-verification.md).
- Hasil verifikasi first draft ada di [first-draft-verification.md](first-draft-verification.md).
- Untuk tes integrasi, lihat `TEST_DATABASE_URL` di `.env.example`. Jangan gunakan database pengembangan atau produksi.
- Screenshot di `screenshots/contoh-data-fiktif/` tidak boleh dipakai untuk PDF lomba.
