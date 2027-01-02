# Pantauan Google Harian

Diisi oleh tugas harian pemantauan Google (berjalan di cloud, tanpa Search Console). Maintenance pagi bisa memakai catatan ini untuk memilih topik.

> **KOREKSI 22 Desember 2026:** website SUDAH terindeks di Google. Tangkapan layar pemilik (Google di HP, pencarian `site:ahligeotechgeolistrik.co.id`) menampilkan beranda, halaman Kediri, dan halaman Surabaya; hasil di bawahnya tidak terlihat, jadi jumlah total halaman terindeks belum diketahui. Semua kesimpulan "belum terindeks" di catatan harian sampai 22 Desember 2026 keliru: WebSearch yang dipakai tugas ini bukan Google Indonesia dan tidak memunculkan domain ini. Kolom "Website muncul?" dan urutan kata kunci juga hanya hasil WebSearch, bukan peringkat Google yang sebenarnya.

Catatan: peringkat diambil dari alat WebSearch (bukan Google Indonesia langsung), jadi hanya perkiraan.

## 2026-11-26

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 4 URL: beranda, artikel/beda-sondir-dan-boring-spt.html, wilayah/jakarta.html, portofolio.html. Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google, memang tidak perlu).
- Judul dan meta description: terisi dan unik di keempat halaman; canonical benar.
- Link internal: tidak ada link/gambar rusak ditemukan.
- Cek live (diulang siang hari setelah izin akses domain dijawab): keempat halaman di sitemap terbuka HTTP 200, konten lengkap, judul sesuai. Deploy GitHub Pages terakhir sukses.
- Catatan: sitemap.xml dan meta description beranda yang terbaca di live masih versi lama (sitemap 2 URL). Kemungkinan cache; deploy sudah sukses, cek ulang besok.
- Perbaikan: tidak ada yang perlu diperbaiki.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id`: belum ada hasil dari domain ini.
- Pencarian judul artikel "Beda Sondir dan Boring SPT" dan nama "Ahli Geotech Geolistrik Nusantara": belum muncul.
- Kesimpulan: belum ada halaman yang terlihat terindeks (situs masih baru).

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (artikel sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa survei LiDAR | Tidak | elsa.brin.go.id (layanan drone LiDAR), linkedin, sites.google.com (lm-instruments) |
| jual alat geolistrik | Tidak | tokopedia.com, blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo |

Pengamatan: hasil WebSearch didominasi jurnal/PDF kampus dan marketplace; sedikit situs jasa khusus. Peluang topik: halaman jasa geolistrik air tanah (bersaing dengan pse.ugm), panduan sondir Jakarta (disway.id punya artikel serupa).

## 2026-11-27

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 5 URL: beranda, artikel/beda-sondir-dan-boring-spt.html, artikel/geolistrik-untuk-mencari-air-tanah.html (baru), wilayah/jakarta.html, portofolio.html. Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google).
- Judul dan meta description: terisi dan unik di kelima halaman.
- Link internal dan gambar: tidak ada yang rusak.
- Perbaikan: tidak ada yang perlu diperbaiki.

**Cek live (diulang setelah pemilik memilih "selalu izinkan"):** berhasil. Kelima halaman dan sitemap.xml terbuka HTTP 200, konten lengkap, judul sesuai repo.
- sitemap.xml live sudah versi baru: 5 URL dengan lastmod sama dengan repo (masalah cache kemarin sudah beres).
- Meta description beranda yang terbaca di live masih teks lama ("...cari titik air tanah... Tim lapangan berpengalaman..."), berbeda dari repo ("...georadar (GPR) dan pipe locator, LiDAR, topografi drone... Melayani seluruh Indonesia..."). Halaman lain cocok. Kemungkinan cache alat pengambil halaman; deploy sudah sukses. Cek ulang besok.
- Percobaan pertama pagi ini sempat gagal (PROVENANCE_REQUIRED); saat itu dipakai cadangan: deploy GitHub Pages #13 (commit e818a6c) sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id`: belum ada hasil dari domain ini.
- Pencarian judul "Geolistrik untuk Mencari Air Tanah: Cara Kerja dan Tahapannya", "Beda Sondir dan Boring SPT: Mana yang Dibutuhkan Proyek Anda", dan nama "Ahli Geotech Geolistrik Nusantara": belum muncul. (Nama mirip "Geo Survey Nusantara" muncul di resource.geospatialworld.net, itu entri perusahaan lain/direktori, bukan situs ini.)
- Kesimpulan: belum ada halaman yang terlihat terindeks.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa survei LiDAR | Tidak | id.linkedin.com, elsa.brin.go.id (drone LiDAR), au.linkedin.com (Geoconsol) |
| jual alat geolistrik | Tidak | tokopedia.com, blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo |

Pengamatan: hampir sama dengan kemarin. Baru terlihat: disway.id juga punya artikel "Memahami Metode Geolistrik" (peringkat 4 untuk "jasa geolistrik"); halorobotics.com punya artikel "LiDAR vs Photogrammetry, apa bedanya" dan ukdn.geo.ugm.ac.id menawarkan survei topografi UAV + LiDAR. Peluang topik: artikel LiDAR (misalnya perbandingan LiDAR vs fotogrametri untuk proyek) karena pesaing jasa LiDAR berbahasa Indonesia masih sedikit; halaman "jual alat geolistrik" yang informatif (pesaing kebanyakan marketplace).

## 2026-11-28 (audit teknis Sabtu)

- Link internal, gambar, anchor, canonical, H1, lang, viewport, JSON-LD: semua valid, tidak ada yang rusak. Nama lama "GeoSurvey" tidak ditemukan.
- Mobile (360/390 px): tidak ada scroll horizontal di 6 halaman.
- Diperbaiki: judul terlalu panjang (79–93 karakter) dipendekkan di beranda, jual alat, portofolio, Jakarta; meta description dipangkas ke ±160 karakter di 6 halaman; tambah favicon (SVG, PNG 48 px, apple-touch-icon); tambah preconnect fonts.gstatic.com; tambah og:image di beranda, portofolio, dan 2 artikel; gambar utama halaman jual alat diberi fetchpriority="high".
- Gambar sudah terkompresi (kompres ulang tidak menghemat >15%); file brosur tidak disentuh.

## 2026-11-28 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 6 URL: beranda, 2 artikel, wilayah/jakarta.html, portofolio.html, jual-alat-geolistrik.html. Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google).
- Judul (52–72 karakter) dan meta description (160–165 karakter): terisi dan unik di keenam halaman.
- Link internal dan gambar: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di halaman mana pun.
- Diperbaiki: lastmod di sitemap.xml diperbarui ke 2026-11-28 untuk keenam halaman (semuanya diubah oleh audit teknis pagi ini, tetapi lastmod masih 25–27 November).
- Cek live: gagal, akses ke domain ditolak alat pengambil halaman (PROVENANCE_REQUIRED, izin tidak dijawab karena tugas berjalan tanpa pengawasan). Status deploy GitHub Pages dicek sebagai cadangan (lihat ringkasan run).

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id`: belum ada hasil dari domain ini (hasil yang keluar hanya jurnal kampus yang tidak terkait).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan judul "Jual Alat Geolistrik Geotech | Harga Mulai Rp40 Juta": belum muncul.
- Kesimpulan: belum ada halaman yang terlihat terindeks (hari ke-3 pemantauan).

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, margasetiateknik.jejualan.com (ADMT-300ZN) |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | elsa.brin.go.id (drone LiDAR), id.linkedin.com, au.linkedin.com (Geoconsol) |

Pengamatan: "harga alat geolistrik" dan "jasa georadar" baru dipantau hari ini. Untuk "harga alat geolistrik" hampir tidak ada halaman penjual dengan daftar harga jelas (kebanyakan PDF kampus; penjual: margasetiateknik.jejualan.com, tokopedia alatgeo), jadi halaman jual alat yang mencantumkan harga punya peluang. "jasa georadar" didominasi situs luar negeri/Wikipedia; penyedia jasa GPR berbahasa Indonesia hampir tidak terlihat (hanya testingindonesia.co.id "jasa NDT" dan indotrading "jual georadar"), jadi ini peluang topik bagi maintenance pagi.

## 2026-11-29 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 6 URL; semua halaman HTML di repo sudah masuk (kecuali file verifikasi Google). lastmod sesuai: jual-alat-geolistrik.html 2026-11-29 (diperkuat maintenance pagi ini), lainnya 2026-11-28 (perubahan terakhir portofolio.html juga 28 November).
- Judul (52–72 karakter) dan meta description (160–165 karakter): terisi dan unik di keenam halaman.
- Link internal dan gambar: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan.
- Perbaikan: tidak ada yang perlu diperbaiki.
- Cek live: gagal lagi (PROVENANCE_REQUIRED, izin alat pengambil halaman tidak terjawab karena tugas berjalan tanpa pengawasan; curl dari cloud juga diblokir proxy). Cadangan: deploy GitHub Pages #23 (commit 1d77a52, 29 Nov 09:49 WIB) sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id`: belum ada hasil dari domain ini (hanya jurnal kampus yang tidak terkait).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara": belum muncul.
- Kesimpulan: belum ada halaman yang terlihat terindeks (hari ke-4 pemantauan).

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, margasetiateknik.jejualan.com (ADMT-300ZN) |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | id.linkedin.com, elsa.brin.go.id (drone LiDAR), au.linkedin.com (Geoconsol) |

Pengamatan: susunan 3 teratas sama dengan kemarin di semua kata kunci. Baru terlihat: untuk "jual alat geolistrik" muncul indotrading (surveibumipresisi, "Surve 300RV") dan made-in-china.com; untuk "jasa survei LiDAR" muncul berita Terra Drone Indonesia (industry.co.id) dan pedoman laser scanner Bina Marga PU 2025. Untuk "jasa geolistrik" muncul profil Google Business "sumur bor bogor baru" — tanda Google Business Profile ikut tampil untuk kata kunci jasa lokal.

## 2026-11-30 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap kini berisi 7 URL (artikel baru /artikel/cara-menggunakan-alat-geolistrik.html dari maintenance pagi sudah masuk, lastmod 2026-11-30). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google).
- Judul (52–72 karakter): terisi dan unik di ketujuh halaman. Meta description terisi dan unik.
- Link internal dan gambar: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di halaman mana pun.
- Diperbaiki: meta description artikel "Cara Menggunakan Alat Geolistrik" dipangkas dari 171 ke 161 karakter (agar tidak terpotong di Google, seragam dengan halaman lain).
- Cek live: gagal lagi (PROVENANCE_REQUIRED, izin alat pengambil halaman tidak terjawab karena tugas berjalan tanpa pengawasan). Cadangan: deploy GitHub Pages #25 (commit c53bb51, artikel baru, 30 Nov 09:50 WIB) sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id`: belum ada hasil dari domain ini (hanya jurnal kampus yang tidak terkait).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara": belum muncul.
- Kesimpulan: belum ada halaman yang terlihat terindeks (hari ke-5 pemantauan).

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, margasetiateknik.jejualan.com (ADMT-300ZN) |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | id.linkedin.com, elsa.brin.go.id (drone LiDAR), au.linkedin.com (Geoconsol) |

Pengamatan: susunan 3 teratas sama dengan kemarin di semua kata kunci. Baru terlihat: "jasa geolistrik" kini juga memunculkan artikel disway.id "Memahami Metode Geolistrik" (posisi ±4); untuk "jasa geolistrik jakarta" muncul jurnal IPB "Eksplorasi Air Tanah di Jakarta" dan indotrading (surveibumipresisi). Untuk "jasa boring SPT" muncul indotrading "jasa bore pile"/"jasa pengeboran" (direktori). Untuk "jasa georadar" muncul halaman Leica "Utility Detection and Mapping" berbahasa Indonesia. Hasil "jasa sondir jakarta" masih didominasi halaman tak relevan (clutch, OLX, towing) — persaingan halaman khusus sondir Jakarta masih rendah.

## 2026-12-01 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap kini berisi 8 URL (halaman baru /wilayah/bekasi.html sudah masuk, lastmod 2026-12-01). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google).
- Judul (52–72 karakter) dan meta description (156–165 karakter): terisi dan unik di kedelapan halaman.
- Link internal dan gambar: tidak ada yang rusak. Halaman Bekasi sudah ditautkan dari beranda dan halaman Jakarta. Nama lama "GeoSurvey Nusantara": tidak ditemukan di halaman mana pun.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: tidak dicoba langsung (pada run sebelumnya alat pengambil halaman selalu gagal karena tugas tanpa pengawasan). Cadangan: deploy GitHub Pages #29 (commit 5b0300f, halaman Bekasi, 1 Des 09:49 WIB) sukses; #28 dan #27 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id`: belum ada hasil dari domain ini (hanya jurnal kampus yang tidak terkait).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara", judul halaman jual alat ("Jual Alat Geolistrik Geotech | Harga Mulai Rp40 Juta") dan judul halaman Bekasi: belum muncul.
- Kesimpulan: belum ada halaman yang terlihat terindeks (hari ke-6 pemantauan).

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, margasetiateknik.jejualan.com (ADMT-300ZN) |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | id.linkedin.com, elsa.brin.go.id (drone LiDAR), au.linkedin.com (Geoconsol) |

Pengamatan: susunan 3 teratas sama dengan kemarin di semua kata kunci (hari ke-3 berturut-turut stabil). Baru terlihat: "jual alat geolistrik" kini memunculkan en.indotrading.com/jual-resistivity-meters (direktori penjual, posisi ±6). Pencarian judul halaman Bekasi memunculkan indotrading "geoteknikutamakonstruksi" (pesaing jasa geoteknik di direktori) dan jurnal potensi air tanah Cikarang — persaingan halaman jasa khusus Bekasi/Cikarang masih rendah. Untuk "jasa georadar" muncul indotrading "jual georadar" (Medan) dan testingindonesia.co.id (jasa NDT). Topik usulan untuk maintenance pagi (tanpa menambah halaman dari tugas ini): halaman jual alat masih bersaing dengan marketplace; direktori seperti indotrading berpeluang menjadi tempat daftar tambahan.

