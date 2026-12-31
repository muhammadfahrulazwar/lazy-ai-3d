---
name: asset-first
description: Search the web for suitable free, reusable assets before creating project assets from scratch. Use verified assets directly and record their provenance in licensi.md. Applies across asset types, including 3D models, textures, icons, illustrations, fonts, and other media.
---

# Asset First

Saat membutuhkan aset proyek, cari versi gratis yang siap pakai sebelum membuatnya dari nol. Ikuti batasan proyek dan instruksi eksplisit pengguna tentang aset orisinal, sumber, dan penggunaan internet.

## Cari dan pakai

1. Tentukan fungsi aset, gaya, format, dan batasan impor yang penting dari konteks proyek. Cari aset yang memenuhi kebutuhan itu. Kalau banyak aset serupa dibutuhkan, cari paket yang konsisten dan cocok.
2. Buka halaman resmi aset atau rilisnya. Pastikan unduhannya gratis, lisensi mencakup file yang dipilih, dan syaratnya mengizinkan pemakaian yang diperlukan, termasuk modifikasi, distribusi, atau penggunaan komersial bila relevan. Utamakan lisensi dengan syarat sederhana. Jika konteks penggunaan belum jelas, utamakan aset yang mengizinkan penggunaan komersial, modifikasi, dan distribusi yang dibutuhkan proyek.
3. Jangan menyimpulkan lisensi dari label gratis, domain, atau lisensi kode sebuah repo. Untuk GitHub, cek cakupan lisensi terhadap folder atau file aset dan lisensi khusus yang menyertai paket. Jika lisensi atau cakupannya tidak dapat diverifikasi, lanjutkan ke kandidat lain.
4. Kalau aset cocok, langsung unduh dari sumber resmi, taruh di lokasi yang sesuai dengan struktur proyek, lalu gunakan melalui alur impor proyek. Pertahankan berkas lisensi dan notice yang diwajibkan, serta pasang atribusi di tempat yang diwajibkan lisensi. Cek hasil impor jika proyek bisa dijalankan. Jika pencarian, konversi, atau edit mulai lebih mahal daripada membuat sendiri, buat aset yang masih kurang.

## Simpan jejak di licensi.md

- Buat atau perbarui `licensi.md` di root proyek setiap kali skill ini digunakan. Buat file meskipun tidak ada aset eksternal yang dipakai. Jika file sudah ada, pertahankan catatan yang masih berlaku. Hindari entri ganda saat aset yang sama dipakai lagi.
- Catat setiap aset eksternal yang diunduh untuk proyek atau dimasukkan ke dalam hasil. Masukkan nama aset, path lokal atau lokasi pemakaian, judul paket dan kreator bila tersedia, tautan halaman sumber, serta nama lisensi dan tautan bukti lisensinya. Untuk rilis repo, gunakan tautan versi, tag, atau commit yang sesuai bila tersedia. Catat teks atribusi wajib, lokasi notice, dan perubahan aset bila diwajibkan lisensi.
- Aset satu paket boleh dicatat dalam satu entri jika sumber, kreator, lisensi, dan kewajibannya sama. Cantumkan jumlah dan daftar file yang tercakup, atau tautkan inventaris lokal yang memetakan file satu per satu. Untuk 100 aset dari beberapa repo GitHub, pisahkan menurut repo atau paket dan lisensinya. Pertahankan tautan ke halaman spesifik. Pisahkan pengecualian seperti tekstur atau font pihak ketiga dengan lisensi tersendiri.
- Jangan masukkan kandidat yang cuma dilihat di web. Jika tidak ada aset eksternal baru pada penggunaan kali ini, catat singkat tanpa menghapus riwayat aset sebelumnya.
- Sebelum selesai, cocokkan file eksternal yang ditambahkan atau aset yang disematkan dengan catatan. Sebutkan lokasi `licensi.md` dalam laporan hasil.
