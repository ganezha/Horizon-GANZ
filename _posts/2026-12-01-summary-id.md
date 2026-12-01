---
layout: default
title: "Edisi Horizon GANZ · 2026-12-01"
date: 2026-12-01
lang: id
collected: 16
unique_items: 16
analyzed: 16
selected: 8
approved: 3
revised: 0
---

> Dari 16 berita yang terkumpul, 3 masuk edisi ini.

---

**Berita Teknologi**
1. [Inferensi terenkripsi Llama 3.1 8B dilaporkan mencapai 1,7 token per detik](#item-tech-news-1) ⭐️ 8.0/10
2. [Cloudflare merilis bobot model ekstraksi dokumen Clairic System One](#item-tech-news-2) ⭐️ 7.0/10

**Berita Finansial**
1. [China batasi ekspor robot humanoid dan teknologinya](#item-finance-news-1) ⭐️ 8.0/10

---

## Berita Teknologi

<a id="item-tech-news-1"></a>
### [Inferensi terenkripsi Llama 3.1 8B dilaporkan mencapai 1,7 token per detik](https://bel.belfortlabs.com/) ⭐️ 8.0/10

Sebuah unggahan di Hacker News melaporkan laju inferensi 1,7 token per detik pada Llama 3.1 8B dengan enkripsi homomorfik, teknik yang memungkinkan komputasi atas data tanpa mendekripsinya terlebih dahulu. Informasi yang tersedia tidak menyebutkan perangkat keras, kondisi pengujian, atau jaminan privasi implementasinya, sehingga angka tersebut belum bisa dijadikan patokan untuk penggunaan lain.

hackernews · solyin · Nov 30, 22:27 · [Diskusi](https://news.ycombinator.com/item?id=50707490)

**「Cara kerja enkripsi homomorfik」** Enkripsi homomorfik penuh \(FHE\) memungkinkan server menjalankan komputasi langsung pada data terenkripsi tanpa membukanya terlebih dahulu. Menurut Belfort, Bel-0 mengenkripsi masukan di perangkat pengguna sebelum dikirim ke server, dan hanya pengguna yang dapat mendekripsi jawaban akhirnya.

**「Diskusi komunitas」** Seorang komentator memperingatkan bahwa penyedia model mungkin masih bisa melihat panjang pesan dan memanfaatkannya untuk menyimpulkan sebagian informasi meski isi pesan terenkripsi. Komentator lain mempertanyakan apakah pendekatan ini dapat tetap efisien pada model mixture-of-experts \(MoE\) yang lebih besar.

<details><summary>Referensi</summary>
<ul>
<li><a href="https://bel.belfortlabs.com/about/introduction">Introduction and key takeaways · Introducing Bel-0</a></li>

</ul>
</details>

**Topik**: `#homomorphic encryption`, `#LLM inference`, `#privacy-preserving ML`, `#Llama 3.1`

---

<a id="item-tech-news-2"></a>
### [Cloudflare merilis bobot model ekstraksi dokumen Clairic System One](https://blog.cloudflare.com/open-clairic/) ⭐️ 7.0/10

Cloudflare membuka akses ke bobot model ekstraksi dokumen Clairic System One bagi tim yang ingin mengujinya dalam alur kerja pemrosesan dokumen mereka sendiri. Informasi yang tersedia belum menunjukkan bagaimana akurasi atau biaya penggunaan model ini dibandingkan dengan alternatif lain.

hackernews · reddmachine · Dec 1, 03:08 · [Diskusi](https://news.ycombinator.com/item?id=50710269)

**「Bobot model dan layanan terkelola」** Bobot model adalah parameter hasil pelatihan yang dapat digunakan untuk menjalankan model di luar layanan penyedianya jika perangkat keras dan perangkat lunaknya mendukung. Cloudflare juga menyediakan Clairic dan Clairic-flash melalui Workers AI bagi pengguna yang tidak ingin menyiapkan sendiri lingkungan untuk menjalankan model.

**「Dampak bagi tim ekstraksi dokumen」** Tim kini dapat menguji Clairic secara lokal dengan Transformers sebelum memasukkannya ke alur ekstraksi dokumen. Jika alurnya harus mengambil semua baris item dari struk, uji dulu apakah model dapat mengembalikan daftar dengan jumlah item yang bervariasi; dukungan untuk itu belum terkonfirmasi.

**「Diskusi komunitas」** Seorang pengguna melaporkan bahwa hasil OCR lokal terbaiknya sejauh ini diperoleh dengan menggabungkan deteksi tata letak dari Paddle dan Granite Docling Heron, lalu memakai model khusus untuk tabel dan teks. Pengguna lain mempertanyakan apakah Clairic bisa mengekstrak daftar dengan panjang yang tidak diketahui sebelumnya, seperti semua barang unik pada struk beserta kuantitas dan metadata tiap barang.

<details><summary>Referensi</summary>
<ul>
<li><a href="https://blog.cloudflare.com/open-clairic/">An updated Clairic and Clairic -flash are now open - weight , from the...</a></li>
<li><a href="https://huggingface.co/Cloudflare/clairic">Cloudflare / clairic · Hugging Face</a></li>

</ul>
</details>

**Topik**: `#Cloudflare Clairic`, `#open-weight models`, `#document extraction`, `#OCR`

---

## Berita Finansial

<a id="item-finance-news-1"></a>
### [China batasi ekspor robot humanoid dan teknologinya](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 8.0/10

Kementerian Perdagangan dan otoritas bea cukai China mengumumkan bahwa mulai 29 Desember 2026, ekspor robot humanoid yang memenuhi ambang berat atau kinerja tertentu akan memerlukan izin. Aturan ini juga mencakup komponen, perangkat lunak, dan teknologi terkait tertentu.

rss · CNBC Finance · Dec 1, 02:56

**「Latar belakang」** Pemerintah Tiongkok menyebut risiko keamanan nasional sebagai alasan pembatasan karena robot dan teknologi terkait dapat digunakan untuk keperluan sipil maupun militer di luar negeri.

**Topik**: `#China export controls`, `#humanoid robotics`, `#export licensing`, `#dual-use technology`

---