## 2026-12-02 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap kini berisi 9 URL (artikel baru /artikel/biaya-jasa-geolistrik-per-titik.html dari maintenance pagi sudah masuk, lastmod 2026-12-02). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google).
- Judul (52–72 karakter) dan meta description (156–165 karakter): terisi dan unik di kesembilan halaman. Canonical sesuai URL masing-masing.
- Link internal dan gambar: tidak ada yang rusak. Artikel biaya sudah ditautkan dari beranda dan artikel "Geolistrik untuk Mencari Air Tanah". Nama lama "GeoSurvey Nusantara": tidak ditemukan di halaman mana pun.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (PROVENANCE_REQUIRED, izin alat pengambil halaman tidak terjawab karena tugas berjalan tanpa pengawasan). Cadangan: deploy GitHub Pages #31 (commit f215364, artikel biaya, 2 Des 09:50 WIB) sukses; #30 dan #29 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id`: belum ada hasil dari domain ini (hanya jurnal kampus yang tidak terkait).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan judul artikel baru ("Biaya Jasa Geolistrik per Titik: Kisaran Umum dan Faktor Penentunya"): belum muncul.
- Kesimpulan: belum ada halaman yang terlihat terindeks (hari ke-7 pemantauan). Disarankan pemilik mengecek Google Search Console (Pengindeksan Halaman / Inspeksi URL) secara manual, karena tugas ini tidak punya akses ke sana.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, margasetiateknik.jejualan.com (ADMT-300ZN) |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | id.linkedin.com, elsa.brin.go.id (drone LiDAR), au.linkedin.com (Geoconsol) |

Pengamatan: susunan 3 teratas sama dengan kemarin di semua kata kunci (hari ke-4 berturut-turut stabil). "jual alat geolistrik": indotrading (jual-resistivity-meters) naik ke sekitar posisi 6, margasetiateknik (ADMT-300ZN) sekitar posisi 5. Pencarian judul artikel biaya hanya memunculkan jurnal kampus dan layanan alat geolistrik BRIN (elsa.brin.go.id) — belum ada pesaing komersial yang membahas biaya per titik, jadi peluang artikel ini bagus setelah terindeks. "harga alat geolistrik" kini juga memunculkan daftar tarif lab Geologi UGM (PDF). "jasa sondir jakarta" masih didominasi halaman tak relevan (clutch, OLX, towing, Google Business jasa angkut).

## 2026-12-03 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap kini berisi 17 URL (tambahan sejak kemarin antara lain /wilayah/jakarta.html, /wilayah/bekasi.html, /wilayah/surabaya.html, /artikel/beda-sondir-dan-boring-spt.html, /artikel/penyelidikan-tanah-untuk-pbg.html, /artikel/syarat-izin-air-tanah-sipa-dan-geolistrik.html). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang, tidak ada URL ganda.
- Judul dan meta description: terisi dan unik di ke-17 halaman. Canonical sesuai URL masing-masing.
- Link internal dan gambar: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di halaman mana pun.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (PROVENANCE_REQUIRED, izin alat pengambil halaman tidak terjawab karena tugas berjalan tanpa pengawasan). Cadangan: deploy GitHub Pages #46 (commit 9ff098d, halaman Surabaya, 3 Des 09:50 WIB) sukses; #45, #44, #43 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id`: belum ada hasil dari domain ini (hanya jurnal kampus yang tidak terkait).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara", judul halaman jual alat, judul artikel PBG, dan judul halaman Surabaya: belum muncul.
- Kesimpulan: belum ada halaman yang terlihat terindeks (hari ke-8 pemantauan). Disarankan pemilik mengecek Google Search Console (Pengindeksan Halaman / Inspeksi URL) dan mengirim ulang sitemap secara manual, karena tugas ini tidak punya akses ke sana.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, margasetiateknik.jejualan.com (ADMT-300ZN) |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | id.linkedin.com, elsa.brin.go.id (drone LiDAR), au.linkedin.com (Geoconsol) |

Pengamatan: susunan 3 teratas sama dengan kemarin di semua kata kunci (hari ke-5 berturut-turut stabil). "jual alat geolistrik": indotrading kini muncul dua kali (jual-resistivity-meters sekitar posisi 6 dan toko "surveibumipresisi" alat SURVE 300RV sekitar posisi 14), plus made-in-china.com. Pencarian judul halaman jual alat memunculkan banyak toko Tokopedia (PQWT, padajaya-survey) dan monotaro.id — persaingan "jual" didominasi marketplace. "jasa geolistrik": disway.id ("Memahami Metode Geolistrik") naik ke sekitar posisi 4. "jasa boring SPT": indotrading (jasa bore pile, jasa pengeboran) mulai muncul di sekitar posisi 7 dan 12. Pencarian judul halaman Surabaya memunculkan indotrading "surabaya/jasa-pengeboran" — direktori indotrading konsisten muncul di beberapa kata kunci, layak dipertimbangkan sebagai tempat daftar tambahan.

## 2026-12-04 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 19 URL (tambahan sejak kemarin: /wilayah/sidoarjo.html dan /artikel/cara-memilih-alat-geolistrik.html). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang, tidak ada URL ganda.
- Judul dan meta description: terisi dan unik di ke-19 halaman. Canonical sesuai URL masing-masing.
- Link internal dan gambar: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di halaman mana pun.
- Catatan kecil (tidak diubah): judul /jasa-geolistrik.html panjangnya 96 karakter, sehingga di Google kemungkinan terpotong sekitar "…Mulai Rp1 Juta/Titik". Nama usaha di ujung judul kemungkinan tidak terlihat. Bisa dipertimbangkan maintenance pagi.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (PROVENANCE_REQUIRED, izin alat pengambil halaman tidak terjawab karena tugas berjalan tanpa pengawasan). Cadangan: deploy GitHub Pages #48 (commit 8410878, halaman Sidoarjo + artikel cara memilih alat, 4 Des 09:51 WIB) sukses; #47 dan #46 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id`: belum ada hasil dari domain ini (hanya jurnal kampus yang tidak terkait).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan pencarian halaman Sidoarjo: belum muncul.
- Kesimpulan: belum ada halaman yang terlihat terindeks (hari ke-9 pemantauan). Disarankan pemilik mengecek Google Search Console (Pengindeksan Halaman / Inspeksi URL) dan meminta pengindeksan untuk beranda dan /jual-alat-geolistrik.html secara manual, karena tugas ini tidak punya akses ke sana.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, margasetiateknik.jejualan.com (ADMT-300ZN) |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | id.linkedin.com, au.linkedin.com (Geoconsol), elsa.brin.go.id (drone LiDAR) |

Pengamatan: susunan 3 teratas sama dengan kemarin di hampir semua kata kunci (hari ke-6 stabil; di "jasa survei LiDAR" hanya urutan ke-2 dan ke-3 bertukar). "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 15, made-in-china.com sekitar posisi 18. Halaman toko indotrading SURVE 300RV kini juga muncul di "jasa geolistrik jakarta" (sekitar posisi 10). "jasa geolistrik": Google Business "sumur bor bogor baru" dan clip.africa.com (PT Geochem Survey International) muncul di belakang. "jasa sondir jakarta" masih didominasi hasil tak relevan, jadi persaingannya rendah. "jasa survei LiDAR": halorobotics.com dan Terra Drone Indonesia jadi pesaing komersial Indonesia yang terlihat. Pencarian Sidoarjo hanya memunculkan jurnal (termasuk kajian lumpur Lusi), belum ada pesaing jasa lokal.

## 2026-12-05 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 20 URL (tambahan sejak kemarin: /wilayah/gresik.html). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang, tidak ada URL ganda.
- Judul dan meta description: terisi dan unik di ke-20 halaman; panjang judul kini 52–76 karakter (judul /jasa-geolistrik.html sudah dipendekkan menjadi 61 karakter oleh audit Sabtu). Canonical sesuai URL masing-masing.
- Link internal dan gambar (termasuk 10 foto portofolio baru): tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di halaman mana pun.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (PROVENANCE_REQUIRED, izin alat pengambil halaman tidak terjawab karena tugas berjalan tanpa pengawasan). Cadangan: deploy GitHub Pages #51 (commit e02201d, halaman Gresik + audit judul, 5 Des 09:51 WIB) sukses; #50 dan #49 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id`: belum ada hasil dari domain ini (hanya jurnal kampus dan situs lain yang tidak terkait).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan pencarian jasa di Gresik: belum muncul.
- Kesimpulan: belum ada halaman yang terlihat terindeks (hari ke-10 pemantauan). Disarankan pemilik mengecek Google Search Console (Pengindeksan Halaman / Inspeksi URL) dan meminta pengindeksan untuk beranda dan /jual-alat-geolistrik.html secara manual, karena tugas ini tidak punya akses ke sana.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, margasetiateknik.jejualan.com (ADMT-300ZN) |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | id.linkedin.com, au.linkedin.com (Geoconsol), elsa.brin.go.id (drone LiDAR) |

Pengamatan: susunan 3 teratas sama persis dengan kemarin di semua kata kunci (hari ke-7 stabil). "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 15, made-in-china.com sekitar posisi 18; sisanya jurnal kampus — hanya sekitar 5 toko komersial di 20 hasil, jadi peluang masuk halaman pertama terbuka begitu halaman terindeks. "harga alat geolistrik": PDF tarif sippn.menpan.go.id dan tarif lab Geologi UGM ikut muncul. "jasa georadar": indotrading "medan/jual-georadar" dan testingindonesia.co.id (jasa NDT) jadi satu-satunya hasil Indonesia yang komersial. "jasa survei LiDAR": UGM (ukdn.geo.ugm.ac.id, survei topografi UAV + LiDAR) mulai muncul di belakang halorobotics dan Terra Drone. Pencarian jasa di Gresik hanya memunculkan jurnal ITS dan detik.com — belum ada pesaing jasa lokal di Gresik.

## 2026-12-06 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 21 URL (tambahan sejak kemarin: /wilayah/lamongan.html). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang.
- Judul dan meta description: terisi dan unik di ke-21 halaman; panjang judul 52–65 karakter (beranda dan 3 halaman layanan sudah dipendekkan kemarin, commit 9c8f732).
- Link internal, gambar, CSS dan ikon: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di halaman mana pun (hanya disebut di catatan pantauan ini).
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (WebFetch PROVENANCE_REQUIRED; curl dari container juga diblokir proxy). Cadangan: deploy GitHub Pages #54 (commit 394ffaf, halaman Lamongan + penguatan jasa geolistrik, 6 Des 09:50 WIB) sukses; #53 dan #52 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id`: belum ada hasil dari domain ini (hanya jurnal kampus dan situs lain yang tidak terkait).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan judul halaman Lamongan: belum muncul.
- Kesimpulan: belum ada halaman yang terlihat terindeks (hari ke-11 pemantauan). Tetap disarankan pemilik mengecek Google Search Console (Inspeksi URL) dan meminta pengindeksan beranda dan /jual-alat-geolistrik.html secara manual.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, margasetiateknik.jejualan.com (ADMT-300ZN) |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | id.linkedin.com, au.linkedin.com (Geoconsol), elsa.brin.go.id (drone LiDAR) |

Pengamatan: susunan 3 teratas sama persis dengan kemarin di semua kata kunci (hari ke-8 stabil). "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 15, made-in-china.com sekitar posisi 18; kumparan (Supersting R8) juga muncul. "jasa geolistrik jakarta": kini muncul jurnal IPB "Eksplorasi Air Tanah di Jakarta" dan halaman jobstreet "geoservices" — masih belum ada penyedia jasa yang jelas di 10 besar. "jasa boring SPT": indotrading (jasa bore pile, jasa pengeboran) tetap sekitar posisi 7 dan 12. "jasa georadar": hanya indotrading "medan/jual-georadar" dan testingindonesia.co.id yang komersial Indonesia. Pencarian judul halaman Lamongan hanya memunculkan jurnal (ITS, Untag Surabaya) dan detik.com — belum ada pesaing jasa lokal di Lamongan.

## 2026-12-07 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 23 URL (tambahan sejak kemarin: /wilayah/kediri.html dan /artikel/geolistrik-sebelum-membuat-sumur-bor.html). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang.
- Judul dan meta description: terisi dan unik di ke-23 halaman; panjang judul 52–65 karakter, description 142–160 karakter. Canonical sesuai URL masing-masing.
- Link internal, gambar (termasuk 3 foto portofolio Minahasa baru), CSS dan ikon: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di halaman mana pun.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (WebFetch PROVENANCE_REQUIRED). Cadangan: deploy GitHub Pages #57 (commit ee86f12, foto portofolio Minahasa, 7 Des 10:58 WIB) dan #56 (commit f4ff51a, halaman Kediri + artikel sumur bor) sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id`: belum ada hasil dari domain ini (hanya jurnal kampus dan situs lain yang tidak terkait).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan judul halaman Kediri: belum muncul.
- Kesimpulan: belum ada halaman yang terlihat terindeks (hari ke-12 pemantauan). Tetap disarankan pemilik mengecek Google Search Console (Inspeksi URL) dan meminta pengindeksan beranda dan /jual-alat-geolistrik.html secara manual.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, margasetiateknik.jejualan.com (ADMT-300ZN) |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | id.linkedin.com, au.linkedin.com (Geoconsol), elsa.brin.go.id (drone LiDAR) |

Pengamatan: susunan 3 teratas sama persis dengan kemarin di semua kata kunci (hari ke-9 stabil). "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 15, made-in-china.com sekitar posisi 18 — sisanya jurnal kampus dan layanan BRIN. "harga alat geolistrik": tokopedia/alatgeo naik ke sekitar posisi 6; tidak ada halaman daftar harga yang jelas di 10 besar, jadi halaman dengan kisaran harga alat masih berpeluang. "jasa geolistrik": disway.id (tinjauan metode geolistrik) masuk sekitar posisi 4. "jasa sondir jakarta": selain disway.id, hasilnya tidak relevan (logistik, towing) — persaingan rendah. "jasa georadar": hanya indotrading "medan/jual-georadar" dan testingindonesia.co.id yang komersial Indonesia. Pencarian jasa geolistrik di Kediri hanya memunculkan artikel detik.com dan jurnal — belum ada pesaing jasa lokal di Kediri.

