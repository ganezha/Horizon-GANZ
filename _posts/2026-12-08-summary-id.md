---
layout: default
title: "Edisi Horizon GANZ · 2026-12-08"
date: 2026-12-08
lang: id
collected: 29
unique_items: 29
analyzed: 29
selected: 15
approved: 10
revised: 2
---

> Dari 29 berita yang terkumpul, 10 masuk edisi ini.

---

**Repository Trending**
1. [Bitcoin Core: perangkat lunak untuk memvalidasi blok dan transaksi Bitcoin](#item-repo-trending-1) ⭐️ 9.0/10
2. [Strata: Menjalankan model AI di komputer sendiri](#item-repo-trending-2) ⭐️ 8.0/10
3. [oMLX: Menjalankan model bahasa secara lokal di Mac](#item-repo-trending-3) ⭐️ 8.0/10
4. [Infisical: Pengelolaan kredensial dan akses di satu tempat](#item-repo-trending-4) ⭐️ 8.0/10
5. [Chrome DevTools untuk asisten pemrograman AI](#item-repo-trending-5) ⭐️ 8.0/10
6. [Menata alur kerja agen AI dengan folder dan Markdown](#item-repo-trending-6) ⭐️ 8.0/10
7. [Unsloth: menjalankan dan melatih model AI di komputer sendiri](#item-repo-trending-7) ⭐️ 8.0/10
8. [wacrm: kelola percakapan pelanggan di WhatsApp](#item-repo-trending-8) ⭐️ 8.0/10
9. [OpenWorker: asisten AI desktop dan perangkat untuk membangun agen AI](#item-repo-trending-9) ⭐️ 7.0/10

**Berita Finansial**
1. [Pasar memperkirakan The Fed akan menaikkan suku bunga](#item-finance-news-1) ⭐️ 8.0/10

---

## Repository Trending

<a id="item-repo-trending-1"></a>
### [Bitcoin Core: perangkat lunak untuk memvalidasi blok dan transaksi Bitcoin](https://github.com/bitcoin/bitcoin) ⭐️ 9.0/10

Repositori ini digunakan untuk mengintegrasikan perubahan kode Bitcoin Core. Bitcoin Core terhubung ke jaringan peer-to-peer Bitcoin untuk mengunduh blok dan transaksi, lalu memvalidasi keduanya secara penuh. Saat mengompilasi Bitcoin Core, pengembang dapat memilih apakah akan menyertakan dompet dan antarmuka grafis.

Repositori ini ditujukan untuk pengembangan. Pengguna yang ingin menjalankan simpul \(node\) Bitcoin tanpa mengompilasi kode sumber dapat mengunduh \[rilis biner resmi yang siap pakai\]\(https://bitcoincore.org/en/download/\).

rss · GitHub Trending - Daily · Dec 7, 09:14

**Topik**: `#Bitcoin Core`, `#node Bitcoin`, `#peer-to-peer`, `#validasi transaksi`, `#dompet`

---

<a id="item-repo-trending-2"></a>
### [Strata: Menjalankan model AI di komputer sendiri](https://github.com/Niko1221/Strata) ⭐️ 8.0/10

Strata adalah perangkat lunak gratis dan bersumber terbuka untuk menjalankan model AI langsung di komputer sendiri tanpa perlu akun. Pengguna bisa memakainya untuk mengobrol dengan AI, menulis kode, atau bekerja dengan gambar. Misalnya, pengembang bisa memakai Strata dengan alat pemrograman favoritnya untuk meminta bantuan menulis kode dari model yang berjalan di komputernya sendiri.

Proyek ini menawarkan pemasangan sekali klik untuk Windows, Linux, dan macOS. Dokumentasinya menyebut dukungan untuk perangkat keras Intel, AMD, Nvidia, dan Apple, tetapi kebutuhan memori bergantung pada model dan paket yang dipilih.

rss · GitHub Trending - Daily · Dec 7, 09:14

**Topik**: `#AI lokal`, `#mesin inferensi`, `#lintas platform`, `#GitHub Trending`

---

<a id="item-repo-trending-3"></a>
### [oMLX: Menjalankan model bahasa secara lokal di Mac](https://github.com/jundot/omlx) ⭐️ 8.0/10

oMLX adalah server inferensi untuk menjalankan model bahasa besar \(LLM\) secara lokal di Mac dengan Apple Silicon. Server ini dapat dikelola dari bilah menu macOS. Dengan continuous batching, oMLX dapat memasukkan permintaan baru ke dalam kelompok yang sedang diproses. oMLX juga menggunakan cache KV bertingkat di memori dan SSD agar konteks yang sudah diproses dapat digunakan kembali.

Setelah mengunduh model, pengguna dapat mencobanya melalui antarmuka obrolan bawaan atau menghubungkan aplikasi klien yang kompatibel dengan API OpenAI ke server lokal oMLX.

rss · GitHub Trending - Daily · Dec 7, 09:14

**Topik**: `#LLM`, `#inferensi`, `#Apple Silicon`, `#macOS`, `#continuous batching`, `#cache KV`

---

<a id="item-repo-trending-4"></a>
### [Infisical: Pengelolaan kredensial dan akses di satu tempat](https://github.com/Infisical/infisical) ⭐️ 8.0/10

Infisical adalah platform keamanan sumber terbuka untuk mengelola informasi rahasia aplikasi, seperti kata sandi dan token, bersama sertifikat digital, kunci, akses dengan hak istimewa, dan akses agen AI. Platform ini berguna bagi tim pengembang, infrastruktur, dan keamanan yang perlu mengelola kredensial di beberapa proyek atau lingkungan, seperti pengembangan dan produksi.

Contoh: Tim infrastruktur dapat menggunakan Infisical untuk mengganti kredensial basis data PostgreSQL secara berkala tanpa harus menggantinya secara manual setiap kali.

rss · GitHub Trending - Daily · Dec 7, 09:14

**Topik**: `#sumber terbuka`, `#keamanan infrastruktur`, `#manajemen secret`, `#sertifikat`, `#manajemen akses`, `#agen AI`

---

<a id="item-repo-trending-5"></a>
### [Chrome DevTools untuk asisten pemrograman AI](https://github.com/ChromeDevTools/chrome-devtools-mcp) ⭐️ 8.0/10

Proyek ini memungkinkan asisten pemrograman AI seperti Cursor atau Copilot mengendalikan dan memeriksa Chrome yang sedang berjalan. Proyek ini tersedia sebagai server MCP untuk menghubungkan asisten AI ke Chrome DevTools, serta sebagai alat baris perintah \(CLI\) untuk mengendalikan Chrome dari terminal tanpa MCP.

Alat ini berguna bagi pengembang web yang ingin mengotomatiskan tindakan di browser, mencari penyebab masalah, atau menganalisis kinerja halaman. Misalnya, pengembang bisa meminta asistennya memeriksa kinerja developers.chrome.com. Dalam contoh di dokumentasi, asisten membuka halaman itu di Chrome dan merekam aktivitas browser untuk dianalisis.

Perlu diingat: klien MCP dapat membaca dan mengubah data di browser yang terhubung. Hindari menggunakannya pada sesi Chrome yang memuat informasi sensitif yang tidak ingin Anda bagikan kepada klien tersebut.

rss · GitHub Trending - Daily · Dec 7, 09:14

**Topik**: `#Chrome DevTools`, `#MCP`, `#CLI`, `#agen pemrograman AI`, `#otomasi browser`

---

<a id="item-repo-trending-6"></a>
### [Menata alur kerja agen AI dengan folder dan Markdown](https://github.com/RinDig/icm-architect) ⭐️ 8.0/10

icm-architect adalah panduan yang bisa dipakai agen AI untuk mengubah proses, ide, atau masalah menjadi ruang kerja ICM, atau menata ulang folder dan repositori yang sudah ada. Dalam ICM, nomor folder menunjukkan urutan langkah, susunan folder membantu agen menemukan konteks yang relevan, dan berkas Markdown mencatat status pekerjaan. Dengan begitu, pengguna bisa melihat kemajuan dengan membuka berkasnya, tanpa harus mengandalkan riwayat percakapan dengan agen.

Proyek ini berguna bagi pengguna agen yang bisa membaca \`SKILL.md\`, seperti Codex, Claude Code, atau Cursor, terutama jika mereka ingin merapikan pekerjaan bertahap. Misalnya, pengguna dapat meminta agen menata folder berisi transkrip dan bahan riset menjadi kumpulan pengetahuan yang terstruktur, dengan kutipan yang diperiksa terhadap sumber aslinya. Untuk folder yang sudah ada, agen mengusulkan rencana pemindahan berkas terlebih dahulu agar pengguna bisa menyetujuinya sebelum perubahan dilakukan.

rss · GitHub Trending - Daily · Dec 7, 09:14

**Topik**: `#agent-skills`, `#ICM`, `#struktur-folder`, `#markdown`, `#alur-kerja`

---

<a id="item-repo-trending-7"></a>
### [Unsloth: menjalankan dan melatih model AI di komputer sendiri](https://github.com/unslothai/unsloth) ⭐️ 8.0/10

Unsloth adalah aplikasi desktop untuk menjalankan dan melatih model AI di komputer sendiri. Aplikasi ini mendukung model bahasa besar \(LLM\) seperti Qwen4 dan Gemma 4, serta model difusi yang dapat digunakan untuk membuat gambar atau video. Unsloth tersedia untuk Windows, macOS, dan Linux.

Aplikasi ini cocok untuk pengembang dan praktisi AI yang ingin mencoba model secara lokal atau menyesuaikan model yang sudah ada dengan data mereka sendiri. Contohnya, pengembang dapat menjalankan Gemma 4 lewat Unsloth untuk mencoba percakapan dengan model langsung di komputernya.

rss · GitHub Trending - Daily · Dec 7, 09:14

**Topik**: `#AI lokal`, `#LLM`, `#model difusi`, `#pelatihan model`, `#aplikasi desktop`

---

<a id="item-repo-trending-8"></a>
### [wacrm: kelola percakapan pelanggan di WhatsApp](https://github.com/ArnasDon/wacrm) ⭐️ 8.0/10

wacrm adalah templat sumber terbuka berlisensi MIT untuk mengelola hubungan pelanggan \(CRM\) lewat API resmi WhatsApp Business. Tim penjualan dan layanan pelanggan bisa memakai satu kotak masuk bersama, mengelola kontak, melacak tahapan penjualan, mengirim pesan siaran, dan membuat otomatisasi tanpa menulis kode. Templat ini bisa disesuaikan dan dijalankan di hosting pilihan sendiri.

Contohnya, tim penjualan yang memakai satu nomor WhatsApp bisa menugaskan setiap percakapan ke anggota tim dan menautkannya ke peluang penjualan agar tindak lanjutnya mudah dilacak.

rss · GitHub Trending - Daily · Dec 7, 09:14

**Topik**: `#CRM`, `#WhatsApp Business`, `#self-hosted`, `#sumber terbuka`, `#otomatisasi tanpa kode`

---

<a id="item-repo-trending-9"></a>
### [OpenWorker: asisten AI desktop dan perangkat untuk membangun agen AI](https://github.com/andrewyng/openworker) ⭐️ 7.0/10

OpenWorker punya dua bagian. Aplikasi desktopnya, yang masih dalam beta terbuka, ditujukan bagi orang yang ingin memakai AI untuk pekerjaan sehari-hari, seperti mencari informasi, menulis dokumen, atau meninjau kode. Pengguna bisa memilih model AI berbasis cloud atau model lokal melalui Ollama, serta menentukan tindakan mana yang perlu persetujuan. Harness SDK ditujukan bagi pengembang yang ingin menambahkan agen AI ke aplikasi desktop atau web tanpa harus membuat sendiri mekanisme untuk menjalankan alat dan meminta persetujuan pengguna.

Contoh: beri OpenWorker akses ke folder catatan rapat, lalu minta ringkasan satu halaman berisi keputusan, pertanyaan yang belum terjawab, dan langkah selanjutnya. Dalam contoh ini, OpenWorker diminta meminta persetujuan sebelum menyimpan \`brief.md\` dan tidak mengubah catatan asli.

rss · GitHub Trending - Daily · Dec 7, 09:14

**Topik**: `#aplikasi desktop`, `#produktivitas`, `#SDK`, `#agen AI`, `#GitHub Trending`

---

## Berita Finansial

<a id="item-finance-news-1"></a>
### [Pasar memperkirakan The Fed akan menaikkan suku bunga](https://www.cnbc.com/2026/12/07/fed-rate-hike-december-2026-outlook.html) ⭐️ 8.0/10

Menurut CNBC, pasar memperkirakan bank sentral AS \(The Fed\) akan menaikkan suku bunga acuan sebesar 0,25 poin persentase menjadi 4%–4,25% pada rapat Desember 2026, tetapi keputusan itu belum diumumkan.

rss · CNBC Finance · Dec 7, 20:42

**「Latar belakang」** Keputusan soal kenaikan berikutnya lebih rumit: inflasi Oktober 2026 mencapai 3,8% menurut ukuran yang dipakai The Fed, di atas target 2%, sementara AS kehilangan 6.000 pekerjaan di luar sektor pertanian pada November 2026.

**Topik**: `#Federal Reserve`, `#interest rate futures`, `#U.S. inflation`, `#nonfarm payrolls`

---