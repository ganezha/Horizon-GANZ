---
layout: default
title: "Edisi Horizon GANZ · 2026-12-06"
date: 2026-12-06
lang: id
collected: 15
unique_items: 15
analyzed: 15
selected: 4
approved: 3
revised: 1
---

> Dari 15 berita yang terkumpul, 3 masuk edisi ini.

---

**Berita Teknologi**
1. [Anthropic dan OpenAI tidak memublikasikan metode yang mereka gunakan untuk menemukan kelemahan kriptografi](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH menjadikan ECDSA NIST P-384 tipe kunci bawaan](#item-tech-news-2) ⭐️ 8.0/10

**Berita Finansial**
1. [Trump teken UU untuk mempercepat izin proyek energi dan tambang](#item-finance-news-1) ⭐️ 9.0/10

---

## Berita Teknologi

<a id="item-tech-news-1"></a>
### [Anthropic dan OpenAI tidak memublikasikan metode yang mereka gunakan untuk menemukan kelemahan kriptografi](https://www.anthropic.com/news/joint-statement-cryptography) ⭐️ 8.0/10

Anthropic dan OpenAI menyatakan bahwa tim riset mereka secara terpisah menemukan kelemahan pada matematika yang mendasari sebagian kriptografi yang melindungi internet saat menguji model yang belum dirilis. Dalam bagian pernyataan bersama yang dikutip oleh komentator GrantMoyer, kedua perusahaan mengatakan bahwa mereka membatasi akses ke temuan dan tidak memublikasikan metode yang digunakan. Materi yang tersedia tidak menyebutkan algoritme yang terdampak maupun memastikan apakah kelemahan itu bisa dimanfaatkan dalam praktik. Menurut kedua perusahaan, temuan ini bukan ancaman langsung bagi publik dan tidak terkait dengan riset kriptografi berbasis kisi yang baru-baru ini dipublikasikan Anthropic.

hackernews · aghuang · Dec 5, 17:22 · [Diskusi](https://news.ycombinator.com/item?id=50775641)

**「Latar Belakang」** Kriptografi pascakuantum dirancang untuk melindungi data dan sistem autentikasi dari ancaman yang ditimbulkan komputer kuantum. Karena migrasi membutuhkan waktu, CISA, NSA, dan NIST sebelumnya menganjurkan organisasi untuk mulai mendata penggunaan kriptografi, menilai risiko, dan berkoordinasi dengan pemasok. Pemerintah AS menyerukan agar peralihan ini dipercepat.

**「Dampak」** Kedua perusahaan menyatakan bahwa temuan ini tidak memengaruhi standar pascakuantum NIST dan mendukung percepatan migrasi.

**「Diskusi komunitas」** Salah satu komentator berpendapat bahwa tim keamanan membutuhkan informasi yang lebih spesifik untuk menilai risiko. Komentar lain mengutip contoh bagaimana keberhasilan serangan terhadap kurva eliptik tertentu bisa diverifikasi tanpa mengungkap metode serangannya, tetapi materi yang tersedia tidak menunjukkan bahwa cara itu berlaku untuk temuan kedua perusahaan. Dugaan bahwa kelemahan tersebut menyangkut kriptografi kurva eliptik masih spekulatif.

<details><summary>Referensi</summary>
<ul>
<li><a href="https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities">Joint Statement on Recent Advances in Cryptographic and ...</a></li>
<li><a href="https://www.cisa.gov/topics/risk-management/quantum">Post-Quantum Cryptography Initiative - CISA</a></li>
<li><a href="https://www.cisa.gov/sites/default/files/2023-08/Quantum+Readiness_Final_CLEAR_508c+%283%29.pdf">Quantum-Readiness: Migration to Post-Quantum Cryptography - CISA</a></li>

</ul>
</details>

**Topik**: `#cryptography`, `#elliptic-curve cryptography`, `#security disclosure`, `#AI research`

---

<a id="item-tech-news-2"></a>
### [OpenSSH menjadikan ECDSA NIST P-384 tipe kunci bawaan](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8) ⭐️ 8.0/10

Sebuah commit OpenSSH mengubah tipe kunci yang dibuat oleh ssh-keygen secara bawaan menjadi ECDSA NIST P-384. Perubahan ini berlaku saat pengguna membuat kunci baru tanpa menentukan tipe kunci; kunci yang sudah ada tidak berubah. Materi yang tersedia tidak menyebutkan alasan pemilihan P-384 atau versi rilis yang akan memuat perubahan ini.

hackernews · throw0101d · Dec 5, 12:51 · [Diskusi](https://news.ycombinator.com/item?id=50772977)

**「Latar belakang」** Dokumentasi OpenSSH sebelumnya mencatat Ed25519 sebagai tipe kunci yang dibuat oleh \`ssh-keygen\` jika pengguna tidak menentukan tipe kunci. ECDSA P-384 sendiri bukan skema pascakuantum; dalam skema komposit yang diusulkan untuk SSH, kunci ECDSA dan ML-DSA dibuat secara terpisah lalu digabungkan menjadi satu kunci komposit.

**「Dampak」** Jika mengganti kunci untuk akses ke server lama, uji login dengan kunci P-384 baru sebelum menghapus kunci lama dari authorized\_keys agar akses tetap tersedia jika server tidak menerima kunci baru.

**「Diskusi komunitas」** Seorang komentator menunjuk commit berikutnya yang menambahkan dukungan untuk tanda tangan komposit ML-DSA-87 dan ECDSA P-384, terpisah dari perubahan tipe kunci bawaan. Komentator lain mempertanyakan mengapa Curve448 tidak dipilih, sembari mengakui bahwa dukungannya belum luas.

<details><summary>Referensi</summary>
<ul>
<li><a href="https://github.com/openssh/openssh-portable">Portable OpenSSH - GitHub OpenSSH openssh-portable/README at master · openssh/openssh ... - GitHub Index of /pub/OpenBSD/OpenSSH/portable/ portable - mirrors.mit.edu OpenSSH: Release Notes</a></li>
<li><a href="https://datatracker.ietf.org/doc/draft-ietf-sshm-composite-sigs/">draft - ietf - sshm - composite -sigs-00 - Post-Quantum Composite ...</a></li>

</ul>
</details>

**Topik**: `#OpenSSH`, `#SSH key generation`, `#ECDSA P-384`, `#post-quantum signatures`

---

## Berita Finansial

<a id="item-finance-news-1"></a>
### [Trump teken UU untuk mempercepat izin proyek energi dan tambang](https://www.cnbc.com/2026/12/05/baaja-permitting-law-energy-data-centers.html) ⭐️ 9.0/10

Presiden AS Donald Trump menandatangani undang-undang yang bertujuan mempercepat perizinan proyek energi dan tambang dengan mempersempit cakupan sebagian kajian lingkungan, membatasi pencabutan izin federal, dan memperpendek tenggat pengajuan gugatan terhadap proyek.

rss · CNBC Finance · Dec 5, 16:58

**「Latar belakang」** Jalur listrik SunZia membutuhkan hampir 20 tahun untuk memperoleh izin, sementara pembangunannya memakan waktu tiga tahun.

**「Dampak」** Undang-undang ini mewajibkan pusat data menanggung seluruh biaya infrastruktur yang dibangun untuk melayani mereka.

**Topik**: `#U.S. permitting reform`, `#Energy infrastructure`, `#Environmental review`, `#Electricity costs`, `#Critical minerals`

---