## 2026-12-08 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 24 URL (tambahan sejak kemarin: /wilayah/mojokerto.html). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang.
- Judul dan meta description: terisi dan unik di ke-24 halaman; panjang judul 52–65 karakter, description 142–160 karakter. Canonical sesuai URL masing-masing.
- Link internal, gambar, CSS dan ikon: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di halaman mana pun.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (WebFetch PROVENANCE_REQUIRED). Cadangan: deploy GitHub Pages #59 (commit 27c5743, halaman Mojokerto, 8 Des 09:49 WIB) sukses; #58 dan #57 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id`: belum ada hasil dari domain ini (hanya jurnal kampus dan situs lain yang tidak terkait).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan "jasa geolistrik Mojokerto": belum muncul.
- Kesimpulan: belum ada halaman yang terlihat terindeks (hari ke-13 pemantauan). Tetap disarankan pemilik mengecek Google Search Console (Inspeksi URL) dan meminta pengindeksan beranda dan /jual-alat-geolistrik.html secara manual.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, margasetiateknik.jejualan.com (ADMT-300ZN) |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | elsa.brin.go.id (drone LiDAR), id.linkedin.com, au.linkedin.com (Geoconsol) |

Pengamatan: susunan 3 teratas sama dengan kemarin di 7 dari 8 kata kunci (hari ke-10 stabil); hanya "jasa survei LiDAR" bergeser — layanan drone LiDAR BRIN naik ke posisi 1. "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 16, made-in-china.com sekitar posisi 18 — sisanya jurnal kampus, BRIN dan kumparan. "jasa geolistrik": profil Google Business "sumur bor bogor baru" muncul sekitar posisi 15 (juga di "jasa geolistrik jakarta"), tanda profil bisnis lokal ikut bersaing — profil Google Business untuk kantor Jakarta layak dipertimbangkan. "jasa sondir jakarta": selain disway.id, hasilnya tetap tidak relevan (logistik, towing) — persaingan rendah. Pencarian "jasa geolistrik Mojokerto" hanya memunculkan jurnal (Unisda: studi akuifer Kabupaten Mojokerto, Untag, ITS) dan detik.com — belum ada pesaing jasa lokal di Mojokerto.

## 2026-12-09 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 26 URL (tambahan sejak kemarin: /wilayah/pasuruan.html dan /artikel/geolistrik-eksplorasi-tambang-pasir-andesit.html). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang atau ganda.
- Judul dan meta description: terisi dan unik di ke-26 halaman; panjang judul 52–67 karakter (Pasuruan 67, sedikit di atas batas tampil ~60–65 sehingga ujungnya mungkin terpotong di Google), description 142–160 karakter. Canonical sesuai URL masing-masing.
- Link internal, gambar, CSS dan ikon: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di halaman mana pun.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (WebFetch PROVENANCE_REQUIRED). Cadangan: deploy GitHub Pages #61 (commit 5cfac77, halaman Pasuruan + artikel tambang pasir/andesit, 9 Des 09:52 WIB) sukses; #60 dan #59 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id`: belum ada hasil dari domain ini (hanya jurnal kampus dan situs lain yang tidak terkait).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan "jasa geolistrik Pasuruan eksplorasi pasir andesit": belum muncul.
- Kesimpulan: belum ada halaman yang terlihat terindeks (hari ke-14 pemantauan). Tetap disarankan pemilik mengecek Google Search Console (Inspeksi URL) dan meminta pengindeksan beranda dan /jual-alat-geolistrik.html secara manual.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, margasetiateknik.jejualan.com (ADMT-300ZN) |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | id.linkedin.com, au.linkedin.com (Geoconsol), elsa.brin.go.id (drone LiDAR) |

Pengamatan: susunan 3 teratas sama dengan kemarin di 7 dari 8 kata kunci; "jasa survei LiDAR" kembali ke urutan 7 Des (LinkedIn di atas, BRIN posisi 3) — hasil kata kunci ini memang bolak-balik. "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, kumparan (Supersting R8) sekitar posisi 14, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 15, made-in-china.com sekitar posisi 18. "harga alat geolistrik": tarif lab UGM (PDF) dan layanan BRIN muncul — tetap belum ada halaman daftar harga alat dari penjual di 10 besar. "jasa geolistrik": profil Google Business "sumur bor bogor baru" sekitar posisi 13 (juga di "jasa geolistrik jakarta" sekitar posisi 19) — profil Google Business kantor Jakarta tetap layak dipertimbangkan. "jasa survei LiDAR": halorobotics.com (drone LiDAR) dan ukdn.geo.ugm.ac.id (topografi UAV + LiDAR) muncul sebagai penyedia Indonesia. Pencarian geolistrik Pasuruan hanya memunculkan jurnal (eksplorasi air tanah Pandaan, ITS, ITATS) — belum ada pesaing jasa lokal di Pasuruan.

## 2026-12-10 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 27 URL (tambahan sejak kemarin: /wilayah/malang.html). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang atau ganda.
- Judul dan meta description: terisi dan unik di ke-27 halaman; canonical sesuai URL masing-masing. Hanya judul Pasuruan (67 karakter) yang sedikit di atas batas tampil ~65 (sama seperti kemarin, tidak diubah).
- Link internal, gambar, CSS dan ikon: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (WebFetch PROVENANCE_REQUIRED). Cadangan: deploy GitHub Pages #63 (commit 9bef22c, halaman Malang, 10 Des 09:49 WIB) sukses; #62 dan #61 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id`: belum ada hasil dari domain ini (hanya jurnal kampus dan situs lain yang tidak terkait).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan "jasa geolistrik Malang": belum muncul.
- Kesimpulan: belum ada halaman yang terlihat terindeks (hari ke-15 pemantauan). Tetap disarankan pemilik mengecek Google Search Console (Inspeksi URL) dan meminta pengindeksan beranda dan /jual-alat-geolistrik.html secara manual.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, margasetiateknik.jejualan.com (ADMT-300ZN) |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | id.linkedin.com, au.linkedin.com (Geoconsol), elsa.brin.go.id (drone LiDAR) |

Pengamatan: susunan 3 teratas sama persis dengan kemarin di ke-8 kata kunci. "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, kumparan (Supersting R8) sekitar posisi 14, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 15, made-in-china.com sekitar posisi 18. "harga alat geolistrik": tetap didominasi PDF kampus/BRIN; belum ada halaman daftar harga dari penjual di 10 besar selain margasetiateknik. "jasa geolistrik": disway.id (artikel metode geolistrik) naik ke sekitar posisi 4; profil Google Business "sumur bor bogor baru" sekitar posisi 13 (dan sekitar posisi 19 di "jasa geolistrik jakarta"). "jasa georadar": indotrading (jual georadar, Medan) dan testingindonesia.co.id (jasa NDT) jadi satu-satunya hasil Indonesia di 20 besar — persaingan rendah. "jasa survei LiDAR": halorobotics.com, ukdn.geo.ugm.ac.id dan Terra Drone Indonesia (berita industry.co.id) muncul sebagai penyedia Indonesia. Pencarian "jasa geolistrik Malang" hanya memunculkan jurnal (UIN Malang, Polinema/Batu, ITN, Unisba Blitar) dan berita jatimtimes (Bina Marga Kab. Malang pakai geolistrik untuk perbaikan jalan) — belum ada pesaing jasa lokal di Malang.

## 2026-12-11 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 29 URL (tambahan sejak kemarin: /wilayah/tuban.html dan /artikel/alat-geolistrik-untuk-usaha-jasa-sumur-bor.html). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang atau ganda.
- Judul dan meta description: terisi dan unik di ke-29 halaman; canonical sesuai URL masing-masing. Judul 52–67 karakter (hanya Pasuruan 67, sama seperti sebelumnya, tidak diubah), description 142–160 karakter.
- Link internal, gambar, CSS dan ikon: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (WebFetch PROVENANCE_REQUIRED). Cadangan: deploy GitHub Pages #65 (commit cd122cb, halaman Tuban + artikel alat geolistrik untuk usaha sumur bor, 11 Des 09:53 WIB) sukses; #64 dan #63 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id`: belum ada hasil dari domain ini (hanya jurnal kampus dan situs lain yang tidak terkait).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan "jasa geolistrik Tuban": belum muncul.
- Kesimpulan: belum ada halaman yang terlihat terindeks (hari ke-16 pemantauan). Tetap disarankan pemilik mengecek Google Search Console (Inspeksi URL) dan meminta pengindeksan beranda dan /jual-alat-geolistrik.html secara manual.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, margasetiateknik.jejualan.com (ADMT-300ZN) |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | id.linkedin.com, elsa.brin.go.id (drone LiDAR), au.linkedin.com (Geoconsol) |

Pengamatan: susunan 3 teratas sama dengan kemarin di 7 dari 8 kata kunci; "jasa survei LiDAR" kembali bergeser (BRIN naik ke posisi 2, Geoconsol turun ke 3). "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, kumparan (Supersting R8) sekitar posisi 14, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 16, made-in-china.com sekitar posisi 18. "harga alat geolistrik": tokopedia.com/alatgeo (RM02) masuk sekitar posisi 6, sisanya PDF kampus/BRIN dan tarif lab UGM. "jasa geolistrik": disway.id sekitar posisi 4; profil Google Business "sumur bor bogor baru" sekitar posisi 13 (dan sekitar posisi 19 di "jasa geolistrik jakarta"); artikel pojoksatu.id ("banyak proyek kini awali dengan survei geolistrik") muncul baru di sekitar posisi 24. "jasa boring SPT": indotrading (jasa bore pile, jasa pengeboran) sekitar posisi 7 dan 12 — satu-satunya hasil komersial Indonesia. "jasa georadar": indotrading (jual georadar, Medan) dan testingindonesia.co.id (jasa NDT) tetap satu-satunya hasil Indonesia di 15 besar. "jasa survei LiDAR": halorobotics.com, ukdn.geo.ugm.ac.id dan Terra Drone Indonesia muncul sebagai penyedia Indonesia. Pencarian "jasa geolistrik Tuban" hanya memunculkan jurnal/penelitian (ITS: pemetaan sungai bawah tanah Krawak Tuban; berita ITB tentang krisis air Tuban dengan metode geolistrik; UGM, Unpad) dan berita detik/kontan — belum ada pesaing jasa lokal di Tuban.

## 2026-12-12 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 30 URL (tambahan sejak kemarin: /wilayah/bojonegoro.html). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang atau ganda.
- Judul dan meta description: terisi dan unik di ke-30 halaman; canonical sesuai URL masing-masing. Judul tampil 52–67 karakter (Bojonegoro 63 karakter setelah `&amp;` dihitung sebagai `&`), description 142–160 karakter.
- Link internal, gambar, CSS dan ikon: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di halaman website (hanya disebut di catatan pantauan ini).
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (WebFetch PROVENANCE_REQUIRED). Cadangan: deploy GitHub Pages #67 (commit 6b5f8c9, halaman Bojonegoro, 12 Des 09:51 WIB) sukses; #66 dan #65 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id`: belum ada hasil dari domain ini (hanya jurnal kampus dan situs lain yang tidak terkait).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan "jasa geolistrik Bojonegoro": belum muncul.
- Kesimpulan: belum ada halaman yang terlihat terindeks (hari ke-17 pemantauan). Tetap disarankan pemilik mengecek Google Search Console (Inspeksi URL) dan meminta pengindeksan beranda dan /jual-alat-geolistrik.html secara manual.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo (RM02) |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, margasetiateknik.jejualan.com (ADMT-300ZN) |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | elsa.brin.go.id (drone LiDAR), id.linkedin.com, kiwa.com |

Pengamatan: susunan 3 teratas sama dengan kemarin di 7 dari 8 kata kunci; "jasa survei LiDAR" kembali bergeser (BRIN naik ke posisi 1, kiwa.com masuk posisi 3, Geoconsol turun ke sekitar posisi 4). "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, kumparan (Supersting R8) sekitar posisi 14, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 16, made-in-china.com sekitar posisi 18 — tidak berubah. "harga alat geolistrik": tokopedia.com/alatgeo sekitar posisi 6, sisanya PDF kampus/BRIN/sippn dan tarif lab UGM. "jasa geolistrik": disway.id sekitar posisi 4; profil Google Business "sumur bor bogor baru" sekitar posisi 13 (dan sekitar posisi 19 di "jasa geolistrik jakarta"); pojoksatu.id sekitar posisi 24. "jasa sondir jakarta": selain disway.id, tidak ada penyedia jasa sondir sungguhan di 18 besar (isinya clutch, olx, towing, sewa mobil) — peluang besar bila halaman sondir/Jakarta sudah terindeks. "jasa boring SPT": indotrading (jasa bore pile, jasa pengeboran) sekitar posisi 7 dan 12. "jasa georadar": indotrading (jual georadar, Medan) dan testingindonesia.co.id tetap satu-satunya hasil Indonesia; Leica Geosystems (id-id, utility detection) muncul sekitar posisi 5. "jasa survei LiDAR": halorobotics.com, ukdn.geo.ugm.ac.id dan Terra Drone Indonesia tetap penyedia Indonesia yang muncul. Pencarian "jasa geolistrik Bojonegoro" hanya memunculkan jurnal (ITS, UGM, Unpad, Undip: aquifer Kedungadem), berita geopark/Pertamina EP Bojonegoro dan profil Google Business "sumur bor bogor baru" — belum ada pesaing jasa lokal di Bojonegoro.

