# Panduan Kontribusi 🤝

Terima kasih sudah mau berkontribusi di **Kitab Cloudflare (Stack Nol Rupiah)**! Repo ini ada untuk membantu ekosistem developer Indonesia menemukan *tools* gratisan dan efisien di infrastruktur Cloudflare.

## Cara Menambahkan Alat / Proyek Baru

Jika kamu menemukan proyek keren berbasis Cloudflare (Workers, Pages, D1, R2, dll) yang belum ada di daftar ini, ikuti langkah berikut:

1. **Fork** repositori ini.
2. Edit file `README.md`.
3. Masukkan proyek tersebut ke dalam kategori yang sesuai. Jika belum ada kategori yang cocok, silakan buat kategori baru.
4. Gunakan format tabel yang sudah ada (lencana bintang dan URL harus memakai `owner/repo` yang sama):
   ```markdown
   | [nama-proyek](https://github.com/owner/repo) ![](https://img.shields.io/github/stars/owner/repo?style=flat&label=%E2%98%85&color=F38020) | Penjelasan singkat (maksimal 2 kalimat) tentang kenapa alat ini berguna. Tambahkan label `Official`, `Experimental`, atau `Workers Paid` di awal deskripsi bila relevan. |
   ```
5. Pastikan proyek yang kamu tambahkan memenuhi **Kriteria Kurasi**:
   - *Open-source* atau menyediakan *Free Tier* (Gratisan) yang layak pakai.
   - Bermanfaat untuk *developer* atau *indie hacker*.
   - Proyeknya masih aktif atau tidak ditinggalkan (*abandoned*).
6. Buat **Pull Request (PR)** dengan judul yang jelas (contoh: `feat: tambah [nama proyek] ke kategori Hosting Gambar`).

## Pemeriksaan Otomatis & Audit Katalog

- Setiap PR yang mengubah `README.md`, `CONTRIBUTING.md`, atau `CATALOG_AUDIT.md` akan diperiksa tautannya secara otomatis oleh GitHub Actions (`Weekly link audit`).
- Maintainer akan menyinkronkan metadata (`stars`, `last push`, status, dan ketersediaan README upstream) di `CATALOG_AUDIT.md` saat kurasi atau audit berkala.

## Saran & Koreksi

Jika ada tautan (*link*) yang mati, proyek yang sudah ditutup, atau penjelasan yang kurang akurat, silakan buka **Issue** atau langsung buat *Pull Request* perbaikannya.

Terima kasih sudah berkontribusi membangun ekosistem *serverless* Indonesia! 🇮🇩⛅️
