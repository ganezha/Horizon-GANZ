---
layout: default
title: "Edisi Horizon GANZ · 2026-12-13"
date: 2026-12-13
lang: id
collected: 24
unique_items: 24
analyzed: 24
selected: 15
approved: 8
revised: 2
---

> Dari 24 berita yang terkumpul, 8 masuk edisi ini.

---

**Repository Trending**
1. [Context Mode: menghemat ruang konteks agen pemrograman](#item-repo-trending-1) ⭐️ 9.0/10
2. [Path of Building 2 Community: Perencana karakter untuk Path of Exile 2](#item-repo-trending-2) ⭐️ 9.0/10
3. [GPUI: Kerangka kerja antarmuka pengguna untuk Rust](#item-repo-trending-3) ⭐️ 8.0/10
4. [LangBot: asisten AI untuk aplikasi percakapan](#item-repo-trending-4) ⭐️ 8.0/10
5. [cloudflare/security-audit-skill: audit keamanan kode dengan agen pemrograman](#item-repo-trending-5) ⭐️ 8.0/10
6. [Weave Router: pemilih model untuk agen AI](#item-repo-trending-6) ⭐️ 8.0/10
7. [Hentai-Park: aplikasi untuk mencari konten dewasa dari berbagai situs](#item-repo-trending-7) ⭐️ 8.0/10
8. [Ponytail: membantu agen AI menulis kode seperlunya](#item-repo-trending-8) ⭐️ 6.0/10

---

## Repository Trending

<a id="item-repo-trending-1"></a>
### [Context Mode: menghemat ruang konteks agen pemrograman](https://github.com/mksglu/context-mode) ⭐️ 9.0/10

Context Mode adalah plugin gratis yang berjalan di komputer pengguna dan mendukung 11 agen pemrograman, termasuk Claude Code, Codex, dan Gemini CLI. Alih-alih memasukkan seluruh keluaran alat ke jendela konteks—ruang kerja yang dipakai agen untuk memahami tugas—plugin ini menyimpan keluaran lengkap di basis data SQLite lokal. Agen dapat mencari isinya dan mengambil hanya bagian yang dibutuhkan. Menurut dokumentasi proyek, plugin ini tidak mengirim data penggunaan.

Plugin ini berguna bagi pengembang yang memakai agen untuk membaca banyak berkas atau menjalankan perintah dengan keluaran panjang. Misalnya, saat hasil pengujian memenuhi ratusan baris, agen bisa mencari pesan kesalahan yang relevan tanpa memuat seluruh hasil pengujian ke jendela konteks.

rss · GitHub Trending - Daily · Dec 12, 15:14

**Topik**: `#agen coding`, `#manajemen konteks`, `#plugin lokal`, `#SQLite FTS5`

---

<a id="item-repo-trending-2"></a>
### [Path of Building 2 Community: Perencana karakter untuk Path of Exile 2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2) ⭐️ 9.0/10

Path of Building 2 Community adalah aplikasi offline untuk merencanakan build, yaitu kombinasi kemampuan, pilihan di pohon kemampuan pasif, dan perlengkapan karakter di Path of Exile 2. Aplikasi ini berguna bagi pemain yang ingin membandingkan pilihan sebelum menerapkannya di gim. Aplikasi ini memperkirakan kerusakan per detik \(DPS\) dan menampilkan statistik seperti jumlah nyawa dan perisai energi.

Contohnya, kamu bisa menyalin data senjata dari gim ke aplikasi, lalu membandingkan perkiraan DPS dengan senjata yang sedang dipakai. Aplikasi tersedia di halaman Releases GitHub dalam bentuk pemasang atau berkas ZIP portabel.

rss · GitHub Trending - Daily · Dec 12, 15:14

**Topik**: `#Path of Exile 2`, `#perencana build`, `#kalkulator statistik`, `#offline`

---

<a id="item-repo-trending-3"></a>
### [GPUI: Kerangka kerja antarmuka pengguna untuk Rust](https://github.com/zed-industries/gpui) ⭐️ 8.0/10

GPUI adalah kerangka kerja sumber terbuka untuk membangun antarmuka pengguna dengan Rust. GPUI menggunakan akselerasi GPU dan menggabungkan \`immediate mode\` dan \`retained mode\`. GPUI berjalan secara native di macOS, Windows, dan Linux, serta di peramban melalui WebAssembly. Dukungan iOS masih eksperimental.

Untuk memulai, pengembang bisa mengikuti panduan Get Started guna menyiapkan perangkat pengembangan dan membuka jendela interaktif pertama. Repositori juga menyediakan contoh resmi \`hello\_world\` yang dapat dijalankan dengan \`cargo run -p gpui --example hello\_world\`. GPUI masih dalam tahap pra-1.0, sehingga rilis baru dapat membawa perubahan API yang mengharuskan penyesuaian kode aplikasi.

rss · GitHub Trending - Daily · Dec 12, 15:14

**Topik**: `#Rust`, `#UI`, `#akselerasi GPU`, `#sumber terbuka`

---

<a id="item-repo-trending-4"></a>
### [LangBot: asisten AI untuk aplikasi percakapan](https://github.com/langbot-app/LangBot) ⭐️ 8.0/10

LangBot adalah proyek sumber terbuka untuk menjalankan asisten AI langsung di aplikasi percakapan seperti Discord, Slack, dan Telegram. Bot dapat memakai kumpulan dokumen sebagai rujukan saat menjawab pertanyaan dan menjalankan alur kerja untuk mengotomatiskan tugas rutin. LangBot bisa digunakan secara daring atau dijalankan di server sendiri.

Proyek ini berguna bagi pengembang bot, pengelola komunitas, dan tim dukungan pelanggan. Misalnya, pengelola komunitas Discord dapat memakai LangBot untuk menjawab pertanyaan anggota baru tentang cara memulai dengan merujuk pada panduan komunitas.

rss · GitHub Trending - Daily · Dec 12, 15:14

**Topik**: `#agen AI`, `#bot percakapan`, `#otomasi alur kerja`, `#basis pengetahuan`, `#integrasi`

---

<a id="item-repo-trending-5"></a>
### [cloudflare/security-audit-skill: audit keamanan kode dengan agen pemrograman](https://github.com/cloudflare/security-audit-skill) ⭐️ 8.0/10

Proyek Cloudflare ini menambahkan kemampuan audit keamanan pada agen pemrograman. Agen dapat memeriksa seluruh basis kode, lalu memakai hasil audit sebagai acuan untuk meninjau perubahan dalam CI, yaitu proses pemeriksaan otomatis saat kode diperbarui. Temuan diperiksa ulang oleh agen lain dan tersedia dalam laporan yang bisa dibaca manusia maupun format yang bisa diproses alat lain. Audit bawaan hanya membaca kode tanpa menjalankannya, jadi temuan masih perlu dikonfirmasi.

Proyek ini berguna bagi pengembang dan tim keamanan yang ingin menemukan potensi masalah dalam repositori mereka. Misalnya, sebelum menggabungkan perubahan, tim dapat meminta agen meninjau cabang usulan dengan membandingkannya dengan cabang utama.

rss · GitHub Trending - Daily · Dec 12, 15:14

**Topik**: `#audit keamanan`, `#agen pemrograman`, `#CI`, `#analisis kode`

---

<a id="item-repo-trending-6"></a>
### [Weave Router: pemilih model untuk agen AI](https://github.com/weave-os/router) ⭐️ 8.0/10

Weave Router adalah perantara yang otomatis memilih model AI untuk setiap permintaan. Proyek ini berguna bagi pengembang agen AI atau aplikasi yang ingin memakai beberapa model tanpa menulis sendiri logika pemilihannya. Weave Router mendukung API Anthropic, OpenAI, dan Gemini, serta bisa digunakan sebagai layanan terkelola atau dijalankan sendiri.

Contoh: pengembang dapat mengarahkan Codex ke Weave Router agar router yang memilih model untuk setiap permintaan.

Proyek ini mengklaim pemilihan model berlangsung dalam waktu kurang dari 50 milidetik dan biaya bisa turun 40–70% hanya dengan mengganti alamat API. Namun, deskripsi yang tersedia tidak menyertakan tolok ukur untuk menilai klaim tersebut.

rss · GitHub Trending - Daily · Dec 12, 15:14

**Topik**: `#perutean model`, `#agen AI`, `#optimasi biaya`, `#GitHub Trending`

---

<a id="item-repo-trending-7"></a>
### [Hentai-Park: aplikasi untuk mencari konten dewasa dari berbagai situs](https://github.com/twobirdsfly/Hentai-Park) ⭐️ 8.0/10

Hentai-Park adalah aplikasi untuk pengguna berusia 18 tahun ke atas yang ingin mencari dan mengakses komik, gambar, video, audio ASMR, novel, dan sumber daya gim dari satu tempat. Aplikasi ini menyediakan pencarian lintas situs, daftar peringkat, fitur membaca dan memutar media, serta koleksi dan langganan untuk mengikuti pembaruan. Kontennya berasal dari situs pihak ketiga. Hentai-Park tidak menghosting konten dari situs asal.

Contohnya, pengguna bisa mencari novel dari beberapa situs, menyimpannya ke koleksi, lalu mengunduhnya untuk dibaca tanpa internet jika situs asal mendukung unduhan.

Menurut dokumentasi proyek, versi untuk ponsel Android \(7.0 ke atas\) adalah satu-satunya yang direkomendasikan untuk penggunaan sehari-hari. Aplikasi ini menyediakan fitur privasi seperti kunci aplikasi dan opsi untuk memburamkan sampul, tetapi berkas cadangannya tidak dienkripsi.

rss · GitHub Trending - Daily · Dec 12, 15:14

**Topik**: `#konten dewasa`, `#agregator`, `#lintas platform`, `#pencarian terpadu`, `#unduhan luring`, `#GitHub Trending`

---

<a id="item-repo-trending-8"></a>
### [Ponytail: membantu agen AI menulis kode seperlunya](https://github.com/DietrichGebert/ponytail) ⭐️ 6.0/10

Ponytail memberi panduan kepada agen AI pemrograman agar mencari solusi paling sederhana yang memenuhi kebutuhan tugas. Prinsipnya adalah memakai kembali komponen yang sudah ada jika cocok, tanpa mengorbankan validasi, penanganan kesalahan, keamanan, atau aksesibilitas. Proyek ini ditujukan bagi pengembang yang memakai agen AI dan ingin menghindari kode atau pustaka tambahan yang tidak perlu.

Contoh dari dokumentasi: saat diminta menambahkan pemilih tanggal, agen dengan Ponytail memakai komponen Input yang sudah ada dengan tipe \`date\`. Dengan begitu, peramban menyediakan kalender bawaan dan agen tidak perlu membuat kalender sendiri.

rss · GitHub Trending - Daily · Dec 12, 15:14

**Topik**: `#agen AI`, `#pengembangan perangkat lunak`, `#GitHub Trending`

---