## 2026-12-13 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 31 URL (tambahan sejak kemarin: /wilayah/jember.html). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang atau ganda.
- Judul dan meta description: terisi dan unik di ke-31 halaman; canonical sesuai URL masing-masing. Judul tampil 51–65 karakter, description 142–160 karakter (Jember: judul 60, description 148).
- Link internal, gambar, CSS dan ikon: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di halaman website.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (WebFetch PROVENANCE_REQUIRED). Cadangan: deploy GitHub Pages #69 (commit d7406ad, halaman Jember + penguatan halaman jual alat geolistrik, 13 Des 09:51 WIB) sukses; #68 dan #67 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id`: belum ada hasil dari domain ini (hanya jurnal kampus, LinkedIn, dan situs lain yang tidak terkait).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan "jasa geolistrik Jember": belum muncul.
- Kesimpulan: belum ada halaman yang terlihat terindeks (hari ke-18 pemantauan). Tetap disarankan pemilik mengecek Google Search Console (Inspeksi URL) dan meminta pengindeksan beranda dan /jual-alat-geolistrik.html secara manual.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo (RM02) |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, margasetiateknik.jejualan.com (ADMT-300ZN) |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | elsa.brin.go.id (drone LiDAR), id.linkedin.com, kiwa.com |

Pengamatan: susunan 3 teratas sama persis dengan kemarin di ke-8 kata kunci. "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, kumparan (Supersting R8) sekitar posisi 14, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 16, made-in-china.com sekitar posisi 18 — tidak berubah. "harga alat geolistrik": tokopedia.com/alatgeo sekitar posisi 6, sisanya PDF kampus/BRIN/sippn dan tarif lab UGM. "jasa geolistrik": disway.id sekitar posisi 4; profil Google Business "sumur bor bogor baru" sekitar posisi 13 (dan sekitar posisi 19 di "jasa geolistrik jakarta"); pojoksatu.id sekitar posisi 24. "jasa sondir jakarta": selain disway.id, tetap tidak ada penyedia jasa sondir sungguhan di 18 besar. "jasa boring SPT": indotrading (jasa bore pile, jasa pengeboran) sekitar posisi 7 dan 13. "jasa georadar": indotrading (jual georadar, Medan) dan testingindonesia.co.id tetap satu-satunya hasil Indonesia; Leica Geosystems (id-id) sekitar posisi 5. "jasa survei LiDAR": halorobotics.com, ukdn.geo.ugm.ac.id dan Terra Drone Indonesia tetap penyedia Indonesia yang muncul. Pencarian "jasa geolistrik Jember" hanya memunculkan jurnal/penelitian (Universitas Jember: Desa Jambearum; Teras Jurnal: Perumahan Grand Puri Bunga Nirwana; Unmuh Jember) dan halaman jasa PSE UGM — belum ada pesaing jasa lokal di Jember.

## 2026-12-14 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 33 URL (tambahan sejak kemarin: /wilayah/banyuwangi.html dan /artikel/cara-membaca-hasil-sondir.html). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang atau ganda.
- Judul dan meta description: terisi dan unik di ke-33 halaman; canonical sesuai URL masing-masing. Halaman baru: Banyuwangi (judul 66 karakter mentah, description 151), cara membaca hasil sondir (judul 62, description 160).
- Link internal, gambar, CSS dan ikon: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di halaman website.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (WebFetch PROVENANCE_REQUIRED; curl diblokir proxy). Cadangan: deploy GitHub Pages #71 (commit 3b255cb, halaman Banyuwangi + artikel cara membaca hasil sondir, 14 Des 09:53 WIB) sukses; #70 dan #69 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id`: belum ada hasil dari domain ini (hanya jurnal kampus, LinkedIn, dan situs lain yang tidak terkait).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan "jasa geolistrik Banyuwangi": belum muncul.
- Kesimpulan: belum ada halaman yang terlihat terindeks (hari ke-19 pemantauan). Tetap disarankan pemilik mengecek Google Search Console (Inspeksi URL) dan meminta pengindeksan beranda dan /jual-alat-geolistrik.html secara manual.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo (RM02) |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, margasetiateknik.jejualan.com (ADMT-300ZN) |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | elsa.brin.go.id (drone LiDAR), id.linkedin.com, kiwa.com |

Pengamatan: susunan 3 teratas sama persis dengan kemarin di ke-8 kata kunci. "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, kumparan (Supersting R8) sekitar posisi 14, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 16, made-in-china.com sekitar posisi 18 — tidak berubah. "harga alat geolistrik": tokopedia.com/alatgeo sekitar posisi 6, sisanya PDF kampus/BRIN/sippn dan tarif lab UGM. "jasa geolistrik": disway.id sekitar posisi 4; profil Google Business "sumur bor bogor baru" sekitar posisi 13 (dan sekitar posisi 19 di "jasa geolistrik jakarta"); pojoksatu.id sekitar posisi 24. "jasa sondir jakarta": selain disway.id, tetap tidak ada penyedia jasa sondir sungguhan di 18 besar. "jasa boring SPT": indotrading (jasa bore pile, jasa pengeboran) sekitar posisi 7 dan 13. "jasa georadar": indotrading (jual georadar, Medan) dan testingindonesia.co.id tetap satu-satunya hasil Indonesia; Leica Geosystems (id-id) sekitar posisi 5. "jasa survei LiDAR": Geoconsol sekitar posisi 4; halorobotics.com, ukdn.geo.ugm.ac.id dan Terra Drone Indonesia tetap penyedia Indonesia yang muncul. Pencarian "jasa geolistrik Banyuwangi" hanya memunculkan berita (Antara: tambang Pancer, PLTMH), jurnal (ITS, ESDM, UIKA: resistivitas tanah jalur Gunung Gumitir Banyuwangi–Jember) dan halaman jasa PSE UGM — belum ada pesaing jasa lokal di Banyuwangi.

## 2026-12-15 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 34 URL (tambahan sejak kemarin: /wilayah/madiun.html). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang atau ganda.
- Judul dan meta description: terisi dan unik di ke-34 halaman; canonical sesuai URL masing-masing. Halaman baru Madiun: judul 54 karakter, description 144.
- Link internal, gambar, CSS dan ikon: tidak ada yang rusak (termasuk foto baru boring SPT BH-02 Nganjuk). Nama lama "GeoSurvey Nusantara": tidak ditemukan di halaman website.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (WebFetch PROVENANCE_REQUIRED). Cadangan: deploy GitHub Pages #74 (commit 855e685, halaman Madiun, 15 Des 09:50 WIB) sukses; #73 (dokumentasi boring SPT Nganjuk) dan #72 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id`: belum ada hasil dari domain ini (hanya jurnal kampus, LinkedIn, dan situs lain yang tidak terkait).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan "jasa geolistrik Madiun": belum muncul.
- Kesimpulan: belum ada halaman yang terlihat terindeks (hari ke-20 pemantauan). Tetap disarankan pemilik mengecek Google Search Console (Inspeksi URL) dan meminta pengindeksan beranda dan /jual-alat-geolistrik.html secara manual.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo (RM02) |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, margasetiateknik.jejualan.com (ADMT-300ZN) |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | elsa.brin.go.id (drone LiDAR), id.linkedin.com, kiwa.com |

Pengamatan: susunan 3 teratas sama persis dengan kemarin di ke-8 kata kunci. "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, kumparan (Supersting R8) sekitar posisi 14, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 16, made-in-china.com sekitar posisi 18 — tidak berubah. "harga alat geolistrik": tokopedia.com/alatgeo sekitar posisi 6, sisanya PDF kampus/BRIN/sippn dan tarif lab UGM. "jasa geolistrik": disway.id sekitar posisi 4; profil Google Business "sumur bor bogor baru" sekitar posisi 13 (dan sekitar posisi 19 di "jasa geolistrik jakarta"); pojoksatu.id sekitar posisi 24. "jasa sondir jakarta": selain disway.id, tetap tidak ada penyedia jasa sondir sungguhan di 15 besar. "jasa boring SPT": indotrading (jasa bore pile, jasa pengeboran) sekitar posisi 7 dan 12. "jasa georadar": indotrading (jual georadar, Medan) dan testingindonesia.co.id tetap satu-satunya hasil Indonesia; Leica Geosystems (id-id) sekitar posisi 5. "jasa survei LiDAR": Geoconsol sekitar posisi 4; halorobotics.com, ukdn.geo.ugm.ac.id dan Terra Drone Indonesia tetap penyedia Indonesia yang muncul. Pencarian "jasa geolistrik Madiun" hanya memunculkan penelitian (repository ITS: VES/akuifer Kabupaten Madiun), berita (ESDM: layanan air tanah di Kota Madiun; ESDM Jatim–ITS: tanah retak Madiun) dan halaman jasa PSE UGM — belum ada pesaing jasa lokal di Madiun.

## 2026-12-16 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 36 URL (tambahan sejak kemarin: /wilayah/probolinggo.html dan /artikel/biaya-membuat-sumur-bor-dan-peran-geolistrik.html). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang atau ganda.
- Judul dan meta description: terisi dan unik di ke-36 halaman; canonical sesuai URL masing-masing. Halaman baru: Probolinggo (judul 64 karakter, description 141), biaya membuat sumur bor (judul 62, description 160).
- Link internal, gambar, CSS dan ikon: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di halaman website.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (WebFetch PROVENANCE_REQUIRED; curl diblokir proxy). Cadangan: deploy GitHub Pages #76 (commit 98539d9, halaman Probolinggo + artikel biaya sumur bor, 16 Des 09:52 WIB) sukses; #75 dan #74 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id`: belum ada hasil dari domain ini (hanya jurnal kampus, LinkedIn, dan situs lain yang tidak terkait).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan "jasa geolistrik Probolinggo": belum muncul.
- Kesimpulan: belum ada halaman yang terlihat terindeks (hari ke-21 pemantauan). Tetap disarankan pemilik mengecek Google Search Console (Inspeksi URL) dan meminta pengindeksan beranda dan /jual-alat-geolistrik.html secara manual.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo (RM02) |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, margasetiateknik.jejualan.com (ADMT-300ZN) |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | elsa.brin.go.id (drone LiDAR), id.linkedin.com, kiwa.com |

Pengamatan: susunan 3 teratas sama persis dengan kemarin di ke-8 kata kunci. "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, kumparan (Supersting R8) sekitar posisi 14, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 16, made-in-china.com sekitar posisi 18 — tidak berubah. "harga alat geolistrik": tokopedia.com/alatgeo sekitar posisi 6. "jasa geolistrik": disway.id sekitar posisi 4; profil Google Business "sumur bor bogor baru" sekitar posisi 13 (dan sekitar posisi 19 di "jasa geolistrik jakarta"); pojoksatu.id sekitar posisi 24. "jasa sondir jakarta": selain disway.id, tetap tidak ada penyedia jasa sondir sungguhan di 18 besar. "jasa boring SPT": indotrading (jasa bore pile, jasa pengeboran) sekitar posisi 7 dan 12. "jasa georadar": indotrading (jual georadar, Medan) dan testingindonesia.co.id tetap satu-satunya hasil Indonesia. "jasa survei LiDAR": Geoconsol sekitar posisi 4; halorobotics.com, ukdn.geo.ugm.ac.id dan Terra Drone Indonesia tetap penyedia Indonesia yang muncul. Pencarian "jasa geolistrik Probolinggo" hanya memunculkan jurnal/penelitian (Unitri: JAST; ITN: air tanah Desa Bantaran; BATAN: Eksplorium), berita (BMKG survei sesar Probolinggo) dan detik.com (sumur bor) — belum ada pesaing jasa lokal di Probolinggo.

## 2026-12-17 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 37 URL (tambahan sejak kemarin: /wilayah/tangerang.html). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang atau ganda.
- Judul dan meta description: terisi dan unik di ke-37 halaman; canonical sesuai URL masing-masing. Halaman baru Tangerang: judul 62 karakter, description 153.
- Link internal, gambar, CSS dan ikon: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di halaman website.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (WebFetch PROVENANCE_REQUIRED). Cadangan: deploy GitHub Pages #78 (commit 9e47edf, halaman Tangerang, 17 Des 09:50 WIB) sukses; #77 dan #76 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id`: belum ada hasil dari domain ini (hanya jurnal kampus, LinkedIn, dan situs lain yang tidak terkait).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan "jasa geolistrik Tangerang": belum muncul.
- Kesimpulan: belum ada halaman yang terlihat terindeks (hari ke-22 pemantauan). Tetap disarankan pemilik mengecek Google Search Console (Inspeksi URL) dan meminta pengindeksan beranda dan /jual-alat-geolistrik.html secara manual.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo (RM02) |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, margasetiateknik.jejualan.com (ADMT-300ZN) |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | elsa.brin.go.id (drone LiDAR), id.linkedin.com, kiwa.com |

Pengamatan: susunan 3 teratas sama persis dengan kemarin di ke-8 kata kunci. "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, kumparan (Supersting R8) sekitar posisi 14, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 16, made-in-china.com sekitar posisi 18 — tidak berubah. "harga alat geolistrik": tokopedia.com/alatgeo sekitar posisi 6, pse.ugm.ac.id sekitar posisi 11, tokopedia dimwit sekitar posisi 19. "jasa geolistrik": disway.id sekitar posisi 4; profil Google Business "sumur bor bogor baru" sekitar posisi 13 (dan sekitar posisi 19 di "jasa geolistrik jakarta"); pojoksatu.id sekitar posisi 24. "jasa geolistrik jakarta": indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 10. "jasa sondir jakarta": selain disway.id, tetap tidak ada penyedia jasa sondir sungguhan di 18 besar. "jasa boring SPT": indotrading (jasa bore pile, jasa pengeboran) sekitar posisi 7 dan 12. "jasa georadar": Leica Geosystems (id-id) sekitar posisi 5; indotrading (jual georadar, Medan) dan testingindonesia.co.id sekitar posisi 11–12 tetap satu-satunya hasil Indonesia. "jasa survei LiDAR": Geoconsol sekitar posisi 4; halorobotics.com, ukdn.geo.ugm.ac.id dan Terra Drone Indonesia tetap penyedia Indonesia yang muncul. Pencarian "jasa geolistrik Tangerang" hanya memunculkan jurnal/penelitian (Unpad: tipologi akuifer Kota Tangerang dengan geolistrik dan hidrokimia; Trisakti; UPI; neliti: sebaran akuifer), detik.com (sumur bor) dan halaman jasa PSE UGM — belum ada pesaing jasa geolistrik lokal di Tangerang.

