---
layout: default
title: "Edisi Horizon GANZ · 2026-12-15"
date: 2026-12-15
lang: id
collected: 12
unique_items: 12
analyzed: 12
selected: 7
approved: 4
revised: 2
---

> Dari 12 berita yang terkumpul, 4 masuk edisi ini.

---

**Berita Teknologi**
1. [Peneliti dilaporkan mengungkap zero-day iOS setelah laporan ke Apple mandek](#item-tech-news-1) ⭐️ 8.0/10
2. [Principles of Loop Engineering: Memeriksa Kode Buatan Agen AI](#item-tech-news-2) ⭐️ 7.0/10
3. [Demo Skydive OpenAI Perlihatkan Penggunaan Komputer Tanpa Papan Ketik dan Tetikus](#item-tech-news-3) ⭐️ 7.0/10
4. [RFD 0801 Oxide: Menulis Komentar Kode sebagai Tinjauan Mandiri](#item-tech-news-4) ⭐️ 7.0/10

---

## Berita Teknologi

<a id="item-tech-news-1"></a>
### [Peneliti dilaporkan mengungkap zero-day iOS setelah laporan ke Apple mandek](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

Seorang peneliti dilaporkan memublikasikan kerentanan zero-day di iOS setelah menilai laporan privatnya kepada Apple tidak mengalami kemajuan. Menurut catatan peneliti yang dikutip di Hacker News, kerentanan itu dilaporkan pada 24 Juli 2026, tetapi perkiraan perbaikan pada musim gugur 2026 kemudian hilang dari laporan. Informasi yang tersedia belum memastikan versi iOS yang terdampak, prasyarat eksploitasi, atau tanggapan Apple.

hackernews · edent · Dec 15, 16:03 · [Diskusi](https://news.ycombinator.com/item?id=50906571)

**「Pengungkapan celah zero-day」** Dalam konteks pengungkapan, celah disebut zero-day jika dipublikasikan sebelum tambalan tersedia. Pelaporan secara privat memberi pengembang waktu untuk menyelidiki dan memperbaiki celah sebelum rinciannya diketahui publik. Apple menyatakan bahwa perusahaan tidak mengungkapkan, membahas, atau mengonfirmasi masalah keamanan sebelum melakukan penyelidikan; kebijakan itu tidak menunjukkan bagaimana Apple menangani laporan ini.

**「Diskusi komunitas」** Seorang komentator menduga celah ini memungkinkan aplikasi berbahaya membaca dan mengubah sebagian berkas pengguna iPhone. Komentator lain menduga pemasangan aplikasi berbahaya mungkin tidak diperlukan, tetapi diskusi itu tidak memastikan bagaimana celah tersebut bisa dimanfaatkan.

<details><summary>Referensi</summary>
<ul>
<li>About the security content of iOS 26.2 and iPadOS 26.2 - Apple Support</li>

</ul>
</details>

**Topik**: `#iOS security`, `#zero-day disclosure`, `#vulnerability reporting`, `#mobile data privacy`

---

<a id="item-tech-news-2"></a>
### [Principles of Loop Engineering: Memeriksa Kode Buatan Agen AI](https://jonathannen.com/principles-of-loop-engineering/) ⭐️ 7.0/10

Diskusi Hacker News tentang «Principles of Loop Engineering» membahas cara memeriksa kode buatan agen AI melalui siklus umpan balik. Pengembangan berbasis pengujian \(TDD\) dibahas sebagai salah satu cara mendeteksi regresi, sementara verifikasi formal dipertimbangkan sebagai pemeriksaan tambahan. Karena teks lengkap artikel tidak tersedia, kebaruan pendekatan dan hasil penerapannya tidak dapat dinilai dari materi yang tersedia.

hackernews · goatley · Dec 15, 11:35 · [Diskusi](https://news.ycombinator.com/item?id=50903585)

**「Umpan balik untuk agen AI」** Menurut cuplikan artikel, loop engineering berarti merancang siklus agar AI dapat bekerja secara mandiri, mengevaluasi hasil, lalu melakukan koreksi secara berulang. Siklus ini memerlukan sasaran yang jelas dan, idealnya, dapat diukur atau diamati.

**「Diskusi komunitas」** Geof25 menilai bahwa TDD membantu mencegah regresi. Dalam TDD, pengujian ditulis sebelum implementasi untuk menetapkan perilaku yang diharapkan, lalu dijalankan kembali setelah kode berubah untuk mendeteksi regresi. zumtrotz mempertimbangkan verifikasi formal, termasuk logika Hoare, sebagai pemeriksaan tambahan untuk kode buatan AI. Sementara itu, ttul melaporkan sedang membangun sistem pengembangan berbasis tiket dengan target membuat lebih dari 100 integrasi eksternal untuk layanan SaaS perusahaannya.

<details><summary>Referensi</summary>
<ul>
<li><a href="https://jonathannen.com/principles-of-loop-engineering/">Principles of Loop Engineering</a></li>

</ul>
</details>

**Topik**: `#AI coding agents`, `#feedback loops`, `#test-driven development`, `#formal verification`

---

<a id="item-tech-news-3"></a>
### [Demo Skydive OpenAI Perlihatkan Penggunaan Komputer Tanpa Papan Ketik dan Tetikus](https://openai.com/index/meet-skydive/) ⭐️ 7.0/10

Menurut pengguna Hacker News yang menontonnya, demo Skydive dari OpenAI memperlihatkan seseorang mengoperasikan komputer dengan suara, tanpa menyentuh papan ketik atau tetikus. Materi yang tersedia hanya menjelaskan sebagian cara kerja Skydive dan tidak memastikan ketersediaan atau keandalannya di luar demo.

hackernews · amima · Dec 14, 19:02 · [Diskusi](https://news.ycombinator.com/item?id=50895017)

**「Cara kerja Skydive」** Menurut OpenAI, Skydive mengirimkan video langsung dari seluruh layar desktop agar model dapat terus melihat layar, termasuk saat tindakan sedang dijalankan. Ucapan pengguna diteruskan langsung ke model sebagai aliran token audio.

**「Diskusi komunitas」** Seorang komentator merasa lebih presisi menggunakan papan ketik daripada suara. Komentator lain menilai demo itu tidak memperlihatkan proses coba-coba yang lazim dalam pekerjaan kreatif. Ada pula yang khawatir informasi sensitif, seperti nomor kartu kredit dan kata sandi, ikut terkirim lewat video langsung dari seluruh layar desktop.

<details><summary>Referensi</summary>
<ul>
<li><a href="https://openai.com/index/meet-skydive/">Meet Skydive - OpenAI</a></li>

</ul>
</details>

**Topik**: `#voice interfaces`, `#human-computer interaction`, `#AI-assisted computing`

---

<a id="item-tech-news-4"></a>
### [RFD 0801 Oxide: Menulis Komentar Kode sebagai Tinjauan Mandiri](https://rfd.shared.oxide.computer/rfd/0801) ⭐️ 7.0/10

Dalam RFD 0801 tentang peninjauan teknis, Oxide berpendapat bahwa pengembang sebaiknya menulis sendiri komentar kode untuk menguji pemahaman mereka sebelum kode ditinjau orang lain. Bagian 4.2, yang dikutip dalam diskusi Hacker News, menyatakan bahwa menyerahkan penulisan komentar kepada model bahasa besar \(LLM\) menghilangkan kesempatan untuk meninjau pemikiran sendiri dan dapat mempersulit peninjauan oleh rekan. Kutipan yang tersedia tidak cukup untuk memastikan apakah pandangan ini merupakan kebijakan yang berlaku di seluruh Oxide.

hackernews · steveklabnik · Dec 14, 19:25 · [Diskusi](https://news.ycombinator.com/item?id=50895419)

**「Tinjauan mandiri sebelum peninjauan kode」** Dalam RFD 801, Oxide menempatkan tinjauan mandiri oleh penulis kode sebagai tahap peninjauan terpenting. Dokumen itu membedakan penggunaan model bahasa besar \(LLM\) untuk membantu memeriksa aspek tertentu, seperti potensi celah keamanan, dari penggunaan LLM untuk menulis komentar yang semestinya membantu penulis menguji pemahamannya sendiri.

**「Diskusi Komunitas」** Diskusi juga menyoroti pertanyaan berbeda: kapan peninjauan otomatis bisa menggantikan peninjauan manusia? Manuel\_D melaporkan bahwa timnya tidak mewajibkan peninjau manusia untuk pull request yang mendapat skor 5/5 dari Greptile, tetapi perubahan pada modul kritis tetap harus ditinjau manusia.

<details><summary>Referensi</summary>
<ul>
<li><a href="https://rfd.shared.oxide.computer/rfd/0801">RFD 801 Technical Review at Oxide | Oxide</a></li>

</ul>
</details>

**Topik**: `#code review`, `#AI-assisted development`, `#code comments`, `#engineering practices`

---