## 2026-12-18 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 39 URL (tambahan sejak kemarin: /wilayah/tangerang-selatan.html dan /artikel/konfigurasi-schlumberger-wenner-dipole-dipole.html). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang atau ganda.
- Judul dan meta description: terisi dan unik di ke-39 halaman; canonical sesuai URL masing-masing. Halaman baru: Tangerang Selatan (judul 64 karakter, description 159), konfigurasi Schlumberger/Wenner/dipole-dipole (judul 60, description 157).
- Link internal, gambar, CSS dan ikon: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di halaman website.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (WebFetch PROVENANCE_REQUIRED). Cadangan: deploy GitHub Pages #80 (commit c69e117, halaman Tangerang Selatan + artikel konfigurasi, 18 Des 09:53 WIB) sukses; #79 dan #78 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id`: belum ada hasil dari domain ini (hanya jurnal kampus, LinkedIn, dan situs lain yang tidak terkait).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan "jasa geolistrik Tangerang Selatan": belum muncul.
- Kesimpulan: belum ada halaman yang terlihat terindeks (hari ke-23 pemantauan). Tetap disarankan pemilik mengecek Google Search Console (Inspeksi URL) dan meminta pengindeksan beranda dan /jual-alat-geolistrik.html secara manual.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo (RM02) |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, margasetiateknik.jejualan.com (ADMT-300ZN) |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | elsa.brin.go.id (drone LiDAR), id.linkedin.com, Geoconsol (LinkedIn) |

Pengamatan: susunan 3 teratas sama dengan kemarin di 7 dari 8 kata kunci; satu-satunya perubahan, di "jasa survei LiDAR" Geoconsol naik dari sekitar posisi 4 ke posisi 3 (kiwa.com turun ke posisi 4). "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, kumparan (Supersting R8) sekitar posisi 14, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 15, made-in-china.com sekitar posisi 18 — praktis tidak berubah. "harga alat geolistrik": tokopedia.com/alatgeo sekitar posisi 6, pse.ugm.ac.id sekitar posisi 11, tokopedia dimwit sekitar posisi 19. "jasa geolistrik": disway.id sekitar posisi 4; profil Google Business "sumur bor bogor baru" sekitar posisi 13 (dan sekitar posisi 19 di "jasa geolistrik jakarta"); pojoksatu.id sekitar posisi 24. "jasa geolistrik jakarta": indotrading "surveibumipresisi" sekitar posisi 10. "jasa sondir jakarta": selain disway.id, tetap tidak ada penyedia jasa sondir sungguhan di 18 besar. "jasa boring SPT": indotrading (jasa bore pile, jasa pengeboran) sekitar posisi 7 dan 12. "jasa georadar": Leica Geosystems (id-id) sekitar posisi 5; testingindonesia.co.id dan indotrading (jual georadar, Medan) sekitar posisi 10–11 tetap satu-satunya hasil Indonesia. "jasa survei LiDAR": halorobotics.com, ukdn.geo.ugm.ac.id dan Terra Drone Indonesia tetap penyedia Indonesia yang muncul. Pencarian "jasa geolistrik Tangerang Selatan" hanya memunculkan jurnal/penelitian (IPB: sebaran akuifer metode tahanan jenis di Kota Tangerang Selatan; Trisakti; Unpad; UPI), detik.com (sumur bor) dan halaman jasa PSE UGM — belum ada pesaing jasa geolistrik lokal di Tangerang Selatan.

## 2026-12-19 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 40 URL (tambahan sejak kemarin: /wilayah/bogor.html). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang atau ganda.
- Judul dan meta description: terisi dan unik di ke-40 halaman; canonical sesuai URL masing-masing.
- Link internal, gambar, CSS dan ikon: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di halaman website.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (WebFetch PROVENANCE_REQUIRED; akses shell ke domain diblokir proxy). Cadangan: deploy GitHub Pages #82 (commit 47dcecf, halaman Bogor, 19 Des 09:51 WIB) sukses; #81 dan #80 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id`: belum ada hasil dari domain ini (hanya jurnal kampus, LinkedIn, dan situs lain yang tidak terkait).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan "jasa geolistrik Bogor": belum muncul.
- Kesimpulan: belum ada halaman yang terlihat terindeks (hari ke-24 pemantauan). Tetap disarankan pemilik mengecek Google Search Console (Inspeksi URL) dan meminta pengindeksan beranda dan /jual-alat-geolistrik.html secara manual.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo (RM02) |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, margasetiateknik.jejualan.com (ADMT-300ZN) |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | elsa.brin.go.id (drone LiDAR), id.linkedin.com, Geoconsol (LinkedIn) |

Pengamatan: susunan 3 teratas sama persis dengan kemarin di ke-8 kata kunci. "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, kumparan (Supersting R8) sekitar posisi 14, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 15, made-in-china.com sekitar posisi 18 — tidak berubah. "harga alat geolistrik": tokopedia.com/alatgeo sekitar posisi 6, pse.ugm.ac.id sekitar posisi 10, tokopedia dimwit sekitar posisi 18. "jasa geolistrik": disway.id sekitar posisi 4; profil Google Business "sumur bor bogor baru" sekitar posisi 13; muncul baru clip.africa (PT Geochem Survey International, jasa survei soil thermal resistivity) sekitar posisi 18; pojoksatu.id sekitar posisi 23. "jasa geolistrik jakarta": indotrading "surveibumipresisi" sekitar posisi 10; "sumur bor bogor baru" sekitar posisi 18; muncul baru di urutan bawah: Geoservices (JobStreet), clip.africa (Geochem Survey) dan profil Mahakarya Geo Survey (geospatialworld) sekitar posisi 22–24. "jasa sondir jakarta": selain disway.id, tetap tidak ada penyedia jasa sondir sungguhan di 17 besar. "jasa boring SPT": indotrading (jasa bore pile, jasa pengeboran) sekitar posisi 7 dan 12. "jasa georadar": Leica Geosystems (id-id) sekitar posisi 5; indotrading (jual georadar, Medan) dan testingindonesia.co.id sekitar posisi 11–12 tetap satu-satunya hasil Indonesia. "jasa survei LiDAR": kiwa.com sekitar posisi 4; halorobotics.com, ukdn.geo.ugm.ac.id tetap penyedia Indonesia yang muncul (Terra Drone Indonesia tidak terlihat hari ini). Pencarian "jasa geolistrik Bogor": detik.com (sumur bor) di posisi 1–2, profil Google Business "sumur bor bogor baru" di posisi 3–4, sisanya jurnal/penelitian (Trisakti, ITNY: akuifer Cibodas Bogor, IPB, Unpad, Unpak) dan halaman jasa PSE UGM — profil Google Business lokal tampak sangat berpengaruh untuk pencarian per kota.

## 2026-12-20 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 41 URL (tambahan sejak kemarin: /wilayah/depok.html). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang atau ganda.
- Judul dan meta description: terisi dan unik di ke-41 halaman; canonical sesuai URL masing-masing.
- Link internal, gambar, CSS dan ikon: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di halaman website.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (WebFetch PROVENANCE_REQUIRED; akses shell ke domain diblokir proxy). Cadangan: deploy GitHub Pages #84 (commit 9eb244d, halaman Depok, 20 Des 09:51 WIB) sukses; #83 dan #82 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id`: belum ada hasil dari domain ini (hanya jurnal kampus, LinkedIn, dan situs lain yang tidak terkait).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan "jasa geolistrik Depok": belum muncul.
- Kesimpulan: belum ada halaman yang terlihat terindeks (hari ke-25 pemantauan). Tetap disarankan pemilik mengecek Google Search Console (Inspeksi URL) dan meminta pengindeksan beranda dan /jual-alat-geolistrik.html secara manual.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo (RM02) |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, margasetiateknik.jejualan.com (ADMT-300ZN) |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | elsa.brin.go.id (drone LiDAR), id.linkedin.com, Geoconsol (LinkedIn) |

Pengamatan: susunan 3 teratas sama persis dengan kemarin di ke-8 kata kunci (hari kedua berturut-turut). "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, kumparan (Supersting R8) sekitar posisi 14, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 15, made-in-china.com sekitar posisi 18 — tidak berubah. "harga alat geolistrik": tokopedia.com/alatgeo sekitar posisi 6, pse.ugm.ac.id sekitar posisi 10, tokopedia dimwit sekitar posisi 18 — tidak berubah. "jasa geolistrik": disway.id sekitar posisi 4; profil Google Business "sumur bor bogor baru" sekitar posisi 13; clip.africa (Geochem Survey) sekitar posisi 18; pojoksatu.id sekitar posisi 23. "jasa geolistrik jakarta": indotrading "surveibumipresisi" sekitar posisi 10; "sumur bor bogor baru" sekitar posisi 18; Geoservices (JobStreet), clip.africa dan Mahakarya Geo Survey sekitar posisi 22–24. "jasa sondir jakarta": selain disway.id, tetap tidak ada penyedia jasa sondir sungguhan di 17 besar (profil Google Business jasa angkut/buang puing muncul sekitar posisi 4). "jasa boring SPT": indotrading (jasa bore pile, jasa pengeboran) sekitar posisi 7 dan 12. "jasa georadar": Leica Geosystems (id-id) sekitar posisi 5; indotrading (jual georadar, Medan) dan testingindonesia.co.id sekitar posisi 11–12. "jasa survei LiDAR": kiwa.com sekitar posisi 4; halorobotics.com (posisi 14–15) dan ukdn.geo.ugm.ac.id (posisi 17) tetap penyedia Indonesia yang muncul. Pencarian "jasa geolistrik Depok": posisi 1 sebuah profil Google Business (nama usahanya tidak terlihat di hasil), lalu jurnal IPB (eksplorasi air tanah Jakarta), perpusnas, PSE UGM dan detik.com (sumur bor); "sumur bor bogor baru" sekitar posisi 17 — selain profil Google Business, belum ada pesaing jasa geolistrik lokal di Depok. Ini menguatkan pola kemarin: untuk pencarian per kota, profil Google Business sangat berpengaruh.

## 2026-12-21 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 43 URL (tambahan sejak kemarin: /wilayah/cikarang.html dan artikel geolistrik 1D vs 2D). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang atau ganda.
- Judul dan meta description: terisi dan unik di ke-43 halaman; canonical sesuai URL masing-masing.
- Link internal, gambar, CSS dan ikon: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di halaman website.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (WebFetch PROVENANCE_REQUIRED). Cadangan: deploy GitHub Pages #86 (commit 61aa268, halaman Cikarang + artikel 1D vs 2D, 21 Des 09:53 WIB) sukses; #85 dan #84 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id`: belum ada hasil dari domain ini (hanya jurnal kampus, LinkedIn, dan situs lain yang tidak terkait).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan "jasa geolistrik Cikarang": belum muncul.
- Kesimpulan: belum ada halaman yang terlihat terindeks (hari ke-26 pemantauan). Tetap disarankan pemilik mengecek Google Search Console (Inspeksi URL) dan meminta pengindeksan beranda dan /jual-alat-geolistrik.html secara manual.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo (RM02) |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, journals.unpad.ac.id |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | elsa.brin.go.id (drone LiDAR), Geoconsol (LinkedIn), id.linkedin.com |

Pengamatan: susunan 3 teratas sama dengan kemarin di 6 dari 8 kata kunci. Perubahan: "harga alat geolistrik" — journals.unpad.ac.id masuk posisi 3, margasetiateknik (ADMT-300ZN) turun ke sekitar posisi 4; "jasa survei LiDAR" — Geoconsol dan id.linkedin.com bertukar posisi 2–3. "jual alat geolistrik": margasetiateknik sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, kumparan (Supersting R8) sekitar posisi 14, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 15, made-in-china.com sekitar posisi 18 — tidak berubah. "harga alat geolistrik": tokopedia.com/alatgeo sekitar posisi 6, pse.ugm.ac.id sekitar posisi 11, tokopedia dimwit sekitar posisi 18. "jasa geolistrik": disway.id sekitar posisi 4; profil Google Business "sumur bor bogor baru" sekitar posisi 13; clip.africa (Geochem Survey) sekitar posisi 18; pojoksatu.id sekitar posisi 23. "jasa geolistrik jakarta": indotrading "surveibumipresisi" sekitar posisi 10; "sumur bor bogor baru" sekitar posisi 18; Geoservices (JobStreet), clip.africa dan Mahakarya Geo Survey sekitar posisi 22–24. "jasa sondir jakarta": selain disway.id, tetap tidak ada penyedia jasa sondir sungguhan di 17 besar. "jasa boring SPT": indotrading (jasa bore pile, jasa pengeboran) sekitar posisi 7 dan 12. "jasa georadar": Leica Geosystems (id-id) sekitar posisi 5; indotrading (jual georadar, Medan) dan testingindonesia.co.id sekitar posisi 11–12. "jasa survei LiDAR": kiwa.com sekitar posisi 4; halorobotics.com (posisi 14–15) dan ukdn.geo.ugm.ac.id (posisi 17). Pencarian "jasa geolistrik Cikarang": didominasi jurnal (potensi air tanah Cikarang: Jurnal Air Indonesia, neliti, ESDM, Trisakti), PSE UGM dan detik.com; direktori cybo.com (mapping service Cikarang) sekitar posisi 13 dan profil Google Business "sumur bor bogor baru" sekitar posisi 14 — belum ada pesaing jasa geolistrik lokal di Cikarang.

## 2026-12-22 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 44 URL (tambahan sejak kemarin: /wilayah/karawang.html). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang atau ganda.
- Judul dan meta description: terisi dan unik di ke-44 halaman; canonical sesuai URL masing-masing.
- Link internal, gambar, CSS dan ikon: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di halaman website.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (WebFetch PROVENANCE_REQUIRED). Cadangan: deploy GitHub Pages #88 (commit bf12df5, halaman Karawang, 22 Des 09:50 WIB) sukses; #87 dan #86 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id`: belum ada hasil dari domain ini (hanya jurnal kampus, LinkedIn, dan situs lain yang tidak terkait).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan "jasa geolistrik Karawang": belum muncul.
- Kesimpulan (dikoreksi): SUDAH terindeks menurut tangkapan layar pemilik dari Google; minimal beranda, Kediri, dan Surabaya. WebSearch tidak bisa dipakai untuk menilai status indeks.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo (RM02) |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, journals.unpad.ac.id |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | elsa.brin.go.id (drone LiDAR), Geoconsol (LinkedIn), id.linkedin.com |

Pengamatan: susunan 3 teratas sama persis dengan kemarin di ke-8 kata kunci. "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, kumparan (Supersting R8) sekitar posisi 14, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 15, made-in-china.com sekitar posisi 18 — tidak berubah. "harga alat geolistrik": margasetiateknik sekitar posisi 4, tokopedia.com/alatgeo sekitar posisi 6, pse.ugm.ac.id sekitar posisi 11, tokopedia dimwit sekitar posisi 18. "jasa geolistrik": disway.id sekitar posisi 4; profil Google Business "sumur bor bogor baru" sekitar posisi 13; clip.africa (Geochem Survey) sekitar posisi 18; pojoksatu.id sekitar posisi 23. "jasa geolistrik jakarta": indotrading "surveibumipresisi" sekitar posisi 10; "sumur bor bogor baru" sekitar posisi 19; Geoservices (JobStreet), clip.africa dan Mahakarya Geo Survey sekitar posisi 22–24 (muncul juga halaman GitHub iklan tukang listrik sekitar posisi 21, tidak relevan). "jasa sondir jakarta": selain disway.id, tetap tidak ada penyedia jasa sondir sungguhan di 17 besar. "jasa boring SPT": indotrading (jasa bore pile, jasa pengeboran) sekitar posisi 7 dan 12. "jasa georadar": Leica Geosystems (id-id) sekitar posisi 5; indotrading (jual georadar, Medan) dan testingindonesia.co.id sekitar posisi 11–12. "jasa survei LiDAR": kiwa.com sekitar posisi 4; muncul LM Instruments (sites.google, layanan aerial mapping/LiDAR) sekitar posisi 5; halorobotics.com (posisi 14–15) dan ukdn.geo.ugm.ac.id (posisi 17). Pencarian "jasa geolistrik Karawang": didominasi jurnal (UNRI, UIN Jakarta: model 3D akuifer Parungmulya Karawang, neliti Cikarang), PSE UGM, OLX kategori jasa Karawang, Indeed (PT Geoservices) dan detik.com (sumur bor) — tidak ada profil Google Business maupun pesaing jasa geolistrik lokal di Karawang.

## 2026-12-23 (pantauan harian)

**Kesehatan website (dicek dari repo dan live):**
- Sitemap berisi 46 URL (tambahan sejak kemarin: /wilayah/serang.html dan artikel survei pentanahan/grounding). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang atau ganda.
- Judul dan meta description: terisi dan unik di ke-46 halaman; canonical sesuai URL masing-masing.
- Link internal, gambar, CSS dan ikon: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di file website di repo.
- Cek live (WebFetch) BERHASIL hari ini: 46 dari 46 URL terbuka, tidak ada 404 (beberapa sempat kena batas kunjungan layanan WebFetch lalu berhasil pada percobaan ulang). Halaman baru Serang dan artikel grounding sudah tayang.
- Catatan: WebFetch untuk /wilayah/jakarta.html dan /portofolio.html memberi salinan simpanan lama (26 Nov 2026) yang masih bernama "GeoSurvey Nusantara"; file di repo sudah benar, jadi ini cache layanan WebFetch, bukan masalah website.
- Tidak ada perbaikan yang perlu dilakukan hari ini.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id` via WebSearch: tidak ada hasil dari domain ini (hanya jurnal kampus, LinkedIn, dll.).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan "jasa geolistrik Serang": belum muncul di WebSearch.
- Kesimpulan: tetap mengikuti koreksi 22 Des — website SUDAH terindeks menurut tangkapan layar pemilik (minimal beranda, Kediri, Surabaya). WebSearch tidak bisa dipakai untuk menilai status indeks; pastikan via Google Search Console.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo (RM02) |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, journals.unpad.ac.id |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | Geoconsol (LinkedIn), id.linkedin.com, elsa.brin.go.id (drone LiDAR) |

Pengamatan: susunan 3 teratas sama dengan kemarin di 7 dari 8 kata kunci; hanya "jasa survei LiDAR" berubah urutan (elsa.brin.go.id turun dari posisi 1 ke 3). "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, kumparan (Supersting R8) sekitar posisi 14, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 15, made-in-china.com sekitar posisi 18 — tidak berubah. "harga alat geolistrik": margasetiateknik sekitar posisi 4, tokopedia.com/alatgeo sekitar posisi 6, pse.ugm.ac.id sekitar posisi 11, tokopedia dimwit sekitar posisi 18. "jasa geolistrik": disway.id sekitar posisi 4; profil Google Business "sumur bor bogor baru" sekitar posisi 13; clip.africa (Geochem Survey) sekitar posisi 18; pojoksatu.id sekitar posisi 23. "jasa geolistrik jakarta": indotrading "surveibumipresisi" sekitar posisi 10; "sumur bor bogor baru" sekitar posisi 19; Geoservices (JobStreet) sekitar posisi 20, clip.africa dan Mahakarya Geo Survey sekitar posisi 23–24. "jasa sondir jakarta": selain disway.id, tetap tidak ada penyedia jasa sondir sungguhan (profil Google Business jasa angkut/buang puing sekitar posisi 4). "jasa boring SPT": indotrading (jasa bore pile, jasa pengeboran) sekitar posisi 7 dan 12. "jasa georadar": Leica Geosystems (id-id) sekitar posisi 5; indotrading (jual georadar, Medan) dan testingindonesia.co.id sekitar posisi 11–12. "jasa survei LiDAR": kiwa.com sekitar posisi 4; LM Instruments (sites.google) sekitar posisi 5; halorobotics.com sekitar posisi 12 dan 15; ukdn.geo.ugm.ac.id sekitar posisi 17. Pencarian "jasa geolistrik Serang": didominasi jurnal/riset (UIN Banten, UGM, Unpad, BRIN — air tanah dan gayaberat Serang), BMKG mikrozonasi Kota Serang dan detik.com (sumur bor) — tidak ada profil Google Business maupun pesaing jasa geolistrik lokal di Serang.

## 2026-12-24 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 47 URL (tambahan sejak kemarin: /wilayah/cilegon.html). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang atau ganda.
- Judul dan meta description: terisi dan unik di ke-47 halaman; canonical sesuai URL masing-masing.
- Link internal, gambar, CSS dan ikon: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di file website di repo.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal hari ini (WebFetch PROVENANCE_REQUIRED, izin tidak terjawab). Cadangan: deploy GitHub Pages #95 (commit 791f9f8, halaman Cilegon, 24 Des 09:50 WIB) sukses; #94 dan #93 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id` via WebSearch: tidak ada hasil dari domain ini (hanya jurnal kampus, LinkedIn, dll.).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan "jasa geolistrik Cilegon": belum muncul di WebSearch.
- Kesimpulan: tetap mengikuti koreksi 22 Des — website SUDAH terindeks menurut tangkapan layar pemilik (minimal beranda, Kediri, Surabaya). WebSearch tidak bisa dipakai untuk menilai status indeks; pastikan via Google Search Console.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo (RM02) |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, journals.unpad.ac.id |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | Geoconsol (LinkedIn), id.linkedin.com, elsa.brin.go.id (drone LiDAR) |

Pengamatan: susunan 3 teratas sama persis dengan kemarin di ke-8 kata kunci. "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, kumparan (Supersting R8) sekitar posisi 14, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 15, made-in-china.com sekitar posisi 18 — tidak berubah. "harga alat geolistrik": margasetiateknik sekitar posisi 4, tokopedia.com/alatgeo sekitar posisi 6, pse.ugm.ac.id sekitar posisi 11, tokopedia dimwit sekitar posisi 18. "jasa geolistrik": disway.id sekitar posisi 4; profil Google Business "sumur bor bogor baru" sekitar posisi 13; clip.africa (Geochem Survey) sekitar posisi 18; pojoksatu.id sekitar posisi 23. "jasa geolistrik jakarta": indotrading "surveibumipresisi" sekitar posisi 10; "sumur bor bogor baru" sekitar posisi 18; Geoservices (JobStreet) sekitar posisi 22, clip.africa dan Mahakarya Geo Survey sekitar posisi 23–24. "jasa sondir jakarta": selain disway.id, tetap tidak ada penyedia jasa sondir sungguhan (profil Google Business jasa angkut/buang puing sekitar posisi 4). "jasa boring SPT": indotrading (jasa bore pile, jasa pengeboran) sekitar posisi 7 dan 12. "jasa georadar": Leica Geosystems (id-id) sekitar posisi 5; indotrading (jual georadar, Medan) dan testingindonesia.co.id sekitar posisi 11–12. "jasa survei LiDAR": kiwa.com sekitar posisi 4; LM Instruments (sites.google) sekitar posisi 5; baru muncul mavdrones.com (LiDAR Survey) sekitar posisi 7; halorobotics.com sekitar posisi 12 dan 15; ukdn.geo.ugm.ac.id sekitar posisi 17. Pencarian "jasa geolistrik Cilegon": didominasi riset/jurnal (UGM, ITNY, ITS, Undip, UIN Banten, Trisakti), BMKG mikrozonasi Kota Cilegon 2024, berita PLTGU dan profil kota — tidak ada profil Google Business maupun pesaing jasa geolistrik lokal di Cilegon.

## 2026-12-25 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 49 URL (tambahan sejak kemarin: /wilayah/bandung.html dan /artikel/cara-kerja-georadar-gpr.html). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang atau ganda.
- Judul dan meta description: terisi dan unik di ke-49 halaman; canonical sesuai URL masing-masing.
- Link internal, gambar, CSS dan ikon: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di file website di repo.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi hari ini (WebFetch PROVENANCE_REQUIRED, izin tidak terjawab — sama seperti 24 Des). Cadangan: deploy GitHub Pages #97 (commit f7ab255, halaman Bandung + artikel georadar, 25 Des 09:52 WIB) sukses; #96 dan #95 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id` via WebSearch: tidak ada hasil dari domain ini (hanya jurnal kampus, LinkedIn, dll.).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan "jasa geolistrik Bandung": belum muncul di WebSearch.
- Kesimpulan: tetap mengikuti koreksi 22 Des — website SUDAH terindeks menurut tangkapan layar pemilik (minimal beranda, Kediri, Surabaya). WebSearch tidak bisa dipakai untuk menilai status indeks; pastikan via Google Search Console.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo (RM02) |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, journals.unpad.ac.id |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | Geoconsol (LinkedIn), id.linkedin.com, elsa.brin.go.id (drone LiDAR) |

Pengamatan: susunan 3 teratas sama persis dengan kemarin di ke-8 kata kunci. "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, kumparan (Supersting R8) sekitar posisi 14, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 15, made-in-china.com sekitar posisi 18 — tidak berubah. "harga alat geolistrik": margasetiateknik sekitar posisi 4, tokopedia.com/alatgeo sekitar posisi 6, pse.ugm.ac.id sekitar posisi 11, tokopedia dimwit sekitar posisi 18 — tidak berubah. "jasa geolistrik": disway.id sekitar posisi 4; profil Google Business "sumur bor bogor baru" sekitar posisi 13; clip.africa (Geochem Survey) sekitar posisi 18; pojoksatu.id sekitar posisi 23. "jasa geolistrik jakarta": indotrading "surveibumipresisi" sekitar posisi 10; "sumur bor bogor baru" naik ke sekitar posisi 16; Geoservices (JobStreet) sekitar posisi 19; clip.africa dan Mahakarya Geo Survey sekitar posisi 22–23. "jasa sondir jakarta": selain disway.id, tetap tidak ada penyedia jasa sondir sungguhan (profil Google Business jasa angkut/buang puing sekitar posisi 4). "jasa boring SPT": indotrading (jasa bore pile) sekitar posisi 7; indotrading "jasa pengeboran" tidak muncul hari ini; muncul "mitra geo" (muckrack) sekitar posisi 17. "jasa georadar": Leica Geosystems (id-id) sekitar posisi 5; indotrading (jual georadar, Medan) dan testingindonesia.co.id sekitar posisi 11–12. "jasa survei LiDAR": LM Instruments (sites.google) sekitar posisi 4, kiwa.com sekitar posisi 5; mavdrones.com sekitar posisi 7; halorobotics.com sekitar posisi 12 dan 15; ukdn.geo.ugm.ac.id sekitar posisi 17. Pencarian "jasa geolistrik Bandung": didominasi jurnal/riset (UIN SGD, Unpad, ESDM/JGSM, ITS, Unisba, UPI), BRIN dan PSE UGM — tidak ada profil Google Business maupun pesaing jasa geolistrik lokal di Bandung.

## 2026-12-26 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 50 URL (tambahan sejak kemarin: /wilayah/purwakarta.html). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang atau ganda.
- Judul dan meta description: terisi dan unik di ke-50 halaman; canonical sesuai URL masing-masing.
- Link internal, gambar, CSS dan ikon: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di file website di repo.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (WebFetch PROVENANCE_REQUIRED, izin tidak terjawab — sama seperti 24–25 Des). Cadangan: deploy GitHub Pages #99 (commit ce22daf, halaman Purwakarta, 26 Des 09:50 WIB) sukses; #98 dan #97 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id` via WebSearch: tidak ada hasil dari domain ini (hanya jurnal kampus, LinkedIn, dll.).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara": belum muncul di WebSearch.
- Kesimpulan: tetap mengikuti koreksi 22 Des — website SUDAH terindeks menurut tangkapan layar pemilik (minimal beranda, Kediri, Surabaya). WebSearch tidak bisa dipakai untuk menilai status indeks; pastikan via Google Search Console.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo (RM02) |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, journals.unpad.ac.id |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | Geoconsol (LinkedIn), id.linkedin.com, elsa.brin.go.id (drone LiDAR) |

Pengamatan: susunan 3 teratas sama dengan kemarin di ke-8 kata kunci. "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, kumparan (Supersting R8) sekitar posisi 14, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 16, made-in-china.com sekitar posisi 18. "harga alat geolistrik": margasetiateknik sekitar posisi 4, tokopedia.com/alatgeo sekitar posisi 6, pse.ugm.ac.id sekitar posisi 11, tokopedia dimwit sekitar posisi 18 — tidak berubah. "jasa geolistrik": disway.id sekitar posisi 4; profil Google Business "sumur bor bogor baru" sekitar posisi 13; clip.africa (Geochem Survey) sekitar posisi 18; pojoksatu.id sekitar posisi 23 — tidak berubah. "jasa geolistrik jakarta": indotrading "surveibumipresisi" sekitar posisi 10; "sumur bor bogor baru" sekitar posisi 16; Geoservices (JobStreet) naik ke sekitar posisi 17; clip.africa dan Mahakarya Geo Survey sekitar posisi 22–23. "jasa sondir jakarta": selain disway.id, tetap tidak ada penyedia jasa sondir sungguhan. "jasa boring SPT": indotrading (jasa bore pile) sekitar posisi 7; "mitra geo" (muckrack) sekitar posisi 17. "jasa georadar": Leica Geosystems (id-id) sekitar posisi 5; indotrading (jual georadar, Medan) dan testingindonesia.co.id sekitar posisi 11–12. "jasa survei LiDAR": LM Instruments sekitar posisi 4, kiwa.com sekitar posisi 5, mavdrones.com sekitar posisi 7, halorobotics.com sekitar posisi 12 dan 15, ukdn.geo.ugm.ac.id sekitar posisi 17 — tidak berubah.

## 2026-12-27 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 51 URL (tambahan sejak kemarin: /wilayah/subang.html). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang atau ganda.
- Judul dan meta description: terisi dan unik di ke-51 halaman; canonical sesuai URL masing-masing.
- Link internal, gambar, CSS dan ikon: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di file website di repo.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (WebFetch PROVENANCE_REQUIRED, izin tidak terjawab — sama seperti 24–26 Des). Cadangan: deploy GitHub Pages #101 (commit f001d36, halaman Subang + penguatan jual alat geolistrik, 27 Des 09:51 WIB) sukses; #100 dan #99 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id` via WebSearch: tidak ada hasil dari domain ini (hanya jurnal kampus, LinkedIn, dll.).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara": belum muncul di WebSearch.
- Kesimpulan: tetap mengikuti koreksi 22 Des — website SUDAH terindeks menurut tangkapan layar pemilik (minimal beranda, Kediri, Surabaya). WebSearch tidak bisa dipakai untuk menilai status indeks; pastikan via Google Search Console.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo (RM02) |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, journals.unpad.ac.id |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | elsa.brin.go.id (drone LiDAR), Geoconsol (LinkedIn), id.linkedin.com |

Pengamatan: 3 teratas sama dengan kemarin di 7 dari 8 kata kunci; hanya "jasa survei LiDAR" berubah urutan (elsa.brin.go.id naik ke posisi 1). "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, kumparan (Supersting R8) sekitar posisi 14, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 16, made-in-china.com sekitar posisi 18 — tidak berubah. "harga alat geolistrik": margasetiateknik sekitar posisi 4, tokopedia.com/alatgeo sekitar posisi 6, pse.ugm.ac.id sekitar posisi 11, tokopedia dimwit sekitar posisi 18 — tidak berubah. "jasa geolistrik": disway.id sekitar posisi 4; profil Google Business "sumur bor bogor baru" sekitar posisi 13; clip.africa (Geochem Survey) sekitar posisi 18; pojoksatu.id sekitar posisi 23 — tidak berubah. "jasa geolistrik jakarta": indotrading "surveibumipresisi" sekitar posisi 10; "sumur bor bogor baru" sekitar posisi 16; Geoservices (JobStreet) sekitar posisi 18; clip.africa dan Mahakarya Geo Survey sekitar posisi 22–23. "jasa sondir jakarta": selain disway.id, tetap tidak ada penyedia jasa sondir sungguhan (profil Google Business jasa angkut/buang puing sekitar posisi 4). "jasa boring SPT": indotrading (jasa bore pile) sekitar posisi 7; indotrading "jasa pengeboran" muncul lagi sekitar posisi 12; "mitra geo" (muckrack) sekitar posisi 18. "jasa georadar": Leica Geosystems (id-id) sekitar posisi 5; indotrading (jual georadar, Medan) dan testingindonesia.co.id sekitar posisi 11–12. "jasa survei LiDAR": kiwa.com sekitar posisi 4, LM Instruments sekitar posisi 5, mavdrones.com sekitar posisi 8, halorobotics.com sekitar posisi 14–15, ukdn.geo.ugm.ac.id sekitar posisi 17.

## 2026-12-28 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 53 URL (tambahan sejak kemarin: /wilayah/cirebon.html dan /artikel/perawatan-alat-geolistrik.html). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang atau ganda.
- Judul dan meta description: terisi dan unik di ke-53 halaman; canonical sesuai URL masing-masing.
- Link internal, gambar, CSS dan ikon: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di file website di repo.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (WebFetch PROVENANCE_REQUIRED, izin tidak terjawab; curl ke domain diblokir proxy sesi, HTTP 403 — sama seperti 24–27 Des). Cadangan: deploy GitHub Pages #103 (commit d1593b7, halaman Cirebon + artikel perawatan alat, 28 Des 09:52 WIB) sukses; #102 dan #101 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id` via WebSearch: tidak ada hasil dari domain ini (hanya jurnal kampus, LinkedIn, dll.).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan "jasa geolistrik Cirebon": belum muncul di WebSearch.
- Kesimpulan: tetap mengikuti koreksi 22 Des — website SUDAH terindeks menurut tangkapan layar pemilik (minimal beranda, Kediri, Surabaya). WebSearch tidak bisa dipakai untuk menilai status indeks; pastikan via Google Search Console.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo (RM02) |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, journals.unpad.ac.id |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | elsa.brin.go.id (drone LiDAR), Geoconsol (LinkedIn), id.linkedin.com |

Pengamatan: susunan 3 teratas sama dengan kemarin di 7 dari 8 kata kunci; hanya "jasa survei LiDAR" bergeser (elsa.brin.go.id naik ke posisi 1). "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, kumparan (Supersting R8) sekitar posisi 14, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 16, made-in-china.com sekitar posisi 18 — tidak berubah. "harga alat geolistrik": margasetiateknik sekitar posisi 4, tokopedia.com/alatgeo sekitar posisi 6, pse.ugm.ac.id sekitar posisi 11, tokopedia dimwit sekitar posisi 18 — tidak berubah. "jasa geolistrik": disway.id sekitar posisi 4; profil Google Business "sumur bor bogor baru" sekitar posisi 13; clip.africa (Geochem Survey) sekitar posisi 18; pojoksatu.id sekitar posisi 23 — tidak berubah. "jasa geolistrik jakarta": indotrading "surveibumipresisi" sekitar posisi 11; "sumur bor bogor baru" sekitar posisi 17; Geoservices (JobStreet) sekitar posisi 18; clip.africa sekitar posisi 23; Mahakarya Geo Survey tidak muncul hari ini. "jasa sondir jakarta": selain disway.id, tetap tidak ada penyedia jasa sondir sungguhan (profil Google Business jasa angkut/buang puing sekitar posisi 4). "jasa boring SPT": indotrading (jasa bore pile) sekitar posisi 7; "mitra geo" (muckrack) sekitar posisi 17. "jasa georadar": Leica Geosystems (id-id) sekitar posisi 5; indotrading (jual georadar, Medan) dan testingindonesia.co.id sekitar posisi 11–12. "jasa survei LiDAR": kiwa.com sekitar posisi 4, LM Instruments sekitar posisi 5, mavdrones.com sekitar posisi 8, halorobotics.com sekitar posisi 13 dan 15, ukdn.geo.ugm.ac.id sekitar posisi 17. Pencarian "jasa geolistrik Cirebon": didominasi jurnal/riset (UNNES, ISTN, ITS, Walisongo, UIN SGD), berita ESDM/BPS/JPNN, OLX dan direktori Cybo — tidak ada profil Google Business maupun pesaing jasa geolistrik lokal di Cirebon.

## 2026-12-29 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 54 URL (tambahan sejak kemarin: /wilayah/sukabumi.html). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang atau ganda.
- Judul dan meta description: terisi dan unik di ke-54 halaman; canonical sesuai URL masing-masing.
- Link internal, gambar, CSS dan ikon: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di file website di repo.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (WebFetch PROVENANCE_REQUIRED, izin tidak terjawab; curl ke domain diblokir proxy sesi, HTTP 403 — sama seperti 24–28 Des). Cadangan: deploy GitHub Pages #106 (commit fa73bbd, halaman Sukabumi, 29 Des 09:50 WIB) sukses; #105 (foto portofolio Morowali) dan #104 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id` via WebSearch: tidak ada hasil dari domain ini (hanya jurnal kampus, LinkedIn, dll.).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan "jasa geolistrik Sukabumi": belum muncul di WebSearch.
- Kesimpulan: tetap mengikuti koreksi 22 Des — website SUDAH terindeks menurut tangkapan layar pemilik (minimal beranda, Kediri, Surabaya). WebSearch tidak bisa dipakai untuk menilai status indeks; pastikan via Google Search Console.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo (RM02) |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, journals.unpad.ac.id |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | elsa.brin.go.id (drone LiDAR), Geoconsol (LinkedIn), id.linkedin.com |

Pengamatan: susunan 3 teratas sama persis dengan kemarin di ke-8 kata kunci. "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, kumparan (Supersting R8) sekitar posisi 14, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 16, made-in-china.com sekitar posisi 18 — tidak berubah. "harga alat geolistrik": margasetiateknik sekitar posisi 4, tokopedia.com/alatgeo sekitar posisi 6, pse.ugm.ac.id sekitar posisi 11, tokopedia dimwit sekitar posisi 18 — tidak berubah. "jasa geolistrik": disway.id sekitar posisi 4; profil Google Business "sumur bor bogor baru" sekitar posisi 13; clip.africa (Geochem Survey) sekitar posisi 18; pojoksatu.id sekitar posisi 23 — tidak berubah. "jasa geolistrik jakarta": indotrading "surveibumipresisi" sekitar posisi 11; "sumur bor bogor baru" sekitar posisi 18; Geoservices (JobStreet) sekitar posisi 19; clip.africa sekitar posisi 23. "jasa sondir jakarta": selain disway.id, tetap tidak ada penyedia jasa sondir sungguhan (profil Google Business jasa angkut/buang puing sekitar posisi 4). "jasa boring SPT": indotrading (jasa bore pile) sekitar posisi 7; "mitra geo" (muckrack) sekitar posisi 17. "jasa georadar": Leica Geosystems (id-id) sekitar posisi 5; indotrading (jual georadar, Medan) dan testingindonesia.co.id sekitar posisi 11–12. "jasa survei LiDAR": kiwa.com sekitar posisi 4, LM Instruments sekitar posisi 5, mavdrones.com sekitar posisi 8, halorobotics.com sekitar posisi 13 dan 15, ukdn.geo.ugm.ac.id sekitar posisi 17. Pencarian "jasa geolistrik Sukabumi": didominasi jurnal/riset (UPI, Unpad, Unisba, Tekmira, Badan Geologi) dan berita (panas bumi Cisolok, Kompas); hanya profil Google Business "sumur bor bogor baru" sekitar posisi 18 — tidak ada pesaing jasa geolistrik lokal Sukabumi.

## 2026-12-30 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 56 URL (tambahan sejak kemarin: /wilayah/semarang.html dan artikel well logging sumur bor). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang atau ganda.
- Judul dan meta description: terisi dan unik di ke-56 halaman; canonical sesuai URL masing-masing.
- Link internal, gambar, CSS dan ikon: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di file website di repo.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (WebFetch PROVENANCE_REQUIRED, izin tidak terjawab — sama seperti 24–29 Des). Cadangan: deploy GitHub Pages #108 (commit c232616, halaman Semarang + artikel well logging, 30 Des 09:52 WIB) sukses; #107 dan #106 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id` via WebSearch: tidak ada hasil dari domain ini (hanya jurnal kampus, LinkedIn, dll.).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan "jasa geolistrik Semarang": belum muncul di WebSearch.
- Kesimpulan: tetap mengikuti koreksi 22 Des — website SUDAH terindeks menurut tangkapan layar pemilik (minimal beranda, Kediri, Surabaya). WebSearch tidak bisa dipakai untuk menilai status indeks; pastikan via Google Search Console.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo (RM02) |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, journals.unpad.ac.id |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | Geoconsol (LinkedIn), id.linkedin.com (profil perorangan), elsa.brin.go.id (drone LiDAR) |

Pengamatan: susunan 3 teratas sama dengan kemarin di 7 dari 8 kata kunci; hanya "jasa survei LiDAR" bergeser (Geoconsol dan profil LinkedIn naik, elsa.brin.go.id turun ke posisi 3). "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, kumparan (Supersting R8) sekitar posisi 14, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 16, made-in-china.com sekitar posisi 18 — tidak berubah. "harga alat geolistrik": margasetiateknik sekitar posisi 4, tokopedia.com/alatgeo sekitar posisi 6, pse.ugm.ac.id sekitar posisi 11, tokopedia dimwit sekitar posisi 18 — tidak berubah. "jasa geolistrik": disway.id sekitar posisi 4; profil Google Business "sumur bor bogor baru" sekitar posisi 12; clip.africa (Geochem Survey) sekitar posisi 18; pojoksatu.id sekitar posisi 23. "jasa geolistrik jakarta": indotrading "surveibumipresisi" sekitar posisi 11; "sumur bor bogor baru" sekitar posisi 16; Geoservices (JobStreet) sekitar posisi 19; clip.africa sekitar posisi 23. "jasa sondir jakarta": selain disway.id, tetap tidak ada penyedia jasa sondir sungguhan (profil Google Business jasa angkut/buang puing sekitar posisi 4). "jasa boring SPT": indotrading (jasa bore pile) sekitar posisi 7; indotrading "jasa pengeboran" sekitar posisi 12; "mitra geo" (muckrack) sekitar posisi 18. "jasa georadar": Leica Geosystems (id-id) sekitar posisi 5; indotrading (jual georadar, Medan) dan testingindonesia.co.id sekitar posisi 11–12. "jasa survei LiDAR": LM Instruments sekitar posisi 4, kiwa.com sekitar posisi 5, mavdrones.com sekitar posisi 7, halorobotics.com sekitar posisi 11 dan 15, ukdn.geo.ugm.ac.id sekitar posisi 17. Pencarian "jasa geolistrik Semarang": seluruhnya jurnal/riset (Undip, Unnes, Polines, Litbang Jateng, ITS, Walisongo) — tidak ada profil Google Business maupun pesaing jasa geolistrik lokal di Semarang.

## 2026-12-31 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 57 URL (tambahan sejak kemarin: /wilayah/kendal.html). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang atau ganda.
- Judul dan meta description: terisi dan unik di ke-57 halaman; canonical sesuai URL masing-masing.
- Link internal, gambar, CSS dan ikon: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di file website di repo.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (WebFetch PROVENANCE_REQUIRED, izin tidak terjawab — sama seperti 24–30 Des). Cadangan: deploy GitHub Pages #110 (commit 4b825e7, halaman Kendal, 31 Des 09:50 WIB) sukses; #109 dan #108 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id` via WebSearch: tidak ada hasil dari domain ini (hanya jurnal kampus, LinkedIn, dll.).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan "jasa geolistrik Kendal": belum muncul di WebSearch.
- Kesimpulan: tetap mengikuti koreksi 22 Des — website SUDAH terindeks menurut tangkapan layar pemilik (minimal beranda, Kediri, Surabaya). WebSearch tidak bisa dipakai untuk menilai status indeks; pastikan via Google Search Console.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo (RM02) |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, journals.unpad.ac.id |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | elsa.brin.go.id (drone LiDAR), Geoconsol (LinkedIn), id.linkedin.com (profil perorangan) |

Pengamatan: susunan 3 teratas sama dengan kemarin di 7 dari 8 kata kunci; "jasa survei LiDAR" kembali ke susunan 29 Des (elsa.brin.go.id posisi 1). "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, kumparan (Supersting R8) sekitar posisi 14, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 16, made-in-china.com sekitar posisi 18 — tidak berubah. "harga alat geolistrik": margasetiateknik sekitar posisi 4, tokopedia.com/alatgeo sekitar posisi 6, pse.ugm.ac.id sekitar posisi 11, tokopedia dimwit sekitar posisi 18 — tidak berubah. "jasa geolistrik": disway.id sekitar posisi 4; profil Google Business "sumur bor bogor baru" sekitar posisi 12; clip.africa (Geochem Survey) sekitar posisi 18; pojoksatu.id sekitar posisi 23 — tidak berubah. "jasa geolistrik jakarta": indotrading "surveibumipresisi" sekitar posisi 11; "sumur bor bogor baru" sekitar posisi 16; Geoservices (JobStreet) sekitar posisi 19; clip.africa sekitar posisi 23 — tidak berubah. "jasa sondir jakarta": selain disway.id, tetap tidak ada penyedia jasa sondir sungguhan (profil Google Business jasa angkut/buang puing sekitar posisi 4). "jasa boring SPT": indotrading (jasa bore pile) sekitar posisi 7; indotrading "jasa pengeboran" sekitar posisi 12; "mitra geo" (muckrack) sekitar posisi 18. "jasa georadar": Leica Geosystems (id-id) sekitar posisi 5; indotrading (jual georadar, Medan) dan testingindonesia.co.id sekitar posisi 11–12. "jasa survei LiDAR": kiwa.com sekitar posisi 4, LM Instruments sekitar posisi 5, mavdrones.com sekitar posisi 8, halorobotics.com sekitar posisi 14 dan 16, ukdn.geo.ugm.ac.id sekitar posisi 18. Pencarian "jasa geolistrik Kendal": seluruhnya jurnal/riset (Undip, UGM, UNS, Walisongo, Unpad, Badan Geologi) dan satu berita detik.com — tidak ada profil Google Business maupun pesaing jasa geolistrik lokal di Kendal.

## 2027-01-01 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 59 URL (tambahan sejak kemarin: /wilayah/solo.html dan artikel geolistrik eksplorasi nikel laterit). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang atau ganda.
- Judul dan meta description: terisi dan unik di ke-59 halaman; canonical sesuai URL masing-masing.
- Link internal, gambar, CSS dan ikon: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di file website di repo.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (WebFetch PROVENANCE_REQUIRED, izin tidak terjawab — sama seperti 24–31 Des). Cadangan: deploy GitHub Pages #112 (commit b77e8fe, halaman Solo + artikel nikel laterit, 1 Jan 09:52 WIB) sukses; #111 dan #110 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id` via WebSearch: tidak ada hasil dari domain ini (hanya jurnal kampus, LinkedIn, dll.).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan "jasa geolistrik Solo": belum muncul di WebSearch.
- Kesimpulan: tetap mengikuti koreksi 22 Des — website SUDAH terindeks menurut tangkapan layar pemilik (minimal beranda, Kediri, Surabaya). WebSearch tidak bisa dipakai untuk menilai status indeks; pastikan via Google Search Console.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo (RM02) |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, journals.unpad.ac.id |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | elsa.brin.go.id (drone LiDAR), Geoconsol (LinkedIn), id.linkedin.com (profil perorangan) |

Pengamatan: susunan 3 teratas sama persis dengan kemarin di ke-8 kata kunci. "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, elsa.brin.go.id (layanan AGI MiniSting) sekitar posisi 12, kumparan (Supersting R8) sekitar posisi 14, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 16, made-in-china.com sekitar posisi 18. "harga alat geolistrik": margasetiateknik sekitar posisi 4, tokopedia.com/alatgeo sekitar posisi 6, pse.ugm.ac.id sekitar posisi 11, tokopedia dimwit sekitar posisi 18 — tidak berubah. "jasa geolistrik": disway.id sekitar posisi 4; profil Google Business "sumur bor bogor baru" sekitar posisi 12; clip.africa (Geochem Survey) sekitar posisi 16; pojoksatu.id sekitar posisi 23. "jasa geolistrik jakarta": indotrading "surveibumipresisi" sekitar posisi 11; "sumur bor bogor baru" sekitar posisi 16; Geoservices (JobStreet) sekitar posisi 18; clip.africa sekitar posisi 23. "jasa sondir jakarta": selain disway.id, tetap tidak ada penyedia jasa sondir sungguhan (profil Google Business jasa angkut/buang puing sekitar posisi 4). "jasa boring SPT": indotrading (jasa bore pile) sekitar posisi 7; indotrading "jasa pengeboran" sekitar posisi 12; "mitra geo" (muckrack) sekitar posisi 18. "jasa georadar": Leica Geosystems (id-id) sekitar posisi 5; indotrading (jual georadar, Medan) dan testingindonesia.co.id sekitar posisi 11–12. "jasa survei LiDAR": kiwa.com sekitar posisi 4, LM Instruments sekitar posisi 5, mavdrones.com sekitar posisi 8, halorobotics.com sekitar posisi 14 dan 16, ukdn.geo.ugm.ac.id sekitar posisi 18. Pencarian "jasa geolistrik Solo": sebagian besar jurnal/riset (UII, UGM, Undip, Walisongo, UMM) dan berita detik.com; satu-satunya pesaing lokal adalah iklan spam penyedia bor air area Laweyan, Surakarta (di situs pihak ketiga opendata.hasadna.org.il) sekitar posisi 2 dan 8 — tidak ada profil Google Business maupun penyedia jasa geolistrik lokal Solo yang bersih.

## 2027-01-02 (pantauan harian)

**Kesehatan website (dicek dari repo):**
- Sitemap berisi 60 URL (tambahan sejak kemarin: /wilayah/yogyakarta.html). Semua halaman HTML di repo sudah masuk sitemap (kecuali file verifikasi Google); tidak ada URL sitemap yang filenya hilang atau ganda.
- Judul dan meta description: terisi dan unik di ke-60 halaman; canonical sesuai URL masing-masing.
- Link internal, gambar, CSS dan ikon: tidak ada yang rusak. Nama lama "GeoSurvey Nusantara": tidak ditemukan di file website di repo.
- Tidak ada perbaikan yang perlu dilakukan hari ini.
- Cek live: gagal lagi (WebFetch PROVENANCE_REQUIRED, izin tidak terjawab — sama seperti 24 Des–1 Jan). Cadangan: deploy GitHub Pages #114 (commit a671f16, halaman Yogyakarta, 2 Jan 09:51 WIB) sukses; #113 dan #112 juga sukses.

**Status indeks:**
- `site:ahligeotechgeolistrik.co.id` via WebSearch: tidak ada hasil dari domain ini (hanya jurnal kampus, LinkedIn, dll.).
- Pencarian nama "Ahli Geotech Geolistrik Nusantara" dan "jasa geolistrik Yogyakarta": belum muncul di WebSearch.
- Kesimpulan: tetap mengikuti koreksi 22 Des — website SUDAH terindeks menurut tangkapan layar pemilik (minimal beranda, Kediri, Surabaya). WebSearch tidak bisa dipakai untuk menilai status indeks; pastikan via Google Search Console.

**Kata kunci (perkiraan):**

| Kata kunci | Website muncul? | 3 hasil teratas |
|---|---|---|
| jual alat geolistrik (prioritas) | Tidak | tokopedia.com (toko dimwit), blog-distributoralatgeofisika.blogspot.com, tokopedia.com/alatgeo (RM02) |
| harga alat geolistrik | Tidak | its.ac.id (SOP alat geolistrik, PDF), journal.unindra.ac.id, journals.unpad.ac.id |
| jasa geolistrik | Tidak | pse.ugm.ac.id (jasa survei geofisika air tanah), detik.com (sumur bor), e-journal.unipma.ac.id |
| jasa geolistrik jakarta | Tidak | detik.com, pse.ugm.ac.id, detik.com |
| jasa sondir jakarta | Tidak | disway.id (artikel jasa sondir Jakarta), clutch.co, olx.co.id |
| jasa boring SPT | Tidak | id.scribd.com (prosedur boring & SPT), ejournal2.undip.ac.id, repository.ubb.ac.id |
| jasa georadar | Tidak | wikipedia (Ground-penetrating radar), wikipedia, geotech.hr (Kroasia) |
| jasa survei LiDAR | Tidak | elsa.brin.go.id (drone LiDAR), Geoconsol (LinkedIn), id.linkedin.com (profil perorangan) |

Pengamatan: susunan 3 teratas sama persis dengan kemarin di ke-8 kata kunci. "jual alat geolistrik": margasetiateknik (ADMT-300ZN) sekitar posisi 5, indotrading (jual-resistivity-meters) sekitar posisi 6, elsa.brin.go.id (AGI MiniSting) sekitar posisi 12, kumparan (Supersting R8) sekitar posisi 14, indotrading "surveibumipresisi" (SURVE 300RV) sekitar posisi 16, made-in-china.com sekitar posisi 18 — tidak berubah. "harga alat geolistrik": margasetiateknik sekitar posisi 4, tokopedia.com/alatgeo sekitar posisi 6, pse.ugm.ac.id sekitar posisi 11, tokopedia dimwit sekitar posisi 18 — tidak berubah. "jasa geolistrik": disway.id sekitar posisi 4; profil Google Business "sumur bor bogor baru" sekitar posisi 12; clip.africa (Geochem Survey) sekitar posisi 16; pojoksatu.id sekitar posisi 23. "jasa geolistrik jakarta": indotrading "surveibumipresisi" sekitar posisi 11; "sumur bor bogor baru" sekitar posisi 17; Geoservices (JobStreet) sekitar posisi 20; clip.africa sekitar posisi 24. "jasa sondir jakarta": selain disway.id, tetap tidak ada penyedia jasa sondir sungguhan (profil Google Business jasa angkut/buang puing sekitar posisi 4). "jasa boring SPT": indotrading (jasa bore pile) sekitar posisi 7; indotrading "jasa pengeboran" sekitar posisi 12; "mitra geo" (muckrack) sekitar posisi 18. "jasa georadar": Leica Geosystems (id-id) sekitar posisi 5; indotrading (jual georadar, Medan) dan testingindonesia.co.id sekitar posisi 11–12. "jasa survei LiDAR": kiwa.com sekitar posisi 4, LM Instruments sekitar posisi 5, mavdrones.com sekitar posisi 8, halorobotics.com sekitar posisi 14 dan 16, ukdn.geo.ugm.ac.id sekitar posisi 18. Pencarian "jasa geolistrik Yogyakarta": pse.ugm.ac.id (jasa survei geofisika air tanah) posisi 1, sisanya jurnal/riset (UGM, UNG, Unnes, ITS, ITNY, UIN Suka, Batan) dan info rekrutmen freelance geolistrik PT Geo Santara Indonesia (its.ac.id) — tidak ada profil Google Business maupun penyedia jasa geolistrik swasta lokal Yogyakarta.
